# 云养鱼 · 技术架构设计

| 项 | 内容 |
|---|---|
| 文档版本 | v1.1 |
| 对应设计 | [`design.md`](./design.md) v3.1 |
| 接口定义 | [`data-interface.md`](./data-interface.md) |

---

## 1. 技术选型

| 模块 | 选型 | 说明 |
|---|---|---|
| 前端框架 | React 18 + TypeScript + Vite | 快速迭代，生态成熟 |
| 状态管理 | Zustand | 轻量；保存态与瞬态 UI 分离 |
| 样式 | Tailwind CSS | 快速搭建鱼缸 UI 与面板 |
| 渲染 | DOM + CSS 动画 + SVG | 玻璃高光、水面、气泡用 CSS；鱼用 SVG + `transform` |
| 引擎 | 自研纯函数 `src/game/` | 不依赖 React / 浏览器 API，可单测、可服务端复算 |
| 存档 | localStorage + JSON（带 version） | 本地优先，P0 零后端 |
| 音频 | WebAudio 合成 | 零版权素材 |
| 测试 | Vitest + Playwright | 引擎单测 + 主流程 E2E |
| 部署 | Vercel / Netlify | 静态站点 |
| 云端（P2） | Supabase Auth + Postgres + Edge Functions | 云存档、排行榜、服务端复算 |
| 渲染升级（P2） | PixiJS / Canvas | 鱼、粒子、造景变多后再上 |

**不引入的东西**：游戏引擎（Phaser 等）、UI 组件库（避免体积与风格冲突，用 Tailwind 自建少量原子组件）、后端框架（P0 不需要）。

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

**依赖方向（必须遵守）**：`features/components → store → game → data/balance → lib`。`game/` 与 `data/` 不得 import React、zustand、DOM API。

---

## 3. 目录结构

```text
cloud-fish/
├─ src/
│  ├─ game/                    # 纯逻辑引擎
│  │  ├─ balance.ts            # 所有数值常量
│  │  ├─ types.ts              # 领域类型（见 data-interface.md）
│  │  ├─ rng.ts                # mulberry32 + seed 哈希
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
│  ├─ lib/
│  │  ├─ storage.ts            # localStorage 读写 + 备份
│  │  ├─ save.ts               # createNewSave / load / save
│  │  ├─ migrate.ts            # 版本迁移
│  │  ├─ date.ts               # 本地日界、日期串
│  │  └─ audio.ts              # WebAudio 合成音效
│  ├─ features/
│  │  ├─ tank/                 # TankView、WaterBoard、玻璃/水面/灯光/浑浊
│  │  ├─ fish/                 # FishSprite、swarm.ts、状态气泡
│  │  ├─ actions/              # 操作栏、道具使用
│  │  ├─ shop/                 # ShopPanel、ShopTabs、ShopItemCard、TankPicker
│  │  ├─ bag/                  # BagDrawer、FishBagSprite、BagPopover、dnd.ts
│  │  ├─ tasks/                # 每日任务、评分、成就
│  │  ├─ codex/                # 图鉴
│  │  └─ report/               # 离线报告、日志、纪念册
│  ├─ components/              # Modal、Toast、Button、Bar 等原子组件
│  ├─ App.tsx
│  └─ main.tsx
├─ tests/game/*.test.ts        # 引擎单测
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

### 4.3 确定性随机

- 使用 mulberry32：`rng(seed, key)`，`key` 为整数（如 `floor(now / 1000) ^ hash(fishId) ^ salt`）。
- 疾病判定概率按 `ratePerHour × dtH` 缩放，保证在线 1s 步长与离线 1min 步长的期望一致。
- 测试：相同 `seed` + 相同操作序列 → 结果完全一致。

### 4.4 在线 / 离线调度

- `store/loop.ts`：`setInterval(1000)` 调 `advance(save, Date.now())`，写回 save 并更新 `savedAt`（不立即写盘，见 6.3）。
- 应用启动（`load`）时：读档 → `advance(save, Date.now())` 一次性结算（可能跨 8h）→ 有离线报告则弹窗。
- `visibilitychange` 回前台：立刻补一次 `advance`（后台标签页定时器会被节流）。
- 时间回拨：`now < savedAt` → 不结算，`savedAt = now`，记 warning。

### 4.5 性能

- 8h 离线 = 480 步 × 最多 5 条鱼，毫秒级。
- 在线每秒 1 次 `advance`，UI 只订阅需要的切片（Zustand selector），避免整树重渲染。
- 水质看板等派生值用 memo / selector 计算，不落存档。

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

- 关键操作后立即写。
- tick 每 10 秒写一次。
- `visibilitychange`（hidden）与 `pagehide` 立即写。
- 写盘是同步 `localStorage.setItem`（存档小，几十 KB 内），写入前先更新 `savedAt = Date.now()`？**否**：`savedAt` 是“最后一次结算时间”，`save()` 写入时保持 `savedAt` 为最后一次 `advance` 的时间，避免把未结算时间算进离线。在线 tick 每秒都会推进 `savedAt`。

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

### 7.2 鱼群 swarm

- 数据：`Map<fishId, { el, x, y, vx, vy, target, state, feedUntil, flip }>`，坐标为鱼缸百分比。
- 每帧：
  - 从 saveStore 读取鱼的轻量状态快照（每 1s 更新一次，不在每帧读 store）。
  - 状态机：`sleep`（关灯，慢速贴底）/ `gasp`（O2 < 30，贴水面）/ `sick`（慢速躲角落）/ `wander`（随机目标点）/ `feed`（追食物目标）。
  - 边界转向、朝向翻转、轻微上下浮动。
- React 只负责：创建 / 销毁 sprite（鱼数量变化）、每 1s 更新状态 class 与金币气泡。

### 7.3 性能预算

- 5 条鱼 + 少量粒子：60fps；rAF 内不做布局读取（缓存鱼缸尺寸，resize 时更新）。
- React 每秒最多一次低频重渲染（HUD、鱼卡片、水质）。
- 不使用 `backdrop-filter` 于大面积区域（低端设备性能）。

### 7.4 拖放交互（背包 → 鱼缸）

- 桌面端：HTML5 Drag & Drop。背包卡片 `draggable`，`dragstart` 写入 `dragPayload { kind: 'bag' | 'decor' | 'equip', id }`（同时写 `dataTransfer.text/plain` 作为回退），鱼缸 `dragover` 高亮、`drop` 时根据 `getBoundingClientRect()` 计算落点百分比 `(x, y)`，调用对应的 `place* / install*` action。
- 移动端 / 键盘：点击卡片走「点击快速放入」等价路径（默认 x = 50）；放入后可在背包抽屉的「已安装 / 已摆放」里收回 / 卸下重放。
- 拖拽状态放 `uiStore`（不持久化）；拖拽过程中不做高频 React 重渲染；放下后统一 `renderAll()`。
- 鱼缸尺寸变化（小 / 中 / 大）只影响百分比坐标的渲染尺寸，不需要迁移已保存的 `x` / `y`。

---

## 8. 配置与数值

- `game/balance.ts`：全局常量（时长、倍率、阈值、初始值、速率）。
- `data/*.ts`：内容配置（鱼种、设备、绿植造景、耗材、商店分类、任务、成就、事件），强类型 + `as const`。
- 商店卡片展示的文案与效果从配置生成，避免 UI 与数值不一致。
- 调参只改 `balance.ts` / `data/*`，不改 `rules/` 公式；改公式必须同步 GDD 与测试。

---

## 9. 音频

- `lib/audio.ts`：惰性创建 `AudioContext`（首次用户手势后）；合成短音（sine/triangle + 包络）：collect、combo、feed、water、buy、warn、offline。
- 静音开关写入 `player.settings.sound`。
- 页面隐藏时自动 suspend。

---

## 10. 测试策略

| 层级 | 工具 | 范围 |
|---|---|---|
| 引擎单测 | Vitest | 每个 rate、clamp、离线 8h、回拨、确定性、商店 `canBuy/buy`、道具、迁移、经济 sanity |
| 组件测试（可选） | Vitest + Testing Library | 水质看板文案、商店标签、报告渲染 |
| E2E | Playwright | 主流程与二次确认；用 `page.clock` 控制时间快进 |
| 性能 | 手动 / Lighthouse | 首屏、rAF 帧率 |

- 引擎测试先行：先写 `calcRates` / `advance` 用例，再接 UI。
- 固定 fixture：`tests/fixtures/save_v1.json`、`tests/fixtures/save_v2.json` 用于迁移测试。
- 覆盖率目标：`src/game/` ≥ 90%。

---

## 11. 部署与 CI

- 静态站点部署 Vercel / Netlify；`npm run build` 输出 `dist/`。
- 环境变量仅 P2 需要（`VITE_SUPABASE_URL`、`VITE_SUPABASE_ANON_KEY`）。
- CI 建议：install → typecheck → lint → vitest → build → playwright（可选）。

---

## 12. 云存档演进（P2 预留）

- `SaveData` 是纯 JSON，可直接作为 cloud save 负载。
- 客户端登录 Supabase Auth（匿名 / 邮箱）；`saves` 表按 `user_id` 唯一。
- 同步策略：`savedAt` 后写胜出；离线结算在 Edge Function 用同一份 `advance` 引擎复算，防止改本地时间。
- 详细 API 契约见 [`data-interface.md`](./data-interface.md) 第 8 节。
