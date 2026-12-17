# 云养鱼 · 技术架构设计

| 项 | 内容 |
|---|---|
| 文档版本 | v1.2（技术评审修订版） |
| 对应设计 | [`design.md`](./design.md) v3.1 · [`art-style.md`](./art-style.md) |
| 接口定义 | [`data-interface.md`](./data-interface.md) v1.1 |

---

## 1. 技术选型

| 模块 | 选型 | 说明 |
|---|---|---|
| 前端框架 | React 18+ + TypeScript + Vite | 以 Vite 模板当前稳定版为准 |
| 状态管理 | Zustand | 轻量；保存态与瞬态 UI 分离 |
| 样式 | Tailwind CSS v4（或 v3） | v4 用 CSS `@theme` 配置（无 tailwind.config.ts）；v3 保留 tailwind.config.ts |
| 渲染 | DOM + CSS 动画 + SVG | 玻璃高光、水面、气泡用 CSS；鱼用 SVG + `transform` |
| 引擎 | 自研纯函数 `src/game/` | 不依赖 React / 浏览器 API，可单测、可服务端复算 |
| 存档 | localStorage + JSON（带 version） | 本地优先，P0 零后端 |
| 音频 | WebAudio 合成 | 零版权素材 |
| 测试 | Vitest + Playwright | 引擎单测 + 主流程 E2E |
| 部署 | Vercel / Netlify | 静态站点 |
| 云端（P2） | Supabase Auth + Postgres + Edge Functions | 云存档、排行榜、服务端复算 |
| 渲染升级（P2） | PixiJS / Canvas | 鱼、粒子、造景变多后再上 |

**不引入的东西**：游戏引擎（Phaser 等）、UI 组件库（避免体积与风格冲突，用 Tailwind 自建少量原子组件）、后端框架（P0 不需要）。

**依赖纪律**：运行时依赖保持极小（`react`、`react-dom`、`zustand`；图标按需 `lucide-react`）；开发依赖 `vite`、`typescript`、`tailwindcss`、`vitest`、`@playwright/test`、`eslint`。新增运行时依赖需说明体积与替代方案。

---

## 2. 总体分层

```
┌─────────────────────────────────────────────────────────────┐
│  UI 层 (React)                                              │
│  features/*  components/*      —— 订阅 store，渲染，捕获输入  │
├─────────────────────────────────────────────────────────────┤
│  渲染瞬态层 (非 React state)                                 │
│  features/fish/swarm.ts        —— rAF 更新鱼坐标 / transform │
│  features/fx/*                 —— 气泡、飘字、食物颗粒        │
├─────────────────────────────────────────────────────────────┤
│  状态层 (Zustand)                                            │
│  store/saveStore.ts   —— 持久化状态 + actions                 │
│  store/uiStore.ts     —— 面板开关、选中、toast（不持久化）     │
├─────────────────────────────────────────────────────────────┤
│  规则层 (纯函数, 无 React/无 DOM/无随机副作用)               │
│  game/advance.ts       —— 时间推进与离线结算                  │
│  game/rules/*          —— temp / clarity / oxygen / fish /    │
│                          economy / shop / bag / tasks / rating│
│  game/selectors.ts     —— isMature / moodTarget / calcRates   │
│  game/rng.ts           —— 确定性随机                          │
├─────────────────────────────────────────────────────────────┤
│  数据与存档层                                                │
│  data/*                —— 鱼种、设备、绿植造景、药品、商店     │
│  game/balance.ts       —— 所有数值常量（单一事实来源）        │
│  lib/storage.ts save.ts migrate.ts date.ts audio.ts           │
├─────────────────────────────────────────────────────────────┤
│  浏览器能力                                                  │
│  localStorage · requestAnimationFrame · WebAudio · Clipboard │
└─────────────────────────────────────────────────────────────┘
```

**依赖方向（必须遵守）**：

- `features/components → store → game | lib（适配器） → data/balance`
- `game/` 只依赖 `game/*` 与 `data/*`；不得 import React、zustand、DOM API，也不得 import `lib/` 中的浏览器适配器（纯日期工具放 `game/date.ts`）
- `lib/save.ts`、`lib/migrate.ts` 仅以 `import type` 引用 `game/types`；`lib/storage.ts` 不感知游戏规则
- `store` 是唯一同时接触 `game` 与 `lib` 的层；`main.tsx` 负责装配

---

## 3. 目录结构

```text
cloud-fish/
├─ src/
│  ├─ game/                    # 纯逻辑引擎
│  │  ├─ balance.ts            # 所有数值常量
│  │  ├─ types.ts              # 领域类型（见 data-interface.md）
│  │  ├─ rng.ts                # mulberry32 + seed 哈希
│  │  ├─ date.ts               # 本地日界 / 日期串（纯函数，显式传入 now）
│  │  ├─ advance.ts            # advance(save, now) 结算入口
│  │  ├─ selectors.ts          # isMature / moodTarget / produceAmount / calcRates
│  │  └─ rules/
│  │     ├─ temp.ts            # 室温曲线、加热棒、换水温度
│  │     ├─ clarity.ts         # 清澈度速率与滤材
│  │     ├─ oxygen.ts          # 溶氧速率与上限
│  │     ├─ fish.ts            # 鱼状态步进、疾病、死亡、产币
│  │     ├─ economy.ts         # 喂食、换水、清洗、收币、用道具、加热棒目标
│  │     ├─ shop.ts            # canBuy / buy（购买入背包）/ 换缸
│  │     ├─ bag.ts             # 背包装备 / 造景 / 打氧袋过温过水 / 入缸
│  │     ├─ tasks.ts           # 每日任务进度
│  │     └─ rating.ts          # 每日评分（P1）
│  ├─ data/
│  │  ├─ fish.ts               # 鱼种定义
│  │  ├─ equipment.ts          # 过滤器三档、加热棒、打氧泵、自动喂食器
│  │  ├─ decorations.ts        # 绿植、底砂、石头、沉木
│  │  ├─ consumables.ts        # 鱼食、药品、耗材
│  │  ├─ tanks.ts              # 小/中/大缸
│  │  ├─ shop.ts               # 商店分类、排序、上架
│  │  ├─ tasks.ts / achievements.ts / events.ts
│  ├─ store/
│  │  ├─ saveStore.ts          # 保存态 + actions（调用 game/）
│  │  ├─ uiStore.ts            # 面板、toast、选中参数、选中的鱼袋、拖拽中物品
│  │  └─ loop.ts               # 1s tick 调度、visibility 处理
│  ├─ lib/                     # 浏览器适配层（仅 store / main 引用）
│  │  ├─ storage.ts            # localStorage 读写 + 备份 + 降级 + storage 事件
│  │  ├─ save.ts               # createNewSave / load / save（type-only 引用 game/types）
│  │  ├─ migrate.ts            # 版本迁移（type-only 引用 game/types）
│  │  └─ audio.ts              # WebAudio 合成音效
│  ├─ features/
│  │  ├─ tank/                 # TankView、WaterBoard、玻璃/水面/灯光/浑浊
│  │  ├─ fish/                 # FishSprite、swarm.ts、状态气泡
│  │  ├─ actions/              # 操作栏、道具使用
│  │  ├─ shop/                 # ShopPanel、ShopTabs、ShopItemCard、TankPicker
│  │  ├─ bag/                  # BagDrawer、FishBagSprite、BagPopover、dnd.ts
│  │  ├─ fx/                   # 气泡、金币气泡、飘字、食物颗粒
│  │  ├─ tasks/                # 每日任务、评分、成就
│  │  ├─ codex/                # 图鉴
│  │  └─ report/               # 离线报告、日志、纪念册
│  ├─ components/              # Modal、Toast、Button、Bar、ErrorBoundary 等原子组件
│  ├─ App.tsx
│  └─ main.tsx
├─ tests/game/*.test.ts        # 引擎单测 / 黄金快照 / 配置校验
├─ tests/fixtures/*.json       # 存档 fixture 与 8h 离线期望快照
├─ e2e/*.spec.ts               # Playwright
├─ public/
├─ prototype/index.html        # 设计原型（单文件，演示用）
├─ docs/
├─ Agent.md
├─ package.json
├─ vite.config.ts
└─ tailwind.config.ts
```

---

## 4. 引擎设计

### 4.1 纯函数边界

```ts
// game/advance.ts
export function advance(save: SaveData, now: number, opts?: AdvanceOptions): AdvanceResult
// 返回新的 SaveData（不可变更新或结构化克隆）+ report；不修改入参
```

- 不直接读 `Date.now()`：`now` 由调用方传入（便于测试与回放）。
- 不直接 `Math.random()`：使用 `rng(seed, stepKey)`。
- 不读写 localStorage：存档由 `store/lib` 负责。
- 每次调用内部按固定步长推进：`STEP_MS = 60_000`（离线），在线调用可以 1s 步长（`stepMs` 可配置），公式按 `dt / 3_600_000` 缩放。

### 4.2 单步 tick 顺序

```
advance(save, now):
  elapsed = now - save.savedAt
  if elapsed < 0 → 时间回拨：不结算，savedAt = now，返回 rollback 警告
  capped = min(elapsed, 8h)
  offline = elapsed > 5min
  buff = offline && checkGoReady(save)          # 安心出门
  track = new OfflineTracker()
  for each step (默认 1 分钟，刚好整除 capped):
      step(save, dt, stepNow, { offline, buff, track })
  save.savedAt = now
  return { save, report: buildReport(...) }

step(save, dt, now, opts):
  1. tank.roomTemperature = roomTempCurve(now) + eventModifier
  2. 温度：向室温靠拢 0.6℃/h；加热棒向目标 2℃/h（不制冷）
  3. 硝化 cycle += filter.cycleRate × eff × dt
  4. 滤材效率 -= decay × dt
  5. 清澈度：自然 + 硝化 + 过滤（+ 换水/喂食为瞬时操作，不在 tick 内）
  6. 溶氧：泵 + 过滤 + 绿植（开/关灯、液肥）+ 鱼（含温度代谢）→ clamp 0..o2Cap(T)
  7. 自动喂食器（P1）：nextFeedAt 到点 → 自动喂食（扣库存）
  8. 每条鱼：饱食 → 心情 → 健康 → 成长 → 疾病判定 → 产币结算 → 死亡判定
  9. 任务/统计累计（P1 评分采样）
  10. 事件写入 log（只记重要事件，不记每次产币）
```

补充约定：

- **鱼袋不进 tick**：过温进度用绝对时间计算（`(now - floatSince) / thermoMinutes`），过水 / 入缸由用户动作触发；离线期间只需在报告中列出离线完成过温的鱼袋。
- **超过 8h 部分不模拟**：调用 `advance` 时，模拟开始前将已成熟鱼的过旧 `nextProduceAt`（`<= now - simulatedMs`）向后对齐，不补发、不衰减；待收不受影响。
- 设备摆放位置 `equipPos` / 造景 `x` 只存坐标，不参与数值结算。
- **顺序依赖**：先更新温度再计算溶氧（上限依赖温度）；同一 step 内的速率均读取步初状态，步内不重复读取派生值。
- **防御式边界**：每条鱼的产币循环带 guard（单步最多推进 3 期）；所有数值写入前 clamp；`advance` 收到非法 `now`（非有限数字）或结构损坏的 save 时抛出 `RangeError`（调用方统一兜底），业务错误才走 `ActionResult`。

### 4.3 确定性随机

- 使用 mulberry32：`rng(seed, key)`；`key` 用混合哈希生成（避免简单 XOR 相关）：`mixKey(seed, stepIndex, hashString(fishId), salt)`，同一步内不同用途用不同 salt（disease=1、event=2…）。
- 疾病等概率判定按 `ratePerHour × dtH` 缩放，保证在线 1s 步长与离线 1min 步长的期望一致（随机消耗次数可能不同，属预期）。
- 确定性契约：同 `seed` + 同初始存档 + 同操作序列 + **同步长** → 完全相同结果（黄金快照测试固定 1 分钟步长）；禁止在 rules 里使用 `Math.random()` / `Date.now()`。

### 4.4 在线 / 离线调度

- `store/loop.ts`：`setInterval(1000)` 调 `advance(save, Date.now())`，写回 save 并更新 `savedAt`（不立即写盘，见 6.3）。
- 应用启动（`load`）时：读档 → `advance(save, Date.now())` 一次性结算（可能跨 8h）→ 有离线报告则弹窗。
- `visibilitychange` 回前台：立刻补一次 `advance`（后台标签页定时器会被节流）。
- 全部 `advance` 调用同步且串行（`loop.ts` 内用 `inTick` 防重入）；定时器漂移不丢时间（始终用 `now − savedAt` 计算 elapsed）。
- 页面隐藏时：暂停视觉循环（rAF 浏览器会自动暂停，恢复后首帧重建缓存坐标）；后台定时器被节流不影响正确性。
- 启动 / 回前台结算后，若存在离线报告则先展示报告阻断操作，确认后再进入游戏。
- 时间回拨：`now < savedAt` → 不结算，`savedAt = now`，记 warning 并写入日志（`log.kind = 'system'`）。

### 4.5 性能

- 8h 离线 = 480 步 × 最多 5 条鱼；预算：单次 `advance` < 30ms（中端笔记本），1s tick < 2ms。
- 在线每秒 1 次 `advance`，UI 只订阅需要的切片（Zustand selector），避免整树重渲染；派生值（`calcRates`、`moodTarget`）按 tick 缓存，不落存档。
- 资源预算：首屏 JS（gzip）≤ 180KB、CSS ≤ 30KB；LCP ≤ 2.0s（中端移动）；5 鱼 + 50 个特效节点时 rAF 60fps。
- 不用 `structuredClone` 克隆 UI 状态；仅克隆 `SaveData`（< 50KB）；无变化的 tick 可复用对象引用。

---

## 5. 状态管理

### 5.1 两个 store

| store | 内容 | 持久化 |
|---|---|---|
| `saveStore` | `SaveData`（玩家、鱼缸、鱼、库存、任务、日志…） | 是（经 `lib/save.ts`，不是 zustand/persist 自动写到 localStorage 每次变更） |
| `uiStore` | 当前面板（shop / bag / report / codex）、商店 Tab、选中的水质参数、toast、连击计数、选中的鱼袋（`selectedBagId`）、拖拽中的背包物品（`dragPayload`） | 否 |

- 所有修改走 action：`feed()`、`waterChange()`、`cleanFilter()`、`toggleLight()`、`collectCoins(fishId?)`、`setHeaterTarget(temp)`、`buy(itemId)`、`useItem(id)`、`placeFishBag(bagId,x,y)`、`mixBagWater(bagId)`、`releaseBag(bagId, confirmed)`、`takeBagBack(bagId)`、`placeDecorFromBag(defId,x)`、`installEquipmentFromBag(id,x)`、`uninstallEquipment(id)`、`removeDecoration(uid)`、`tick()`。
- action 内部：调用 `game/rules/*` 纯函数 → 写回 store → 调用 `markDirty()`（触发写盘节流）。
- 关键操作（喂食、换水、购买、收币、用道具、放入 / 入缸 / 安装 / 卸下）立即 `save()`；tick 仅每 10s 落盘一次。
- 统一 action 包装 `runAction(fn)`：取当前 save → 调纯函数 → 失败时 `ErrorCode → 文案` 并 toast → 成功时 `set(save)` + 写盘 + 瞬态反馈（飘字 / 音效）；组件不直接拼错误文案。
- 订阅粒度：组件用窄 selector（`useSave(s => s.player.coins)`、`useSave(s => s.tank.fish)`）；禁止整树订阅。
- `tick()` 只更新 saveStore；`App` 外包 `ErrorBoundary`：渲染崩溃时提供「重载 / 从备份恢复」。

### 5.2 不可变与克隆

- `advance` 内部对 working copy 操作，返回新对象；或使用 `structuredClone`（存档很小，< 50KB）。
- 禁止在组件中直接修改 `save`。

---

## 6. 存档设计

### 6.1 键与版本

| key | 说明 |
|---|---|
| `cloud-fish:save` | 当前存档 JSON（含 `version`） |
| `cloud-fish:backup` | 上一次成功加载 / 保存的备份 |
| `cloud-fish:settings` | 设置（音效、画质）可放 save 内，P0 放 save 内 |

- `version: 2`，每次破坏性结构变更必须 `version + 1` 并补 `migrate`。
- `migrate(raw)` 链式升级；未知版本 / 解析失败 → 尝试 backup → 仍失败则新建存档并保留损坏副本 `cloud-fish:save-corrupt`。

### 6.2 时间保护

- `now < savedAt`：不结算、告警、校正 `savedAt = now`。
- `now - savedAt > 8h`：截断为 8h。
- 离线报告注明是否截断。

### 6.3 写盘策略

- 关键操作后立即写（会先调用一次 `advance` 对齐时间）。
- tick 每 10 秒写一次。
- `visibilitychange`（hidden）与 `pagehide` 立即写。
- 写盘为同步 `localStorage.setItem`。**`savedAt` 语义 = 最后一次结算时间**：`save()` 只负责序列化当前 save，不把 `savedAt` 改成写盘时刻（否则未结算时间会丢失）；写盘前若需对齐时间，先显式 `advance(save, now)`。
- 写盘失败不阻断游戏操作（见 6.4）。

### 6.4 异常兜底

- **写入失败**（`QuotaExceededError`、Safari 隐私模式禁用 localStorage）：捕获异常 → 切换内存存档模式 → 顶部警告横幅（“当前无法保存，刷新会丢失进度”）→ 提供导出存档入口（P1）。
- **读取 / 校验失败**：按 `data-interface.md` 6.5 校验 → 失败回退 `backup` → 仍失败则新建存档并把损坏内容写入 `cloud-fish:save-corrupt`（仅保留 1 份）。
- **备份时机**：首次加载成功时、执行 `migrate` 前各写一次 `backup`；**不随每次 10s 定时写盘重复写两份**。
- **多标签页**：监听 `storage` 事件（或 `BroadcastChannel('cloud-fish')`）；检测到其他标签页写入后，本页停止写入并提示「已在其它标签页更新」→ 用户重载同步，避免双写互相覆盖。
- **原型隔离**：`prototype/index.html` 使用独立 key `cloud-fish-prototype-v1`，与正式 key 隔离。

### 6.5 存档容量与限制

- `SaveData` 典型大小 < 20KB（100 条日志 + 5 条鱼 + 少量配置）；上限约 50KB，远低于 localStorage 5MB 限额。
- 日志固定上限 100 条（超出丢弃最旧）；导入存档（P1）限制 ≤ 200KB 并走校验规则。

---

## 7. 渲染架构

### 7.1 分层

- **静态层**：玻璃框、底砂、背景、灯光（CSS）。
- **造景层**：按 `tank.decorations` 渲染 SVG（绿植 / 石头 / 沉木），位置由 `x` 百分比决定。
- **设备层**：过滤器 / 加热棒 / 打氧泵 / 自动喂食器，位置由 `equipPos[id]` 决定（顶部或底部对齐）。
- **鱼层**：每条鱼一个 `FishSprite`（DOM + SVG）；位置由 `swarm.ts` 在 rAF 中直接写 `style.left/top/transform`，**不进 React state**；分鱼种 CSS 摆尾 / 鳍动画。
- **鱼袋层**：缸内过温中的打氧袋（塑料袋 + 袋内鱼 + 过温进度标签），点击打开 `BagPopover`。
- **特效层**：金币气泡、食物颗粒、飘字、气泡；事件触发，元素自行清理。
- **遮罩层**：浑浊遮罩（透明度由 clarity 映射）、夜间遮罩（lightOn）、灯光光束。
- **SVG id 唯一性**：内联 SVG 的渐变 / clipPath id 按「用途 + 鱼种」命名（如 `gb-goldfish`）；不要按实例生成随机 id，也不要让不同颜色的 SVG 复用同一 id（浏览器取第一个定义）。
- **层级（z-index）**：底砂 3 → 造景 / 设备 4 → 鱼 5 → 鱼袋 6 → 特效 7 → 浑浊 8 → 夜景 9 → 玻璃高光 10 → 标签 11 → 拖放提示 12 → 鱼袋面板 40。遮罩一律 `pointer-events: none`，仅鱼 / 鱼袋 / 金币气泡 / 面板可点击。

### 7.2 鱼群 swarm

- 数据：`Map<fishId, { el, x, y, vx, vy, target, state, feedUntil, flip }>`，坐标为鱼缸百分比。
- 每帧：
  - 从 saveStore 读取鱼的轻量状态快照（每 1s 更新一次，不在每帧读 store）。
  - 状态机：`sleep`（关灯，慢速贴底）/ `gasp`（O2 < 30，贴水面）/ `sick`（慢速躲角落）/ `wander`（随机目标点）/ `feed`（追食物目标）。
  - 边界转向、朝向翻转、轻微上下浮动。
- React 只负责：创建 / 销毁 sprite（鱼数量变化）、每 1s 更新状态 class 与金币气泡。
- 视角：`document.hidden` 时跳过更新；恢复后先重算一次坐标与鱼缸缓存尺寸（`ResizeObserver` 更新缓存）。
- 状态切换平滑：速度 / 目标点用缓动，避免瞬移；新入缸鱼从落点开始。

### 7.3 性能预算

- 5 条鱼 + 少量粒子：60fps；rAF 内不做布局读取（缓存鱼缸尺寸，`ResizeObserver` 在 resize 时更新）。
- React 每秒最多一次低频重渲染（HUD、鱼卡片、水质）。
- 不使用 `backdrop-filter` 于大面积区域（低端设备性能）。
- `prefers-reduced-motion: reduce`：关闭持续型 CSS 动画与大幅游动，仅保留必要状态切换。

### 7.4 拖放交互（背包 → 鱼缸）

- 桌面端：HTML5 Drag & Drop。背包卡片 `draggable`，`dragstart` 写入 `dragPayload { kind: 'bag' | 'decor' | 'equip', id }`（同时写 `dataTransfer.text/plain` 作为回退），鱼缸 `dragover` 高亮、`drop` 时根据 `getBoundingClientRect()` 计算落点百分比 `(x, y)`，调用对应的 `place* / install*` action。
- 移动端 / 键盘：点击卡片走「点击快速放入」等价路径（默认 x = 50）；放入后可在背包抽屉的「已安装 / 已摆放」里收回 / 卸下重放。
- 拖拽状态放 `uiStore`（不持久化）；拖拽过程中不做高频 React 重渲染；放下后统一 `renderAll()`。
- 鱼缸尺寸变化（小 / 中 / 大）只影响百分比坐标的渲染尺寸，不需要迁移已保存的 `x` / `y`。

### 7.5 交互与可访问性

- 键盘可达：所有按钮 / 卡片可 Tab 聚焦并有可见 focus ring；`Esc` 关闭模态与抽屉；模态打开时焦点陷阱（focus trap）+ 关闭后归还焦点。
- `aria-live="polite"` 用于 toast 与离线报告摘要；状态不只靠颜色区分（同时有文字 / 图标）。
- 移动端：底部操作栏吸底；背包抽屉全宽底部弹出；拖放退化为点击快速放入。
- 改名（P1）与导入存档：名字长度 ≤ 12 字符，过滤控制字符 / HTML；**任何存档字符串不得直接拼进 `innerHTML`**（用 React 文本节点，必要时 escape）。

---

## 8. 配置与数值

- `game/balance.ts`：全局常量（时长、倍率、阈值、初始值、速率）。
- `data/*.ts`：内容配置（鱼种、设备、绿植造景、耗材、商店分类、任务、成就、事件），强类型 + `as const`。
- 商店卡片展示的文案与效果从配置生成，避免 UI 与数值不一致。
- 调参只改 `balance.ts` / `data/*`，不改 `rules/` 公式；改公式必须同步 GDD 与测试。
- 配置自检（dev + 单测）：价格 ≥ 0、鱼种舒适 / 安全温度区间合法、造景 mood 合计可达上限、商店上架项均有定义；配置错误在开发环境加载时直接抛错。
- 文案与数值同源：商店卡片、水质看板、离线报告的说明文案从配置 / 平衡表派生，避免手写数字漂移。

---

## 9. 音频

- `lib/audio.ts`：惰性创建 `AudioContext`（首次用户手势后）；合成短音（sine/triangle + 包络）：collect、combo、feed、water、buy、warn、offline。
- 静音开关写入 `player.settings.sound`。
- 页面隐藏时自动 suspend；首次用户手势后 resume。
- 同时最多 4 个并发音源，master gain ≤ 0.35；静音时直接跳过合成。
- 音效触发点与视觉反馈同源（同一个 action 回调），避免 UI 与声音不一致。

---

## 10. 测试策略

| 层级 | 工具 | 范围 |
|---|---|---|
| 引擎单测 | Vitest | 每个 rate、clamp、离线 8h、回拨、确定性、商店 / 背包 / 打氧袋、道具、产币时刻表、滤材下限 |
| 黄金快照 | Vitest | 固定 seed + 固定 1 分钟步长：8h 离线前后快照与 report 全量对比 |
| 性质 / fuzz | Vitest（可选 fast-check） | 随机操作序列下：参数在边界内、无 NaN、金钱非负、槽位与容量不超限 |
| 存档 | Vitest | `migrate`、校验规则、损坏回退、backup 时机 |
| 组件测试（可选） | Vitest + Testing Library | 水质看板文案、商店标签、报告渲染、焦点陷阱 |
| 配置校验 | Vitest | `data/*` 引用完整性、价格 / 区间合法性、商店上架项有定义 |
| E2E | Playwright | 主流程与二次确认；用 `page.clock` 控制时间快进 |
| 性能 | Lighthouse / 手动 | 首屏预算（JS ≤ 180KB gz、LCP ≤ 2s）、rAF 帧率 |

- 引擎测试先行：先写 `calcRates` / `advance` 用例，再接 UI。
- 固定 fixture：`tests/fixtures/save_v1.json`、`save_v2.json`，以及 `offline_8h_expected.json` 黄金快照。
- 覆盖率目标：`src/game/` ≥ 90%；`src/lib/migrate.ts`、`src/lib/save.ts` 关键分支全覆盖。

---

## 11. 部署与 CI

- 静态站点部署 Vercel / Netlify；`npm run build` 输出 `dist/`；SPA fallback 指向 `index.html`；开启 gzip / brotli 与静态资源长期缓存（带 hash）。
- 环境变量仅 P2 需要（`VITE_SUPABASE_URL`、`VITE_SUPABASE_ANON_KEY`）；`.env*` 不入库。
- CI：`npm ci` → `typecheck` → `lint` → `vitest --coverage` → `build` → `playwright`（PR 与 main 均跑）；单测 / 类型 / 构建失败即阻断。
- 发版：`main` 自动部署；构建产物体积检查作为可选门禁（超出 4.5 预算警告）。

---

## 12. 云存档演进（P2 预留）

- `SaveData` 是纯 JSON，可直接作为 cloud save 负载。
- 客户端登录 Supabase Auth（匿名 / 邮箱）；`saves` 表按 `user_id` 唯一。
- 同步策略：`savedAt` 后写胜出；离线结算在 Edge Function 用同一份 `advance` 引擎复算，防止改本地时间。
- 安全：`VITE_SUPABASE_ANON_KEY` 为公开 anon key，权限完全依赖 RLS；`service_role` 密钥只放服务端（Edge Function secrets）。客户端上传的 `payload` 在服务端按 `SaveData` 结构与数值边界校验后再落库。
- 引擎共享：`advance` 抽成共享包（如 `packages/engine` 或构建产物），前端与 Edge Function 使用同一版本；引擎版本写入存档元信息。
- 详细 API 契约见 [`data-interface.md`](./data-interface.md) 第 8 节。

---

## 13. 安全与健壮性要点

- **XSS**：所有来自存档的字符串（鱼名、日志文本）只能以 React 文本节点渲染；禁止用 `dangerouslySetInnerHTML` 拼接用户内容。
- **本地作弊**：P0 本地游戏不做强对抗，只防时间回拨与异常时钟；P2 云存档由服务端用同一 `advance` 复算离线（`settle_offline`），`allowedMs ≤ 8h`。
- **导入存档（P1）**：文件大小 ≤ 200KB；JSON 解析或校验失败即拒绝并提示，不覆盖当前存档。
- **异常边界**：`ErrorBoundary` 包裹 App；日志只记录非敏感摘要（不记录完整存档）。
- **资源清理**：React effect 与 rAF / interval / ResizeObserver 在卸载时清理；特效节点自行移除；音频节点播放结束 `disconnect()`。

---

## 14. 评审修订记录

| 版本 | 修订 |
|---|---|
| v1.0 | 初始架构（分层、目录、引擎、渲染、存档、测试、部署、云存档演进） |
| v1.1 | 同步背包 / 打氧袋 / 自由摆放 / 鱼缸尺寸；新增 7.4 拖放交互；补充 `bag.ts`、`features/bag`、`TankPicker`、actions 与 uiStore |
| v1.2 | 技术评审修订：① 修正依赖方向矛盾（`game` 不依赖 `lib`，日期纯函数入 `game/date.ts`，`lib` 仅 type-only 引用 `game/types`）；② RNG key 改混合哈希 + salt，明确“同步长才保证逐位一致”；③ 补全 8h 截断的产币期 / 待收语义；④ 重写写盘与 `savedAt` 语义，备份仅在首载与迁移前；⑤ 新增 6.4 异常兜底（localStorage 不可用 / 多标签页 / 损坏）与 6.5 容量；⑥ 补齐渲染细节（SVG id 唯一性、z-index 层级、隐藏暂停、ResizeObserver、reduced-motion）；⑦ 新增统一 action 包装 / selector 粒度 / ErrorBoundary；⑧ 测试补充黄金快照 / fuzz / 配置校验；⑨ 新增第 13 节安全与健壮性；⑩ 选型表述更新（React 18+、Tailwind v4 `@theme`）与具体性能预算 |
