# 元胞工作台 · Cellular Workbench

一个纯浏览器运行的**元胞自动机（Cellular Automaton）实验工作台**：

- **React 控制层**：工具面板、规则编辑器、播放条、标签页、Toast、快捷键；
- **TypeScript 规则核心**：二值格、八邻域、任意 B/S 计数集合（0..8 子集）、固定域外 0 / 环面两种边界、双缓冲同步演化；
- **Canvas 像素视图**：每一帧都由当前格状态实时计算并绘制（ImageData → 最近邻放大），**不是播放固定录像**；
- **IndexedDB 工程存储**：命名实验库 + 刷新 autosave；支持实验 JSON 打包/导入与指定代 PNG 下载。

适合“画一个小图样 → 单步看它如何生长 → 改规则重试 → 回看旧实验”的完整研究循环。

---

## 1. 快速开始

### 方式 A：本地开发（推荐 Node ≥ 20，本仓库在 Node 22.14 / npm 10.9 验证）

```bash
# 1) 安装依赖（如你的环境访问 npm 官方源较慢，可使用镜像）
npm install --registry=https://registry.npmmirror.com

# 2) 启动开发服务器（默认 http://localhost:5173 ，监听 0.0.0.0）
npm run dev

# 3) 生产构建 + 本地预览
npm run build
npm run preview        # http://localhost:4173
```

> 本交付容器内 npm 默认缓存目录 `/home/node/.npm` 为 root 所有时，可加 `--cache /tmp/npm-cache` 安装，例如：
> `npm install --cache /tmp/npm-cache-cw`。

### 方式 B：Docker 一键启动（交付的 Dockerfile / Compose）

```bash
docker compose up --build
# 打开 http://localhost:8080 （容器内 nginx 监听 80，映射宿主 8080）
```

- `Dockerfile`：多阶段构建，`node:22-alpine` 执行 `npm ci && npm run build`，产物由 `nginx:1.27-alpine` 托管；
- `docker-compose.yml`：单服务 `cell-workbench`，端口 `8080:80`，`restart: unless-stopped`；
- 纯前端应用，**不需要数据库/后端/卷**；所有工程数据保存在浏览器 IndexedDB 与导出的 JSON 文件中。

### 测试账号

**本应用无登录、无账号体系、无后端服务，因此没有测试账号/密码。** 打开浏览器即可使用；
所有实验数据仅存于当前浏览器的 IndexedDB（同源 `http://localhost:5173` / `http://localhost:8080`），
清空浏览器站点数据即删除。

---

## 2. 本题验证方式（命令 + 应用内面板）

仓库提供三层自动化验证，**结论均来自实际执行**（报告见 `docs/VERIFICATION.md`）：

| 命令 | 作用 | 最近一次实际结果 |
| --- | --- | --- |
| `npm run build` | `tsc --noEmit` 严格类型检查 + Vite 生产构建 | 通过：53 模块，JS 223.7 KB（gzip 77.6 KB）、CSS 18.5 KB |
| `npm run verify` | Node + tsx 运行 13 项核心核查 + 两个 512²×100 代基准，生成 `docs/VERIFICATION.md` | **13/13 PASS**；两基准各 100 代 dense/sparse/naive-reference 逐代集合完全一致 |
| `npm run smoke:dom` | jsdom + 真实 React 18 `createRoot` 挂载，模拟 23 项交互断言 | **23/23 PASS**（播放/暂停不偷跑、单步、点格检视、B0 分支、浏览器内核查、IDB 保存、JSON 导出、撤销） |
| `npm run check` | 依次执行上面三条 | 全绿 |

应用内也可直接验证：右侧 **「验证核查」** 标签页运行与 `npm run verify` 同一套 `runVerification()`
（含真实 IndexedDB 事务往返）；**「性能基准」** 标签页可分别运行两个 512×512 场景，
带进度、取消按钮与 100 行逐代对照表。

### 规定核查项与实测证据（摘要）

- **B3/S23 三格横闪烁子**：12×12 固定边界，gen1 为竖三格 `{(5,4),(5,5),(5,6)}`，gen2 与初态 144 格逐格相同（两代恢复）。
- **五格滑翔机**：32×32 固定边界，gen4 格集合 = 初态 `{(7,6),(8,7),(6,8),(7,8),(8,8)}` 平移 **(+1,+1)**
  = `{(8,7),(9,8),(7,9),(8,9),(9,9)}`；gen8/gen16 分别平移 (2,2)/(4,4)。
- **B0/S∅ 全空世界**：16×16 全空，fixed0 与 torus 下第一代均 **256/256 全活**
  （密集路径判格 256；稀疏 Set 路径因 B0 显式全域扫描，同样全活）；第二代因 S 空全死。
- **同步旧代规则**：`stepDense` 只读取旧缓冲、写入全新 `Uint8Array`，调用后输入网格字节不变；
  Workbench 连续 5 代历史与朴素参考链逐格一致。
- **环面**：5×5 上 `(0,0)` 经模运算看到对角 `(4,4)`（n=1），固定边界看不到；
  12×12 环面滑翔机 40 代三引擎逐代一致，每 4 代等于模宽高平移 (k,k)，始终 5 格。
- **固定边界不扩画布**：20×20 滑翔机从 (2,2) 撞右下固定角，运动构型的越界续行被丢弃，
  gen≈63 形成角落 2×2 静止块 `{(18,18),(19,18),(18,19),(19,19)}` 并保持；200 代与参考实现一致，画布始终 20×20。
- **全满/全空**：固定 10×10 全满 B3/S23 → gen1 恰为四角（角格 n=3 命中 S3）→ gen2 全空；
  环面全满 → gen1 全空（每格 n=8，S 不含 8）；Conway 全空 20 代恒空。
- **PRNG**：`mulberry32(seed=20261204)` 行优先抽取 262144 次，同种子逐格复现，异种子不同；
  实测活格 131,412（密度 0.5013）。方法/种子/密度/抽取次数随实验 JSON 持久化。
- **JSON 往返**：含 4 代历史的实验序列化后解析，历史逐格相同，`current` 与 `history[generation]` 强校验；
  用载入状态续算下一代与原运行一致；篡改游标被拒绝。
- **版本/分支语义**：连续改规则→边界→尺寸产生 3 个新 Run，默认 Run 原样可回看；
  `undoBranch()` 精确回到父 Run；编辑提交为原子新分支；播放暂停后等待 150ms 游标不动，`stepOnce` 恰 +1。
- **取消**：基准预取消只保留 gen0；运行中在第 8 代置取消令牌后循环在代首退出。
- **IndexedDB**：`experiments` store 的 put/get/getAll/delete 与 `kv` autosave 在 fake-indexeddb 下由同一 `IdbStore` 类往返成功；
  DOM 冒烟在真实 React 应用内完成一次保存→列表→载入链路。

### 512×512 × 100 代性能/遥测（Node 实测，完整逐代表见 `docs/VERIFICATION.md`）

| 场景 | 引擎 | 判格合计 | 活邻居累计 | 驻留 | 耗时 |
| --- | --- | --- | --- | --- | --- |
| 仅 5 格滑翔机（起点 240,240） | 密集双缓冲 | 26,214,400（每代固定 262,144） | 4,000 | 双数组 524,288 B；Set 峰值 5 条；候选 Map 峰 22 | 密集 3.64 s / 稀疏 0.002 s / 参考 1.01 s |
| 固定种子半活（mulberry32-20261204, p=0.5，初态 131,412 活） | 密集双缓冲 | 26,214,400 | 28,820,965 | 双数组 524,288 B；Set 峰值 131,412；候选 Map 峰 261,106 | 密集 4.17 s / 稀疏 5.18 s / 参考 1.26 s |

两个场景 100 代中 **dense、sparse-set、naive-reference 三条独立实现的活格集合逐代全部一致（0 个不一致代）**。
绘图工作量口径：每帧写入 262,144 像素 = 1,048,576 B RGBA（浏览器面板还会实测 `putImageData/drawImage` 耗时与相对上一代变化格数）。
结论与题目预期一致：**稀疏实现对稀疏图样极省（判格 2,200 vs 26,214,400），但稠密半活时 Map/Set 操作反而慢于连续数组**；
生产引擎因此选定**双缓冲密集数组逐格扫描**，稀疏实现作为对照与遥测来源，且 B0 时强制完整覆盖全域。

> 说明：本交付容器内没有 Docker CLI / 容器运行时，因此**未在此环境实际执行 `docker compose build`**；
> Dockerfile 构建阶段执行的正是上面已验证通过的 `npm ci && npm run build`。浏览器内交互由 jsdom DOM 冒烟覆盖，
> 未在真实 Chromium 中做像素级截图比对（核心演化正确性由三引擎逐代对照保证）。

---

## 3. 使用指南

1. **画一个小图样**：左侧选「画笔」（或「橡皮」「矩形」），在画布上按住拖动。整笔在松开时一次性提交为**新初态分支**（一次撤销点）；快速拖动会按 Bresenham 补线，不会断笔；`Esc` 取消当前笔画。
2. **单步看生长**：底部播放条用「播放/暂停」「逐代前进」「上一代/初态/最新」与代际滑块；速度 1–60 代/秒。快捷键：`空格` 播放暂停、`→` 单步、`←` 回看一代、`Ctrl/⌘+Z` 撤销分支。
3. **改规则重试**：在「规则代号 B/S」区点击 0–8 计数或选预设（Conway B3/S23、HighLife B36/S23、Seeds B2/S∅、**B0/S∅ 自发生**、Day&Night、Maze）。**每次规则/边界/尺寸变更都立即建立新运行**，以当前显示格为初态；旧运行在左下「运行分支」列表中随时点回查看，状态与代号一一对应。
4. **边界与尺寸**：宽高 4–512（≥4 保证环面八邻位置不重复）；边界可选「固定域外 0」（图样触边即按死格处理，**画布永不扩张**）或「环面模宽/模高」（跨边相接）。
5. **设种子随机**：输入 32 位种子（或骰子按钮随机取种子值）与密度，生成 `mulberry32` 半活初态；具体算法与种子写入工程元数据。
6. **点格看判定来源**：选「检视」工具点击任意格，右侧「格子检视」显示上一代 3×3 邻域图（越界槽位 `∅`、环面绕接蓝框）、活邻数、命中的 B/S 子句与中文判定解释。
7. **保存与回看**：
   - 「保存工程」写入 IndexedDB 实验库（右侧「实验库」可载入/删除）；
   - 任何变更后约 0.9 s 自动写 autosave，刷新页面自动恢复当前运行；
   - 顶栏「导出 JSON」下载完整工程（当前状态、初态、全部历史、代号规则、边界、尺寸、PRNG 方法/种子、游标、谱系）；「导入 JSON」严格校验后载入，可从保存代继续演化；
   - 播放条右侧指定代次与每格像素（4/8/16），「下载 PNG」导出该代像素图。
8. **看性能与正确性**：右侧「实时遥测」看最近一代判格数/邻位槽/活邻累计/出生死亡存活/数组与 Set 驻留/渲染工作量与活格曲线；「性能基准」跑 512² 两场景；「验证核查」跑 13 项套件。

### 版本与异步安全模型

- 每个 `Run` 绑定不可变 `config`（宽高/边界/规则）与 `history[]`（`history[0]` 为初态，`history[cursor]` 为当前显示）；
- Workbench 维护四个独立版本号 `initial / config / cursor / display` 与单调 `revision`、异步纪元 `epoch`，顶栏实时可见；
- 播放由 `PlaybackController` 递归定时器驱动，`pause()` 清除定时器并使令牌失效；**画布按下编辑的第一动作就是暂停播放**，随后整笔草稿原子提交新分支；旧定时回调/旧基准任务凭令牌或取消令牌失效，不可能覆盖新笔划；
- 所有演化是同步双缓冲步进，不存在“半代状态”。

---

## 4. 架构与目录

```
.
├── Dockerfile / docker-compose.yml / docker/nginx.conf   # 一键容器交付
├── index.html
├── package.json / tsconfig.json / vite.config.ts
├── docs/VERIFICATION.md                # npm run verify 实际生成的完整报告（含 200 行逐代对照表）
├── scripts/
│   ├── verify-core.ts                  # Node 验证入口：13 核查 + 双 512 基准 + 报告生成
│   ├── dom-setup.ts                    # jsdom/fake-indexeddb/Canvas mock 环境
│   └── dom-smoke.tsx                   # 23 项真实 React 交互冒烟
└── src/
    ├── main.tsx / App.tsx / styles.css
    ├── ui/types.ts
    ├── core/
    │   ├── types.ts                   # 类型、八邻偏移、遥测/判定结构
    │   ├── rule.ts                     # B/S 规范化、代号、预设、边界标签
    │   ├── prng.ts                     # mulberry32 与固定基准种子
    │   ├── patterns.ts                 # 滑翔机/闪烁子、放置、集合对照、平移裁剪
    │   ├── edit.ts                     # Bresenham 画笔、矩形、清空、尺寸映射
    │   ├── engine.ts                   # stepDense 双缓冲 / stepSparse 集合 / stepReference 朴素参考 / describeCell
    │   ├── bench.ts                    # 512 场景、三引擎逐代对照、遥测聚合、可取消分块运行
    │   ├── verify.ts                   # 13 项核查套件（浏览器与 Node 同源）
    │   ├── workbench.ts                # Run 分支、版本向量、epoch、撤销、PlaybackController
    │   └── codec.ts                    # 实验 JSON 序列化/严格解析/base64 网格
    ├── storage/idb.ts                  # IndexedDB experiments + kv(autosave)，可注入 factory
    ├── render/canvasRender.ts          # ImageData 像素绘制、覆盖层、指定代 PNG
    └── components/                    # CanvasView / LeftPanel / PlaybackBar / Inspector /
                                        # MetricsPanel / BenchPanel / VerifyPanel / LibraryPanel / icons
```

**引擎实现选择**：生产路径为 `stepDense` —— 两份 `Uint8Array` 双缓冲、行优先逐格扫描、计数集合用 9 长度查表；
`stepSparse` 维护活格 `Set<number>` 与候选邻居 `Map<number,number>`，用于稀疏/稠密权衡对照；
`stepReference` 是最直白的嵌套循环 + `Array.includes` oracle。三者在全部核查与 200 个 512 代基准代次上逐格一致。

## 5. 数据与隐私

应用为纯前端静态站点，**无任何网络请求/上报**（依赖仅 React 与构建工具；运行时无外部服务）。
工程数据只写入浏览器 IndexedDB 与用户主动下载的 JSON/PNG 文件。Docker 镜像仅用 nginx 托管静态文件。
