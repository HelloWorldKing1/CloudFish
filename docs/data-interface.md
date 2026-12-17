# 云养鱼 · 数据接口设计

| 项 | 内容 |
|---|---|
| 文档版本 | v1.1 |
| 对应设计 | [`design.md`](./design.md) v3.1 · [`architecture.md`](./architecture.md) v1.1 |
| 适用范围 | 引擎纯函数接口、Zustand actions、配置数据、存档格式、P2 云存档 API |

---

## 1. 通用约定

- 所有时间戳为毫秒 Unix epoch（`number`，`Date.now()`）。
- 所有 0~100 的进度值（clarity、oxygen、satiety、mood、health、growth、cycle）为 `number`，写入时 `clamp(0, 100)`。
- 所有速率在代码中按「每小时」定义，计算时乘 `dtMs / 3_600_000`。
- 货币 `coins` 为整数；产币金额计算后 `Math.round`。
- ID：运行时实体（鱼、装饰实例）用 `nanoid(8)` 或 `crypto.randomUUID()`；配置 ID 为字符串字面量联合类型。
- 存档必须可 JSON 序列化；不允许 `Map` / `Set` / 函数 / `undefined` 语义（可选字段用 `null` 或省略）。
- `satiety` 表示**饱食度**（越高越饱），不是饥饿值。
- 布尔开关命名：`lightOn`、`airPump` 等；装备安装字段可为 `null`。

---

## 2. 领域模型（`src/game/types.ts`）

```ts
export interface SaveData {
  version: 2
  savedAt: number                 // 最后一次结算 / 存档时间
  seed: number                    // 确定性随机种子
  player: Player
  tank: Tank                      // 单缸，鱼在 tank.fish
  inventory: Inventory
  tasks: DailyTaskState
  stats: Stats
  achievements: Record<AchievementId, { unlockedAt: number }>
  codex: Partial<Record<FishTypeId, CodexEntry>>
  memorial: MemorialEntry[]
  log: LogEntry[]                 // 最近 100 条，新的在前
  event: DailyEventState | null   // P1
  rating: DailyRating | null      // P1
}

export interface Player {
  coins: number
  mode: 'casual' | 'hardcore'
  createdAt: number
  settings: { sound: boolean }
}

export type TankSize = 'small' | 'medium' | 'large'

export interface Tank {
  size: TankSize
  capacity: number                // 鱼数量上限
  equipmentSlots: number          // 设备槽总数（过滤器占 1）
  decorSlots: number              // 造景槽总数
  temperature: number             // ℃，保留 1 位小数
  roomTemperature: number         // ℃，由室温曲线 + 事件决定
  clarity: number                 // 0..100
  oxygen: number                  // 0..100
  lightOn: boolean
  cycle: number                   // 硝化成熟度 0..100
  filter: { defId: FilterId; mediaEfficiency: number }  // 0..1
  heater: { defId: 'heater'; targetTemp: number } | null
  airPump: { defId: 'airPump' } | null
  autoFeeder: { defId: 'autoFeeder'; nextFeedAt: number } | null
  fertilizerUntil: number | null  // 水草液肥到期时间（P1）
  equipPos: Partial<Record<'filter' | 'heater' | 'airPump' | 'autoFeeder', number>>  // 设备摆放位置 x（0..100，相对缸宽）
  decorations: DecorationPlacement[]
  fish: Fish[]
}

export interface DecorationPlacement {
  uid: string                     // 实例 ID
  defId: DecorId
  slot: number
  x: number                       // 自由摆放位置 0..100（相对缸宽，底边对齐）
}

/** 新买小鱼所在的充水充氧打氧袋（背包中的鱼） */
export interface FishBag {
  id: string
  typeId: FishTypeId
  name: string
  boughtAt: number
  temp: number                    // 袋内水温（℃），初始 = 室温 − 2
  inTank: boolean                 // 是否已拖入鱼缸过温
  x: number                       // 缸内漂浮位置 0..100（inTank 时有效）
  y: number                       // 缸内漂浮位置 0..100（inTank 时有效）
  temp0: number                   // 刚放入时的袋内温度
  floatSince: number              // 放入鱼缸的时间戳；0 = 未放入
  mix: number                     // 过水次数 0..3
  lastMixAt: number               // 上一次过水时间戳；0 = 从未过水（用于 2 分钟间隔校验）
}

export interface Fish {
  id: string
  typeId: FishTypeId
  name: string
  growth: number                  // 0..100；>= 100 视为成熟（不存 mature）
  satiety: number                 // 0..100
  mood: number                    // 0..100
  health: number                  // 0..100
  sick: { since: number } | null  // 白点病
  nextProduceAt: number
  pendingCoins: number            // 已产未收
  pendingBatches: number          // 0..6
  totalCoins: number
  bornAt: number
  sizeCm: number                  // 展示用
}

export interface Inventory {
  food: { basic: number; premium: number }
  meds: {
    ich: number                   // 白点净
    bacteria: number              // 硝化菌液
    clarifier: number             // 净水剂
    stressRelief: number          // 应激灵
    oxygenTank: number            // 应急氧气瓶
    plantFertilizer: number       // 水草液肥（P1）
  }
  filterMedia: number             // 硝化滤材包
  fishBags: FishBag[]             // 待入缸小鱼（打氧袋：背包中或缸内过温中）
  ownedDecorations: Partial<Record<DecorId, number>>   // 未摆放库存
  ownedEquipment: Partial<Record<EquipmentId, number>> // 未安装库存（含过滤器三档）
}

export interface Stats {
  totalCoinsEarned: number
  totalFeeds: number
  totalWaterChanges: number
  totalCleans: number
  totalPurchases: number
  deaths: number
  daysActive: number
  bestNoDeathStreakDays: number
  lastActiveDate: string          // YYYY-MM-DD（本地）
}

export interface CodexEntry {
  firstObtainedAt: number
  firstMatureAt: number | null
  maxSizeCm: number
  totalCoins: number
}

export interface MemorialEntry {
  name: string
  typeId: FishTypeId
  bornAt: number
  diedAt: number
  cause: DeathCause
}

export type DeathCause = 'hypoxia' | 'chill' | 'heat' | 'starve' | 'sick' | 'cycle' | 'unknown'

export interface LogEntry {
  at: number
  kind: LogKind
  text: string
  data?: Record<string, number | string>
}

export type LogKind =
  | 'system' | 'feed' | 'water' | 'clean' | 'light' | 'collect'
  | 'mature' | 'sick' | 'cured' | 'death' | 'offline' | 'purchase' | 'task'
  | 'bag' | 'place'          // 鱼袋（放入 / 过水 / 入缸）与造景设备摆放

export interface DailyTaskState {
  date: string                    // YYYY-MM-DD（本地日界）
  items: DailyTaskProgress[]
  loginClaimed: boolean
  allClaimed: boolean
}

export interface DailyTaskProgress {
  id: TaskId
  progress: number
  goal: number
  claimed: boolean
}

export interface DailyRating {
  date: string
  score: number
  grade: 'S' | 'A' | 'B' | 'C'
  reward: number
  claimed: boolean
}

export interface DailyEventState {
  date: string
  eventId: EventId
  resolved: boolean
  choice?: 'a' | 'b'
  modifiers?: { roomTempDelta?: number; shopDiscount?: { itemId: string; rate: number; remaining: number } }
}
```

### 2.1 领域 ID 联合类型

```ts
export type FishTypeId = 'goldfish' | 'zebrafish' | 'betta'
export type FilterId = 'internal' | 'hangOn' | 'canister'
export type EquipmentId = FilterId | 'heater' | 'airPump' | 'autoFeeder'
export type DecorId = 'elodea' | 'moss' | 'anubias' | 'sand' | 'stone' | 'driftwood'
export type ConsumableId =
  | 'basicFood' | 'premiumFood'
  | 'ich' | 'bacteria' | 'clarifier' | 'stressRelief' | 'oxygenTank'
  | 'filterMedia' | 'plantFertilizer'
export type TaskId = 'feed4' | 'water2' | 'collect8' | 'lightOff6h' | 'oxygen4h' | 'login'
export type AchievementId =
  | 'firstMature' | 'nitrified' | 'firstCollect' | 'coins1000'
  | 'firstCure' | 'decorator3' | 'hardcore30' | 'codex3'
export type EventId = 'coldSnap' | 'gift' | 'shopSale' | 'photoContest'
```

---

## 3. 配置数据接口（`src/data/*`、`src/game/balance.ts`）

```ts
export interface TankDef {
  id: TankSize
  name: string
  dim: string                     // 尺寸标签：'30cm' | '45cm' | '60cm'
  dims: string                    // 完整规格：'30 × 20 × 24cm'
  price: number
  capacity: number
  equipmentSlots: number
  decorSlots: number
}

export interface FishTypeDef {
  id: FishTypeId
  name: string
  price: number
  produce: number                 // 每 2h 基础产币
  comfort: [number, number]       // 舒适温度区间
  safe: [number, number]          // 安全温度区间
  social: 'neutral' | 'school' | 'solitary'
  unlock: { cycleAtLeast?: number }
  colors: { body: string; fin: string }
  speed: number                   // 渲染游速倍率
  names: string[]                 // 随机命名池
  desc: string
}

export interface FilterDef {
  id: FilterId
  name: string
  price: number
  clarityRate: number             // +X × eff /h
  oxygenRate: number              // +X × eff /h
  cycleRate: number               // +X × eff /h
  decayPerHour: number            // 0.004 / 0.003 / 0.0025
  desc: string
}

export interface EquipmentDef {
  id: EquipmentId
  name: string
  price: number
  desc: string
  phase: 'P0' | 'P1'
}

export interface DecorDef {
  id: DecorId
  name: string
  price: number
  kind: 'plant' | 'decor'
  mood: number
  oxygenDay?: number              // 开灯 +O2/h（plant）
  oxygenNight?: number            // 关灯 -O2/h（plant，正数表示消耗）
  phase: 'P0' | 'P1'
}

export interface ConsumableDef {
  id: ConsumableId
  name: string
  price: number
  unit: '粒' | '瓶' | '包' | '个'
  desc: string
  phase: 'P0' | 'P1'
}

export interface ShopItemDef {
  id: string                      // 商品 ID（= 对应实体 ID 或 tank id）
  tab: 'tanks' | 'fish' | 'food' | 'equipment' | 'decor' | 'meds'
  order: number
}

export interface TaskDef {
  id: TaskId
  title: string
  goal: number
  rewardCoins: number
  rewardItem?: { id: ConsumableId; count: number }
}

export interface AchievementDef {
  id: AchievementId
  title: string
  desc: string
  phase: 'P0' | 'P1'
}

export interface EventDef {
  id: EventId
  title: string
  desc: string
  options: [{ id: 'a'; label: string }, { id: 'b'; label: string }]
  phase: 'P1'
}
```

### 3.1 `balance.ts` 关键常量（应与 GDD 第 4 节一致）

```ts
export const BALANCE = {
  OFFLINE_CAP_MS: 8 * 3_600_000,
  OFFLINE_THRESHOLD_MS: 5 * 60_000,
  STEP_MS: 60_000,

  ROOM_TEMP: { base: 22, amplitude: 4, peakHour: 14 },
  TEMP: { drift: 0.6, heaterRate: 2, heaterHysteresis: 0.5, heaterTargetMin: 22, heaterTargetMax: 28, heaterDefault: 25 },
  WATER_CHANGE: { clarity: 40, oxygen: 5, tempMove: 2, tempMoveWithHeater: 1, newWaterOffset: -2 },
  O2_CAP: { tempKnee: 26, dropPerDegree: 4 },
  FILTER: { efficiencyFloor: 0.1 },        // 滤材效率下限 10%

  CLARITY: { natural: -6, bioMax: -4, clarityMinForHealth: 15, healthPenalty: -1.5 },
  CYCLE: { start: 40, bacteriaItem: 30, lowThreshold: 50, healthPenalty: -1.5 },
  FILTER_CLEAN: { cycleCost: 10, warnBelow: 60 },
  OXYGEN: { pump: 10, fishOn: 3, fishSleep: 2.2, heatExtraPerFish: 1.5, gaspBelow: 30, chokeBelow: 15, chokePenalty: -8, lowPenalty: -4 },

  FISH: {
    satietyDecay: 10, satietyDecaySleep: 7, refuseFeedAt: 85, starveBelow: 10, starvePenalty: -2,
    growthFeedBasic: 5, growthFeedPremium: 9, growthComfortPerHour: 0.5, matureAt: 100,
    moodMaxChangePerHour: 30, comfortGrowthMood: 70, comfortGrowthOxygen: 60, comfortGrowthClarity: 50,
    produceIntervalMs: 2 * 3_600_000, produceGateSatiety: 20, produceGateMood: 20, pendingMaxBatches: 6,
    moodMultiplierBase: 0.6, moodMultiplierRange: 0.6,
    healthRecoverPerHour: 2, healthRecoverOxygen: 50, healthRecoverClarity: 40, healthRecoverSatiety: 20,
    sickBelowHealth: 35, sickChancePerHour: 0.08, sickHealthPenalty: -3, cureHealthFloor: 50,
    tempOutSafePenalty: -3, solitaryHealthPenalty: -1,
  },

  FEED: {
    basic: { satiety: 30, growth: 5, mood: 0, clarity: -2, oxygen: -2 },
    premium: { satiety: 40, growth: 9, mood: 8, clarity: -1, oxygen: -1 },
  },

  DECOR_MOOD_CAP: 15,

  ITEMS: {
    ich: 30, bacteria: 40, clarifier: 25, stressRelief: 20, oxygenTank: 18, filterMedia: 25, plantFertilizer: 15,
    clarifierClarity: 25, stressReliefMood: 15, oxygenTankOxygen: 40, fertilizerBonus: 1.5, fertilizerHours: 24,
  },

  GO_READY: { satiety: 70, clarity: 60, oxygen: 60, efficiency: 0.6, buffMultiplier: 0.6 },
  CASUAL: { healthFloor: 1, offlineHealthFloor: 10 },

  // 打氧袋过温过水（正式版；原型为演示加速：过温 8s，过水点击即完成）
  FISH_BAG: {
    thermoMinutes: 10,            // 过温时长（袋内水温向缸温靠拢；可离线计时）
    mixSteps: 3,                  // 过水次数（每次兑入约 1/4 缸水）
    mixIntervalMinutes: 2,        // 正式版过水间隔
    readyMoodBonus: 5,            // 完整过温过水入缸 mood +5
    noThermo: { health: -20, mood: -15, sickChance: 0.25 },
    noMix: { health: -10, mood: -10 },
    initial: { satiety: 70, mood: 60, health: 100 },
  },
} as const
```

---

## 4. 引擎接口（`src/game/`）

### 4.1 时间推进

```ts
export interface AdvanceOptions {
  stepMs?: number                 // 默认 60_000（在线调用可传 1_000）
  now?: number                    // 便于测试；默认由调用方传入 advance 的 now
}

export interface AdvanceResult {
  save: SaveData
  report: AdvanceReport
}

export interface AdvanceReport {
  elapsedMs: number               // 原始间隔
  simulatedMs: number             // 实际模拟（≤ 8h）
  truncated: boolean
  offline: boolean
  rollback: boolean               // 时间回拨
  goReady: boolean                // 是否触发安心出门
  before: OfflineSnapshot
  after: OfflineSnapshot
  coinsProduced: number           // 离线 / 本次新产出的待收金币
  maturedFish: string[]           // 本次成熟的鱼名
  starvedFish: string[]           // 有停产周期的鱼名
  fullFish: string[]              // 待收满 6 期的鱼名
  sickFish: string[]              // 本次新患病的鱼名
  deaths: { name: string; cause: DeathCause }[]
  bagsThermoReady: string[]       // 离线期间完成过温的鱼袋（名字），等待玩家过水 / 入缸
  events: string[]                // 其他摘要（自动喂食等）
}

export interface OfflineSnapshot {
  temperature: number
  clarity: number
  oxygen: number
  cycle: number
  mediaEfficiency: number
  fish: { id: string; name: string; satiety: number; health: number; pendingCoins: number; growth: number }[]
}

export function advance(save: SaveData, now: number, opts?: AdvanceOptions): AdvanceResult
```

**契约**

- 纯函数：不修改入参；不访问 `Date.now()` / `Math.random()` / `localStorage`。
- `now < save.savedAt` → `rollback = true`，`simulatedMs = 0`，返回的 save 中 `savedAt = now`。
- 步长整除处理：`simulatedMs` 不能被 `stepMs` 整除时，最后一步用余数。
- `offline = elapsedMs > OFFLINE_THRESHOLD_MS`。
- 超过 8h 的部分不模拟（不产币也不衰减）：模拟开始前，将 `growth >= 100` 的鱼 `nextProduceAt <= now - simulatedMs` 的旧周期直接向后对齐（不补发）；已累积的 pendingCoins 不受影响。
- 鱼袋：`floatSince` 为绝对时间，不参与 tick；`advance` 仅将离线期间完成过温（`now - floatSince >= thermoMinutes` 且尚未过温完成）的鱼袋名记入 `report.bagsThermoReady`。
- 安心出门判定取开始结算前的快照（鱼袋不计入）；返回的是新 `SaveData`（不可变更新或通过 working copy 后替换）。
- 休闲模式：`health ≥ 1`；离线期间 `health ≥ 10`。硬核模式：`health ≤ 0` → 死亡并移除鱼、写入 memorial。
- `goReady` 依据**开始结算时**的状态判断（`checkGoReady`），并在整个模拟期间生效。

### 4.2 选择器与速率

```ts
export function isMature(fish: Fish): boolean                       // growth >= 100
export function o2Cap(temperature: number): number
export function moodTarget(save: SaveData, fish: Fish): number
export function moodMultiplier(mood: number): number                // 0.6 + mood/100 * 0.6
export function produceAmount(fish: Fish): number                   // round(produce * moodMultiplier(fish.mood))
export function comfortTemp(type: FishTypeDef, temperature: number): boolean
export function inSafeTemp(type: FishTypeDef, temperature: number): boolean
export function checkGoReady(save: SaveData): boolean
export function usedEquipmentSlots(tank: Tank): number
export function filterDef(tank: Tank): FilterDef

export interface WaterRates {
  // 清澈度（/h）
  clarity: { natural: number; bio: number; filter: number; total: number }
  // 溶氧（/h，plants 已带正负号）
  oxygen: { cap: number; pump: number; filter: number; plants: number; fish: number; total: number }
  // 硝化（/h）
  cycleRate: number
  // 温度参考（℃/h，不含加热棒）
  tempDrift: number
}

export function calcRates(save: SaveData, now: number): WaterRates
```

### 4.3 操作规则（`game/rules/economy.ts`）

```ts
export type ActionResult =
  | { ok: true; save: SaveData; message?: string; meta?: Record<string, number | string> }
  | { ok: false; code: ErrorCode; message: string }

export function canFeed(save: SaveData, quality: 'basic' | 'premium'): ActionResult
export function feed(save: SaveData, quality: 'basic' | 'premium', now: number): ActionResult
// 规则：每鱼 1 粒；satiety ≥ 85 的鱼跳过且不消耗；数量不足 → insufficient_food；
// 每粒：satiety/growth/(mood)/clarity/oxygen 按 FEED 表；stats.totalFeeds++；触发任务进度

export function canWaterChange(save: SaveData): ActionResult       // clarity >= 95 → clarity_full
export function waterChange(save: SaveData, now: number): ActionResult

export function cleanFilter(save: SaveData): ActionResult           // mediaEfficiency = 1; cycle -= 10 (clamp)

export function toggleLight(save: SaveData): ActionResult

export function collectCoins(save: SaveData, fishId?: string): ActionResult
// fishId 省略 = 一键收取全部；返回 meta.collected 金额与 meta.count 期数

export function useItem(save: SaveData, item: ConsumableId, now: number): ActionResult
// 见第 5 节道具表；不满足条件返回对应 ErrorCode

export function setHeaterTarget(save: SaveData, targetTemp: number): ActionResult
// 需已安装加热棒；targetTemp clamp 到 22~28（步进 1℃，非整数取整）；未安装返回 'no_target'
```

### 4.4 商店、背包与放入规则（`game/rules/shop.ts` / `game/rules/bag.ts`）

> 购买行为：**鱼苗 → 打氧袋进背包；设备 / 过滤器 / 绿植造景 → 进背包；消耗品 → 加库存；鱼缸 → 按所选尺寸直接换缸**。
> 安装 / 摆放 / 放鱼不在购买时发生，而是在背包中拖入鱼缸（或点击快速放入）时调用下列接口。

```ts
export interface BuyCheck {
  ok: boolean
  code?: ErrorCode
  message?: string
  /** 商品卡片展示的状态标签 */
  tag?: 'owned' | 'locked' | 'tank_full' | 'slots_full' | 'insufficient_coins' | 'ok'
  /** 鱼缸需要二次确认 */
  confirm?: 'replace_tank'
}

export function canBuy(save: SaveData, itemId: string): BuyCheck
// 校验规则：
// - 鱼缸：只能向上换（目标等级 > 当前等级），二次确认 replace_tank
// - 鱼苗：cycle >= unlock.cycleAtLeast；plannedFishCount = fish.length + fishBags.length < capacity
// - 过滤器：不可买 internal；不可与已安装重复；背包中不可已有同款
// - 设备：已安装或背包中已有则 owned
// - 绿植 / 造景 / 消耗品：只看余额

export interface BuyOptions { confirmed?: boolean }
export function buy(save: SaveData, itemId: string, opts?: BuyOptions, now?: number): ActionResult
export function plannedFishCount(save: SaveData): number   // fish.length + fishBags.length

// ---- 从背包放入鱼缸（拖拽 / 点击）----
export function placeFishBag(save: SaveData, bagId: string, x: number, y: number, now: number): ActionResult
// 鱼袋进入缸内漂浮：inTank = true, x/y = 落点（y 限制在顶部区域），floatSince = now, mix = 0, temp0 = temp

export function mixBagWater(save: SaveData, bagId: string, now: number): ActionResult
// 校验：bag.inTank（否则 not_in_tank）→ 过温完成 now - floatSince >= thermoMinutes（否则 thermo_pending）
//      → mix < 3（否则 mix_full）→ lastMixAt === 0 || now - lastMixAt >= mixIntervalMinutes（否则 mix_cooldown）
// 成功：mix++、lastMixAt = now

export interface FishReleasePlan {
  thermo: boolean
  water: boolean
  ready: boolean                  // thermo && water
  healthPenalty: number           // 0 / -10 / -20 / -30
  moodPenalty: number             // 0 / -10 / -15 / -25
  sickChance: number              // 0 / 0.25
}
export function bagReleasePlan(bag: FishBag, now: number, balance: Balance): FishReleasePlan

export function releaseBag(save: SaveData, bagId: string, opts: { confirmed?: boolean }, now: number): ActionResult
// 需 inTank；鱼缸未满（fish.length < capacity）；
// 未 confirmed 且（未完成过温过水 或 斗鱼混养风险）→ { ok: false, code: 'needs_confirm', needConfirm }
// 鱼入缸：growth 0, satiety 70, mood 60 - moodPenalty (+5 if ready), health 100 - healthPenalty,
// 按 sickChance 判定白点病，nextProduceAt = now + 2h；位置 = 袋子的 x/y；
// 更新 codex（首次获得时间以入缸时间为准）与日志

export function takeBagBack(save: SaveData, bagId: string, now: number): ActionResult
// 浮袋取回背包：inTank = false, mix = 0, floatSince = 0, temp = temp0 = 室温 − 2

// ---- 造景 / 设备放入鱼缸 ----
export function placeDecorFromBag(save: SaveData, defId: DecorId, x: number): ActionResult
// 需背包库存 > 0；decorations.length < decorSlots（槽满 → slots_full）；扣库存；填写 x（clamp 5..95）
export function removeDecoration(save: SaveData, uid: string): ActionResult   // 收回背包

export function installEquipmentFromBag(save: SaveData, id: EquipmentId, x: number, now: number): ActionResult
// - heater / airPump / autoFeeder：槽位 = 1 + heater + airPump + autoFeeder，满 → slots_full；已安装 → 拒绝
// - 过滤器（hangOn / canister）：替换当前过滤器，mediaEfficiency = 1，cycle 不变；旧过滤器（非 internal）回背包
// - 落点 x 写入 tank.equipPos[id]，clamp 6..94
export function uninstallEquipment(save: SaveData, id: EquipmentId): ActionResult // 放回背包
```

**`buy` 行为矩阵**

| 商品类型 | 扣币 | 行为 |
|---|---|---|
| 鱼缸（small 不可买 / medium / large） | ✓ | 校验目标等级 > 当前；替换 `size/capacity/equipmentSlots/decorSlots`；其余全部保留；未确认 → `confirm: 'replace_tank'` |
| 鱼苗 | ✓ | 校验 `plannedFishCount < capacity` 与 `cycle >= unlockCycle`；创建 `FishBag`（打氧袋：initial temp = 室温 − 2，inTank = false，mix = 0）入 `inventory.fishBags` |
| 过滤器 / 设备 | ✓ | `inventory.ownedEquipment[id]++`（不安装） |
| 绿植 / 造景 | ✓ | `inventory.ownedDecorations[id]++`（不摆放） |
| 鱼食 / 药品 / 耗材 | ✓ | 对应库存 +1 |

槽位限制在 `installEquipmentFromBag` / `placeDecorFromBag` 时校验；已安装 / 已摆放列表可唸 `uninstallEquipment` / `removeDecoration` 回收。

### 4.5 时间与工具函数

```ts
// lib/date.ts
export function localDateStr(now: number): string                  // YYYY-MM-DD（本地）
export function msUntilNextLocalMidnight(now: number): number
export function rollDailyIfNeeded(save: SaveData, now: number): SaveData  // 任务重置、评分结算

// game/rng.ts
export function hashString(s: string): number
export function mulberry32(seed: number): () => number
export function rng(seed: number, key: number): number             // 0..1
```

---

## 5. 道具效果表（`useItem` 契约）

| itemId | 条件（否则错误码） | 效果 |
|---|---|---|
| `basicFood` / `premiumFood` | 同 `feed` 规则 | 调用 `feed(save, 'basic' \| 'premium')` |
| `ich` | 至少一条鱼 `sick != null`，否则 `no_target` | 清除所有 `sick`，`health = max(health, 50)` |
| `bacteria` | `cycle < 100`，否则 `no_effect` | `cycle = clamp(cycle + 30, 0, 100)` |
| `clarifier` | 库存 > 0；`clarity < 100`，否则 `no_effect` | `clarity = clamp(clarity + 25, 0, 100)`，温度不变 |
| `stressRelief` | 库存 > 0；至少一条鱼 | 所有鱼 `mood = clamp(mood + 15, 0, 100)` |
| `oxygenTank` | `oxygen < o2Cap(temp) - 1`，否则 `no_effect` | `oxygen = min(o2Cap, oxygen + 40)` |
| `filterMedia` | `mediaEfficiency < 1`，否则 `no_effect` | `mediaEfficiency = 1`，cycle 不变 |
| `plantFertilizer`（P1） | 库存 > 0 | `fertilizerUntil = now + 24h` |

成功统一：库存 −1，写入日志，`stats` 更新，返回 `{ ok: true, save }`。

---

## 6. 存档格式

### 6.1 localStorage

| key | 值 |
|---|---|
| `cloud-fish:save` | `SaveData` JSON |
| `cloud-fish:backup` | 上一份有效存档 |
| `cloud-fish:save-corrupt` | 解析失败时的损坏副本（供排查） |

### 6.2 加载流程

```ts
function loadSave(): { save: SaveData; source: 'save' | 'backup' | 'new'; migrated?: boolean } {
  // 1. 读 cloud-fish:save → JSON.parse → validate（轻量结构校验）
  // 2. 失败 → 读 cloud-fish:backup → 重复校验
  // 3. 仍失败 → 把损坏内容写入 save-corrupt → createNewSave(Date.now())
  // 4. migrate(save)：version 2 直接通过；version < 2 走迁移链
  // 5. 成功后把上一份 save 写入 backup（可选策略）
}
```

### 6.3 迁移契约

```ts
export function migrate(raw: unknown): SaveData
```

- 每个版本迁移函数必须幂等、可单测，fixture 放 `tests/fixtures/save_v1.json`。
- 结构变更必须 `version + 1`；只加可选字段不强制升版本，但推荐升。

### 6.5 存档校验规则（加载时）

轻量结构校验（不引入重依赖；P2 可用 zod）。校验失败视为损坏，走 backup 回退；单项越界能 clamp 的优先 clamp：

| 字段 | 规则 |
|---|---|
| `version` | 必须为已支持版本（当前 2） |
| `seed` / `savedAt` | 有限数字；`savedAt > 0` |
| `player.coins` | 非负整数（异常时 clamp 到 0） |
| `tank.size` | `'small' \| 'medium' \| 'large'` 之一；容量 / 槽位从 TANKS 配置重算，不信任存档值 |
| `tank.temperature` | 4..40（越界 clamp）；`clarity / oxygen / cycle` 0..100；`oxygen ≤ o2Cap(temperature)`（超出 clamp） |
| `tank.filter` | `defId` 合法且 `mediaEfficiency` 0.1..1 |
| `tank.equipPos` | 各项 0..100，缺省用默认值（filter 90 / heater 84 / airPump 8 / autoFeeder 50） |
| `tank.decorations[].x` | 0..100（缺省 50）；数量 ≤ `decorSlots`（超出部分退回 `ownedDecorations`） |
| `fish[]` | `typeId` 合法；growth / satiety / mood / health 0..100；`pendingBatches` 0..6；`nextProduceAt` 为有限数字 |
| `inventory.fishBags[]` | `typeId` 合法；`mix` 0..3；`temp` / `temp0` / `lastMixAt` 为有限数字；`inTank` 为布尔；缺省 `lastMixAt = 0` |
| 其它集合 | 缺省补空对象 / 数组（向后兼容），保证老存档可加载 |

### 6.4 存档示例（节选）

```json
{
  "version": 2,
  "savedAt": 1767000000000,
  "seed": 123456789,
  "player": { "coins": 150, "mode": "casual", "createdAt": 1767000000000, "settings": { "sound": true } },
  "tank": {
    "size": "small", "capacity": 3, "equipmentSlots": 3, "decorSlots": 2,
    "temperature": 24, "roomTemperature": 22.4, "clarity": 90, "oxygen": 95,
    "lightOn": false, "cycle": 40,
    "filter": { "defId": "internal", "mediaEfficiency": 1 },
    "heater": null, "airPump": null, "autoFeeder": null, "fertilizerUntil": null,
    "equipPos": { "filter": 90, "heater": 84, "airPump": 8, "autoFeeder": 50 },
    "decorations": [],
    "fish": [{
      "id": "f_8x2k1a", "typeId": "goldfish", "name": "阿金",
      "growth": 100, "satiety": 80, "mood": 70, "health": 100,
      "sick": null, "nextProduceAt": 1767007200000,
      "pendingCoins": 10, "pendingBatches": 1, "totalCoins": 0,
      "bornAt": 1767000000000, "sizeCm": 9.5
    }]
  },
  "inventory": {
    "food": { "basic": 10, "premium": 0 },
    "meds": { "ich": 0, "bacteria": 1, "clarifier": 0, "stressRelief": 0, "oxygenTank": 0, "plantFertilizer": 0 },
    "filterMedia": 0,
    "fishBags": [],
    "ownedDecorations": {},
    "ownedEquipment": {}
  },
  "tasks": { "date": "2025-01-01", "items": [], "loginClaimed": false, "allClaimed": false },
  "stats": {
    "totalCoinsEarned": 0, "totalFeeds": 0, "totalWaterChanges": 0, "totalCleans": 0,
    "totalPurchases": 0, "deaths": 0, "daysActive": 1, "bestNoDeathStreakDays": 0, "lastActiveDate": "2025-01-01"
  },
  "achievements": {},
  "codex": { "goldfish": { "firstObtainedAt": 1767000000000, "firstMatureAt": 1767000000000, "maxSizeCm": 9.5, "totalCoins": 0 } },
  "memorial": [],
  "log": [],
  "event": null,
  "rating": null
}
```

---

## 7. 错误码

```ts
export type ErrorCode =
  | 'insufficient_coins'       // 余额不足
  | 'insufficient_food'        // 鱼食不足（按需要喂食的鱼数）
  | 'locked'                   // 未解锁（如 cycle 不足）
  | 'tank_full'                // 鱼缸已满
  | 'slots_full'               // 设备槽 / 造景槽已满
  | 'invalid_tank_upgrade'     // 不能买同级或更低级的缸
  | 'clarity_full'             // 清澈度 ≥ 95，无需换水
  | 'no_target'                // 道具没有可使用对象（如白点净对无病鱼）
  | 'no_effect'                // 道具已无效果（如氧气瓶满氧、菌液 cycle 满）
  | 'needs_confirm'            // 需要用户二次确认
  | 'not_in_tank'              // 鱼袋不在鱼缸里
  | 'thermo_pending'           // 过温未完成，不能过水 / 入缸
  | 'mix_full'                 // 已经过水 3 次
  | 'mix_cooldown'             // 两次过水间隔不足（2 分钟）
  | 'out_of_stock'             // 库存为 0
  | 'unknown_item'             // 未知商品 ID
  | 'save_corrupt'             // 存档损坏（加载时）
  | 'time_rollback'            // 时间回拨（非致命警告）
```

UI 按 `code` 映射文案：

| code | 文案 |
|---|---|
| insufficient_coins | 还差 {n} 币 |
| insufficient_food | 鱼食不够，需要 {n} 粒 |
| locked | 硝化成熟度不足（需要 {n}） |
| tank_full | 鱼缸已满（{a}/{b}） |
| slots_full | {设备/造景}槽已满，先选择替换 |
| clarity_full | 水已经很清了，不用换 |
| no_target | 没有需要使用的对象 |
| no_effect | 现在用不上 |

---

## 8. 云存档 API（P2，Supabase 预留契约）

### 8.1 数据表

```sql
-- 用户存档（1 用户 1 行）
create table saves (
  user_id uuid primary key references auth.users(id) on delete cascade,
  payload jsonb not null,             -- SaveData
  saved_at timestamptz not null,      -- 服务端时间
  client_saved_at bigint not null,    -- 客户端 savedAt（ms）
  updated_at timestamptz not null default now()
);

-- 排行榜（按周期快照）
create table leaderboard (
  id bigserial primary key,
  user_id uuid references auth.users(id) on delete cascade,
  period text not null,               -- 'daily' | 'weekly' | 'all'
  score bigint not null,              -- 如累计产币 / 图鉴分
  snapshot jsonb,
  created_at timestamptz not null default now()
);

-- 每日事件 / 任务进度（可选，服务端权威）
create table daily_state (
  user_id uuid not null references auth.users(id) on delete cascade,
  date date not null,
  tasks jsonb not null,
  event jsonb,
  rating jsonb,
  primary key (user_id, date)
);
```

RLS：所有表 `user_id = auth.uid()` 可读写（leaderboard 只读全局、仅本人写入）。

### 8.2 接口（Supabase PostgREST / RPC）

| 方法 | 路径 | 说明 |
|---|---|---|
| `GET` | `/rest/v1/saves?user_id=eq.{uid}` | 拉取云存档 |
| `POST` | `/rest/v1/rpc/sync_save` | 上传本地存档并合并 |
| `POST` | `/rest/v1/rpc/settle_offline` | 服务端复算离线（防改本地时间） |
| `GET` | `/rest/v1/leaderboard?period=eq.weekly&order=score.desc&limit=50` | 排行榜 |
| `POST` | `/rest/v1/rpc/claim_daily` | 领取每日任务 / 评分（服务端校验） |

#### `POST /rest/v1/rpc/sync_save`

```ts
// Request
interface SyncSaveRequest {
  payload: SaveData
  clientSavedAt: number
  deviceId: string
}
// Response 200
interface SyncSaveResponse {
  merged: SaveData
  serverSavedAt: number
  conflict: boolean          // 服务端时间更新，已按规则合并
  rollbackDetected: boolean
}
```

合并规则：比较 `clientSavedAt` 与云存档 `client_saved_at`，后写胜出；`savedAt` 以服务端时间校准；每次同步保留一份历史快照（可选）。

#### `POST /rest/v1/rpc/settle_offline`

```ts
interface SettleOfflineRequest {
  payload: SaveData
  clientNow: number
}
interface SettleOfflineResponse {
  payload: SaveData
  report: AdvanceReport
  coinsProduced: number
  allowedMs: number           // 服务端裁定的可结算时长（≤ 8h）
  clockSkewMs: number
}
```

服务端规则：`allowedMs = clamp(serverNow - payload.savedAt - clockSkewTolerance, 0, 8h)`；使用与前端同一份 `advance` 引擎（共享 npm workspace 或 Edge Function 内置构建产物）。

### 8.3 错误码（HTTP / RPC）

| HTTP | code | 说明 |
|---|---|---|
| 401 | `unauthorized` | 未登录 / JWT 过期 |
| 403 | `forbidden` | RLS 拒绝 |
| 404 | `not_found` | 无存档 |
| 409 | `version_conflict` | 版本号不兼容 |
| 422 | `invalid_payload` | 存档结构校验失败 |
| 429 | `rate_limited` | 请求过频 |
| 500 | `server_error` | 服务端异常（保留本地存档重试） |

### 8.4 本地优先同步策略

1. 未登录 / 离线：完全走 localStorage。
2. 登录后首次同步：比较 `savedAt`，新者胜出；弹窗让用户选择“使用云端 / 使用本地”。
3. 在线：关键操作后 debounce 5s 上传；离线恢复后先本地结算再上传。
4. 冲突无法自动判定时：保留云端副本（`saves_history`），不覆盖本地，让用户选择。

### 8.5 埋点事件（可选，P2）

| 事件 | 属性 |
|---|---|
| `session_start` | mode, returnAfterMs |
| `offline_report_view` | simulatedMs, truncated, goReady, coinsProduced |
| `action` | type: feed/water/clean/light/collect/use_item |
| `purchase` | itemId, price, tab |
| `fish_death` | typeId, cause, ageDays |
| `daily_rating` | score, grade |

---

## 9. 变更记录

| 版本 | 变更 |
|---|---|
| v1.0 | 初始接口契约：领域模型 v2、引擎 `advance`、商店 `canBuy/buy/useItem`、道具表、错误码、云存档 API 预留 |
| v1.1 | 评审修订：同步背包 / 打氧袋 / 自由摆放 / 鱼缸尺寸；`FishBag.lastMixAt`；`AdvanceReport.bagsThermoReady`；`setHeaterTarget`；过温过水错误码；存档校验规则；滤材效率下限 |
