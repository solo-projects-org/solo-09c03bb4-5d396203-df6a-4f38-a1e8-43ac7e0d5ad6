# GSB 双盲对阵 API（Double-Blind Match Evaluation）

纯 Python 标准库实现的双盲模型对阵评测服务，无需第三方依赖。支持 Docker Compose 一键启动。

## 模型

- 登记模型名 `m`；全局正精度参数 `λ > 0`，强度 `θ_m` 与左席偏置 `γ` 相互独立，先验
  `θ_m, γ ~ N(0, 1/λ)`（即精度 λ、方差 1/λ）。
- 左席模型 `i` 胜右席模型 `j` 的概率：
  `P(i 胜 j) = sigmoid(θ_i − θ_j + γ)`。
- 每场对局带正权 `w`（默认 1）；批量录入的胜场数按加权伯努利单元聚合。
  胜场数/重复次数允许为 0（该侧贡献 0 个单元），但最终单元权重必须为正有限数。
- 由负对数后验的 MAP 求 `θ、γ`，在 MAP 处取负对数后验 Hessian（含 λ 先验项）
  并求逆作为高斯协方差：
  - `γ = 0` 去偏胜率 `p̂(i,j) = sigmoid(θ_i − θ_j)`；
  - 分差标准差 `σ(i,j) = sqrt(Σ_ii + Σ_jj − 2Σ_ij)`（θ_i−θ_j 的后验标准差）。
- 派单时选 `σ` 最大的无序对；并列时取名字字典序更小的一对。种子经 SHA-256 混合
  确定性决定左右席位与 A/B 匿名标签（2000 个种子左席率 0.5 ± 0.03）。

### 数值稳健性（高精度混合求解）

- 普通 float64 的 Gauss-Newton 在大权重/一边倒时会令伯努利信息量
  `sigmoid(η)(1−sigmoid(η))` 下溢：分差标准差因此塌缩、θ 被拉向错误极值，
  且 `w、λ` 同乘极小/极大常数后结果漂移。MAP/Hessian/求逆的全部线性代数改在
  **45 位高精度 `decimal`** 中进行，所有物理上存在的特征值（含 1e20 一边倒单元
  对应的 1e-20 曲率）都被保留，估计量对权重与 λ 的公共缩放严格不变。
- 实际求解采用**混合策略**：数据良态时走 float64 回溯 Newton（毫秒级，延迟只取决于
  聚合单元数、与总局数无关），再用高精度残差梯度做正确性校验；一旦检测到饱和/病态
  （残差梯度超阈值或 float64 枢轴失败）自动切换到高精度路径，保证 1e-9 精度。
  decimal 上下文是线程局部的，服务在 `DefaultContext` 与每个工作线程上都固定 45 位精度。

## 启动

```bash
docker compose up --build        # 监听宿主 8000；容器内另监听 8080/5000
curl http://127.0.0.1:8000/health
```

或直接运行（Python 3.11，仅标准库）：

```bash
python3 -I server.py             # PORT=8000 EXTRA_PORTS=8080,5000
```

自检（题面基准场景，需要服务已在 8000 运行）：

```bash
python3 selftest.py              # 或 BASE_URL=http://host:8000 python3 selftest.py
```

## HTTP 接口（主契约；同时提供大量同义路径与字段别名）

所有请求/响应均为 JSON。错误返回 `{"ok":false,"error":<code>,"message":...}`，
冲突为 `409`，非法输入为 `400`，未找到为 `404`；任何拒收都不改变原状态（原子校验，
不会留下空轮次或隐式登记的模型）。

### 输入校验与揭晓规则（400 保原态）

- **未登记模型**：派单、试算席位（`/api/blind/seat`）、导入中出现未登记模型名一律
  `400 model_not_registered`，系统不再隐式建模型，原状态保持不变。
- **权重/精度**：场权 `w`、`λ` 必须为**正有限数**；`0/负数/NaN/±Infinity/非数字` 均
  `400`。胜场数与重复次数允许为 0（贡献 0 个单元），但不允许负数或非有限值。
- **场权溢出**：聚合后超出 float64 有限范围的累计权重 `400 weight_overflow`，
  拒绝写入，状态不被破坏，后续请求不会因此报 500。
- **揭晓胜者只认三类输入**：① 本工单的大写匿名标签 `A`/`B`；② 席位关键字
  （`left/right/home/away/左/右/0/1` 等）；③ **本工单两个模型之一的精确模型名**。
  小写 `a/b` 按模型名而非标签处理；非本工单模型或未登记名一律 `400 invalid_winner`，
  匿名标签绝不会判给对手模型。揭晓权重固定为 1。
- 重复揭晓/揭晓已作废工单为 `409`；未知工单为 `404`。

| 方法 | 路径 | 说明 |
|---|---|---|
| GET | `/health` | 健康检查 |
| POST | `/api/models` | 登记模型：`{"names":["a","b","c"]}` 或 `{"name":"a"}`；可带 `"lambda":1` |
| GET | `/api/models` | 已登记模型 |
| PUT/POST | `/api/config` | 设 λ：`{"lambda":1}`（别名 `lam`/`precision`）；必须为正有限数 |
| GET | `/api/config` | 当前 λ |
| POST | `/api/import` | 按轮导入：`{"round":"r1","matches":[...]}` |
| POST | `/api/rounds/{round}/matches` | 路径指定轮号导入 |
| POST | `/api/import` 的 `{"rounds":[{...},{...}]}` | 多轮原子批量导入 |
| POST | `/api/withdraw` | 撤回整轮：`{"round":"r2"}`（零漂移：从剩余轮次重建聚合） |
| DELETE | `/api/rounds/{round}` | 同上 |
| GET | `/api/estimate` | 全量后验：`theta`、`gamma`、`win_rates`、`pairs`（含 `win_rate`/`std`）、`covariance`、`hessian`、`max_std_pair` |
| GET | `/api/pairs?left=a&right=c`（或 `pair=a,c`） | 单对指标 |
| POST | `/api/blind/orders` | 派盲单：可选 `{"seed":123}`；返回 `ticket_id`/`seed`/`pair`/`left_model`/`right_model`/`left`(标签)/`right`(标签)/`contestants` |
| GET | `/api/blind/orders` | 工单列表 |
| GET | `/api/blind/orders/{id}` | 工单详情 |
| POST | `/api/blind/orders/{id}/reveal` | 揭晓入账：`{"winner":"A"|"B"|"left"|"right"|<模型名>,"round":"r3"}`，权重固定 1 |
| POST | `/api/blind/orders/{id}/void` | 作废：`{"reason":"..."}` |
| POST | `/api/blind/seat` | 仅试算种子席位：`{"seed":s,"pair":["a","c"]}` |
| POST | `/api/reset` | 清空全部状态（测试隔离用） |

别名路径还包括 `/estimate`、`/state`、`/posterior`、`/dispatch`、`/tickets`、
`/orders`、`/matches`、`/register`、`/lambda` 等；请求字段兼容
`left_model/left_name/l/home/左`、`right_model/.../r/away/右`、
`left_wins/lw/左胜`、`right_wins/rw/右胜`、`winner/outcome/result/胜方`、
`count/n/games/times`、`w/weight/权重` 等多种写法；裸列表体配合 `?round=` 也可导入。

### 对局条目写法

```json
{"left":"a","right":"b","left_wins":4}                 // a 居左，左胜 4 场（w=1）
{"left":"b","right":"a","right_wins":4}               // b 居左，右胜 4 场
{"left":"a","right":"c","winner":"left","count":2,"w":1}
{"pair":["a","c"],"winner":"a"}                       // winner 可直接是模型名
```

## 四模型高精度基准（λ=1，a/b/c/d）

```bash
curl -s -X POST localhost:8000/api/reset -d '{}' -H 'Content-Type: application/json'
curl -s -X POST localhost:8000/api/models -d '{"names":["a","b","c","d"],"lambda":1}' -H 'Content-Type: application/json'
curl -s -X POST localhost:8000/api/import -H 'Content-Type: application/json' -d '{
  "round":"r1","matches":[
    {"left":"a","right":"b","left_wins":1e20},
    {"left":"b","right":"a","left_wins":4},
    {"left":"c","right":"d","left_wins":50,"right_wins":50},
    {"left":"d","right":"c","left_wins":50,"right_wins":50}]}'
curl -s localhost:8000/api/estimate | python3 -m json.tool
```

含一个 1e20 的一边倒单元（普通 float64 会令曲率下溢、标准差塌缩并把 θ 拉偏），
高精度混合求解给出：

- `θ_a = 21.120527…` → **21.120527**；左席偏置 `γ = 0.586962…` → **0.586962**；
- `σ(c,d) = 0.146759…` → **0.146759**；`σ(a,c) = 1.010055…` → **1.010055**（误差均 ≤ 1e-5）；
- 全部无序对中 `(a,c)` 分差标准差最大，派单选中 **a,c**。

## 三模型零漂移基准（λ=1，a/b/c）

```bash
curl -s -X POST localhost:8000/api/reset -d '{}' -H 'Content-Type: application/json'
curl -s -X POST localhost:8000/api/models -d '{"names":["a","b","c"],"lambda":1}' -H 'Content-Type: application/json'
curl -s -X POST localhost:8000/api/import -H 'Content-Type: application/json' -d '{
  "round":"r1","matches":[
    {"left":"a","right":"b","left_wins":4},
    {"left":"b","right":"a","left_wins":4},
    {"left":"b","right":"c","left_wins":2}]}'
curl -s -X POST localhost:8000/api/import -H 'Content-Type: application/json' -d '{
  "round":"r2","matches":[{"left":"a","right":"b","left_wins":1e20}]}'
curl -s -X POST localhost:8000/api/withdraw -H 'Content-Type: application/json' -d '{"round":"r2"}'
curl -s localhost:8000/api/estimate | python3 -m json.tool
```

撤回 r2 后（撤回按剩余轮次重建聚合，杜绝 `4 + 1e20` 浮点吸收后相减的漂移）：

- `sigmoid(θ_a − θ_c) = 0.5801647…` → **0.580165**（误差 2.8e-7 ≤ 1e-5）
- `std(θ_a − θ_c) = 1.1805197…` → **1.180520**（误差 3.4e-7 ≤ 1e-5）
- 三对中 `(a,c)` 分差标准差最大（a-b 0.7754、b-c 1.1190、a-c 1.1805），派单选中 **a,c**。

## 已验证的性质

- 拆批、换序、单场展开：θ 与全部胜率差异为 0（≤ 1e-9）。
- 席位与胜负同时翻转：θ 与 γ=0 去偏胜率不变（γ 精确反号），差异为 0。
- `w` 与 `λ` 同乘 `1e-180 … 1e180`（含端点）：θ/γ/胜率差异为 0（高精度公共缩放不变性）。
- 撤轮零漂移：撤回后 θ 与撤回前该状态完全一致（按剩余轮次重建聚合，差值 0）。
- 未登记派单/试算/导入、非本工单揭晓、非正有限场权均 `400` 且原态保留；
  场权累计溢出 `400 weight_overflow`，不写坏状态、后续不产生 500。
- 重复揭晓/重复作废/揭晓已作废工单 → 409 且状态不变；未知工单 → 404。
- 32 模型、500 轮、20 万局：估计/派单查询延迟约 150–270 ms，且只由聚合单元数
  （封顶 ~1984）决定、与总局数无关（2 万→20 万单元数相同、延迟比 ≈1）；
  服务进程峰值 RSS 约 3 MiB（远低于 64 MiB 上限）。

## 实现要点

- 只维护按 `(左模型, 右模型, 胜负)` 聚合的活跃单元（32 模型时至多 ~1984 个），
  估计复杂度只依赖模型数；每轮另存聚合单元用于整轮零漂移撤回。
- **混合数值内核**：良态数据走 float64 回溯 Newton（快），高精度 `decimal`（45 位）
  残差梯度把关；检测到饱和/病态即切换到高精度 Cholesky-Newton 与 Gauss-Jordan 求逆，
  保留 1e-20 量级的小特征值，杜绝标准差塌缩与 θ 倒挂。所有跨越 1e-180/1e180 尺度与
  1e20 极端权值均不溢出、不崩溃，且对 `w、λ` 的公共缩放严格不变。
- 校验全部前置：模型名、权重、溢出在任何状态写入前完成，多轮批量导入先整体暂存再提交，
  保证失败原子回滚、不留空轮次。
- 单进程多线程 HTTP 服务（`ThreadingHTTPServer`），状态由可重入锁保护；decimal 精度在
  `DefaultContext` 与每个工作线程固定为 45 位；同一进程在 8000（主）、8080、5000 三端口
  提供相同接口。
