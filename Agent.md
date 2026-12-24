# Agent.md — 云养鱼开发 Agent 工作指南

本文件写给在本仓库工作的 AI 编码 Agent（以及人类开发者）。目标：在不破坏设计意图的前提下，把**云养鱼**从设计推进到可上线产品。

---

## 1. 项目现状（先读）

- 仓库当前内容：`docs/`（正式设计）、`prototype/index.html`（单文件可交互原型）、`README.md`、`Agent.md`。
- **正式工程尚未初始化**（没有 `package.json` / `src/`）。第一个编码任务通常是按 `docs/architecture.md` 第 3 节搭建 Vite + React + TS 工程骨架。
- 原型只是设计演示：数值、规则以 `docs/design.md` 与 `docs/data-interface.md` 为准。**不要**直接把原型的 JS 搬进 `src/game/`；按正式架构重写为 TypeScript 纯函数并配测试。

## 2. 必读文档顺序

1. `docs/design.md` — 游戏设计（玩法、数值、范围、验收）
2. `docs/data-interface.md` — 类型、引擎接口、商店/道具规则、存档格式、错误码
3. `docs/architecture.md` — 分层、目录、渲染、存档、测试策略
4. `docs/art-style.md` — 美术风格：tokens、组件视觉、动效时长、资产规格（实现 UI 前必读）
5. `docs/ai-art-workflow.md` — AI 自制美术资源流程（制作 / 替换 SVG 时参考）
6. `prototype/index.html` — 手感与界面参考（只作参考）

发现文档与实现冲突时：**以设计文档为准**；若设计文档本身有误或需要变更，先改文档并说明理由，再改代码。

---

## 3. 黄金规则（必须遵守）

1. **逻辑纯函数化**：`src/game/` 不得 import React、Zustand、DOM API；不直接调用 `Date.now()` / `Math.random()` / `localStorage`。时间与随机由参数传入。
2. **数值单一来源**：所有数值常量只放在 `src/game/balance.ts`；内容配置（鱼种、设备、绿植、耗材、商店、任务）放 `src/data/`。组件里禁止硬编码数值（价格、倍率、阈值）。
3. **状态只走 action**：组件不得直接修改 `save`；所有修改通过 `store` 的 action 调用 `game/rules/*`。
4. **修改前先写/改测试**：引擎规则变更必须同时新增或更新 `tests/game/*.test.ts`，并保证全绿。
5. **存档兼容**：改变 `SaveData` 结构必须 `version + 1` 并补 `lib/migrate.ts` 的迁移与 fixture；不得让老存档直接崩。
6. **小步交付**：一次只做一件事（一个系统 / 一个面板 / 一个规则），每步可运行、可测试。
7. **不动设计方向**：不要自行删除硬核机制（硝化 cycle、滤材效率、绿植昼夜、设备槽、待收上限、安心出门、冷却/拒食规则）来“简化开发”；若确实要调整，先更新 `docs/design.md` 并说明。
8. **中文界面**：所有面向用户的文案用简体中文。

---

## 4. 架构与目录职责

```
src/game/        纯逻辑：balance.ts / types.ts / advance.ts / selectors.ts / rng.ts / rules/*
src/data/        静态内容配置：鱼种、设备、绿植造景、耗材、鱼缸、商店、任务、成就、事件
src/store/       Zustand：saveStore（持久化状态 + actions）、uiStore（瞬态 UI）、loop.ts（1s tick）
src/lib/         storage / save / migrate / date / audio
src/features/    tank / fish(swarm) / actions / shop / tasks / codex / report
src/components/  原子组件（Modal、Toast、Button、Bar…）
tests/game/      Vitest 引擎测试
e2e/             Playwright
prototype/       设计原型，只读参考（可更新以保持同步，但不作为实现来源）
```

依赖方向：`features/components → store → game → data/balance → lib`。反向依赖一律禁止。

---

## 5. 设计不变量（实现时不能破坏）

### 5.1 时间与结算

- 离线结算时长 `min(now − savedAt, 8h)`；超过 8h 部分**冻结**（不产币、不衰减，报告注明）；超过 8h 的历史产币期直接跳过（不补发），待收不受影响。
- `now < savedAt` → 时间回拨：不结算，校正 `savedAt = now`，返回 `rollback: true`。
- 离线判定阈值：`elapsed > 5 分钟`；≤ 5 分钟静默结算。
- 所有速率按「每小时」定义，`× dtMs / 3_600_000`；离线固定 1 分钟步长。
- 同 `seed` + 同操作序列 → 结果完全一致（确定性 RNG）。
- 所有 0~100 参数必须 clamp；不得出现 NaN / 负数。

### 5.2 水质

- `溶氧上限 = 100 − max(0, T − 26) × 4`。
- 清澈：自然 −6/h，硝化不足 −(1−cycle/100)×4/h，过滤 +(5/7/10)×eff/h；鱼食 −2/粒（高级 −1）；换水 +40。
- 绿植：开灯 水蕴草 +4 / 莫斯 +2 / 水榕 +3（液肥只加成开灯产氧 ×1.5，关灯耗氧不变）；关灯 −2 / −1 / −1.5。
- 鱼耗氧：开灯 −3/条，关灯睡觉 −2.2/条，T > 28 额外 −1.5/条。
- 清洗滤材：免费，eff → 100%，cycle −10；cycle < 60 需 UI 警告；滤材效率**下限 10%**（不会到 0）。
- 硝化菌液 +30；硝化滤材包 25 币：eff → 100%，cycle 不变（P1 液肥见设计）。
- 换水：清澈 +40、溶氧 +5、温度向“室温 − 2℃”移动最多 2℃（有加热棒 1℃）；清澈 ≥ 95 禁用。
- 温度：无加热棒向室温 0.6℃/h；加热棒 2℃/h 向目标（22~28，默认 25，可调，`setHeaterTarget`），只加热不制冷；缸温 clamp 4~40℃。

### 5.3 鱼

- `satiety` 是饱食度；−10/h（关灯 −7/h）；< 10 health −2/h；≥ 85 拒食且不消耗鱼食。
- 喂食：每鱼 1 粒；普通 +30 饱食 / +5 成长 / 清澈 −2 / 溶氧 −2；高级 +40 / +9 / mood +8 / 清澈 −1 / 溶氧 −1。
- 成长：喂食加成 + 舒适成长（温度舒适、O2 ≥ 60、清澈 ≥ 50、health ≥ 70、satiety ≥ 30）0.5/h；100 成熟（不存 `mature` 字段，用 selector）。
- mood 目标公式（GDD 3.3.1）：基础 10 + 温度 25 + 溶氧 20×min(O2,60)/60 + 清澈 15×min(C,60)/60 + 硝化 10×min(cycle,80)/80 + 造景 min(15,Σ) + 开灯 5 + 社交修正；每小时最多变 30 点。
- 产币：入缸时 `nextProduceAt = now + 2h`；未成熟期间 `nextProduceAt` 保持 `now + 2h`（成熟后约 2h 首期）；成熟、satiety ≥ 20、mood ≥ 20、未病、health > 0 时每 2h 一期 `round(produce × (0.6 + mood/100×0.6))`（取当时 mood）；停产时 `nextProduceAt` 照常推进；待收上限 6 期。
- health < 35 每条独立每小时 8% 患病（白点病，停产，health −3/h；不自愈不传染）；白点净治愈并 `health = max(health, 50)`。
- 图鉴 `firstObtainedAt` 在**入缸时**写入（不是购买时）。
- 休闲模式：health 保底 1，离线期间保底 10，不死；硬核模式 health ≤ 0 死亡 → memorial。

### 5.4 商店、背包与放入

- 鱼缸有尺寸：小 30cm（30×20×24cm）/ 中 45cm（45×28×30cm, 300 币）/ 大 60cm（60×35×36cm, 600 币）；商店鱼缸 Tab 按尺寸选择；只能升级，换缸保留鱼 / 设备 / 造景 / 水质 / cycle。
- **购买不入缸、不入缸内**：鱼苗 → `inventory.fishBags`（充水充氧打氧袋，袋温 = 室温 − 2）；设备 / 过滤器 → `inventory.ownedEquipment`；绿植造景 → `inventory.ownedDecorations`；消耗品 → 加库存；只有鱼缸是购买即换缸（二次确认）。
- 鱼苗容量校验：`plannedFishCount = fish.length + fishBags.length < capacity`；解锁 cycle（斑马鱼 50、斗鱼 90）。斗鱼混养在**入缸时**二次确认。
- 设备槽：过滤器占 1；总占用 = 1 + heater + airPump + autoFeeder ≤ equipmentSlots；同款不可重复安装；**槽位在 `installEquipmentFromBag` 时校验**（槽满 → 提示先卸下，不丢物品）。
- 造景槽：`decorations.length ≤ decorSlots`；水草可多株；**在 `placeDecorFromBag` 时校验**；落点 x 存入 placement（自由摆放）。
- 造景 mood 合计上限 15。
- 买前一律 `canBuy`；UI 标签优先级：已拥有 / 背包中已有 → 未解锁 → 缸满（含背包鱼袋）→ 余额不足 → 可购买。
- 道具：白点净只对病鱼；氧气瓶封顶到当前温度上限；净水剂不改温度；菌液 cycle 满不可用；滤材包 cycle 不降。
- 拖拽 / 点击放入统一走 `placeFishBag / placeDecorFromBag / installEquipmentFromBag`；卸下与收回走 `uninstallEquipment / removeDecoration`，全部回背包。
- 过滤器替换：新过滤器效率 100%、cycle 不变；旧过滤器回背包（`internal` 被替换后不回收）。
- 二次确认仅 4 种：换缸、未完成过温过水强行入缸、斗鱼混养（入缸时）、cycle < 60 清洗滤材。

### 5.5 打氧袋过温过水

- 买到的鱼在打氧袋里：`{ inTank:false, temp: roomTemp(now)-2, temp0, floatSince:0, mix:0, lastMixAt:0 }`。
- 放入鱼缸（`placeFishBag(bagId, x, y)`）：`inTank=true`，浮在顶部区域（x 12..88，y 8..34），`floatSince = now`。
- 过温进度：`progress = clamp((now - floatSince) / THERMO_MS, 0, 1)`；袋温 = `temp0 + (缸温 - temp0) * progress`；正式版 `THERMO_MS = 10 分钟`（可离线计时），**原型加速为 8 秒**。
- 过水：过温完成后才能 `mixBagWater`，共 3 次（每次兑入 1/4 缸水）；正式版每次需间隔 2 分钟（记录 `lastMixAt`，错误码 `mix_cooldown`）；原型点击即完成（不实现间隔）。
- 入缸（`releaseBag(bagId, { confirmed })`）：
  - 鱼缸未满（`fish.length < capacity`）、袋必须在缸内；
  - 未确认且（未完成过温过水 或 斗鱼混养风险）→ `needs_confirm`；
  - 完整过温过水：mood +5；未过温：health −20、mood −15、25% 白点病；未过水：health −10、mood −10（叠加）；
  - 初始 growth 0、satiety 70、mood 60（±修正）、health 100（−惩罚）、nextProduceAt = now + 2h；入缸位置 = 袋子的 x/y；**codex 在此时记录 firstObtainedAt**。
- 鱼袋不占鱼缸容量、不产币、不受缸内参数影响、不参与「安心出门」判定；可 `takeBagBack` 取回背包并重置进度。
- 离线期间完成过温的鱼袋记入 `report.bagsThermoReady`（仍需玩家手动过水 / 入缸）。

### 5.6 解锁与初始

- 初始存档（`createNewSave`）：150 币、普通鱼食 ×10、硝化菌液 ×1、草金鱼成鱼 ×1（growth 100、satiety 80、mood 70、health 100、pendingBatches 1、pendingCoins 10、nextProduceAt = now + 2h）、小缸、内置过滤器 eff 100%、cycle 40、温度 24、清澈 90、溶氧 95、关灯。
- 成就 / 每日任务 / 每日事件 / 评分按 GDD 3.6 / 3.7。

---

## 6. 编码约定

- TypeScript `strict: true`；不用 `any`（确实需要时用 `unknown` + 类型收窄）。
- 数值计算使用 `number`；货币落库前 `Math.round`；展示时按需 `toFixed(1)`。
- 函数命名：引擎规则 `feed / waterChange / cleanFilter / collectCoins / useItem / setHeaterTarget / advance / canBuy / buy / placeFishBag / mixBagWater / releaseBag / takeBagBack / placeDecorFromBag / installEquipmentFromBag / uninstallEquipment / removeDecoration`；选择器 `isMature / moodTarget / calcRates / checkGoReady / bagReleasePlan`。
- 错误返回统一 `ActionResult`（见 `data-interface.md` 4.3），不抛异常做业务流。
- 日志：只用 `game` 的 `appendLog(save, kind, text, data?)`，长度裁剪到 100 条。
- React：函数组件 + hooks；store 用 selector 订阅最小切片；rAF 不触发 setState。
- 样式：Tailwind 为主；复杂动画用 CSS class + `data-state` 属性；颜色 / 圆角 / 动效时长取自 `docs/art-style.md` 的 tokens（CSS variables），不在组件里写死未登记的 hex。
- 注释：解释“为什么”（水族机制、设计取舍），不复述代码。
- 文件命名：组件 PascalCase；引擎/工具 camelCase。

---

## 7. 常用任务配方

### 新增鱼种
1. `data/fish.ts` 增加 `FishTypeDef`；`types.ts` 扩展 `FishTypeId`。
2. `balance.ts` 如有新数值。
3. `lib/save.ts` 的 `createNewSave` 无需改（除非初始鱼）。
4. 商店自动上架（`data/shop.ts` 加一条）。
5. 渲染层 `features/fish/species.ts`（SVG / 配色 / 游速）。
6. 测试：新鱼购买解锁、温度区间、社交修正、产币。
7. 同步 GDD 鱼种表。

### 新增商品 / 设备 / 造景 / 道具
1. 在对应 `data/*.ts` 定义（含 price、desc、效果）；`shop.ts` 加上架与排序。
2. 若为新类别效果：在 `game/rules/*` 实现纯函数 + 在 `balance.ts` 放常量。
3. 更新 `canBuy` / `buy` / `useItem` 分支与 `ErrorCode`。
4. 更新 UI 卡片渲染（通常自动由配置生成）。
5. 测试 `canBuy` 各失败分支、`buy` 扣币与效果、`useItem` 边界（封顶 / 不可用）。
6. 同步 GDD 商品表与 `data-interface.md`。

### 新增每日任务 / 成就
1. `data/tasks.ts` / `data/achievements.ts` 加定义；扩展联合类型。
2. `game/rules/tasks.ts` 在对应事件处调用 `bumpTask(save, taskId, delta)`。
3. 跨天重置走 `rollDailyIfNeeded`（本地日界 `YYYY-MM-DD`）。
4. 测试：进度累加、领取、跨天重置。

### 调整数值
1. 改 `balance.ts`（或 data）。
2. 跑 `tests/game/`，更新与经济/离线相关的快照测试。
3. 更新 `docs/design.md` 第 4 节与 `docs/data-interface.md` 3.1 的常量表。

### 存档结构变更
1. `types.ts` 改类型；`version++`。
2. `lib/migrate.ts` 加 `vN → vN+1` 迁移函数（幂等）。
3. `tests/fixtures/save_vN.json` + 迁移测试。
4. 同步 `data-interface.md` 第 6 节。

---

## 8. 测试要求

- 引擎：`src/game/` 覆盖率 ≥ 90%；每个速率至少一个 1 小时对拍用例；clamp 边界；无 NaN。
- 必测清单：8h 截断（含超过 8h 产币期不补发）、时间回拨、休闲不死、硬核死亡、安心出门 buff、确定性（同 seed 同结果）、滤材效率下限 10%、产币时刻表（未成熟不产 / 成熟后 2h 首期 / 待收 6 期）、`canBuy` 全失败分支、换缸保留、购买入背包（鱼入袋）、落点坐标保留、槽满不丢物品、打氧袋过温进度 / 过水次数与间隔 / 未完成入缸惩罚 / codex 入缸记录、每个道具的成功/失败用例、加热棒目标 22~28、签到与评分公式、存档迁移、损坏回退。
- E2E 关键路径：
  `用菌液 → 开灯 → 喂食 → 换水 → 清洗警告 → 商店买斑马鱼（打氧袋入背包）→ 背包拖进鱼缸 → 过温 → 过水 ×3 → 入缸 → 快进 2h → 收币 → 买过滤器与加热棒拖入安装（落点坐标）→ 买绿植拖到指定位置 → 买中缸换缸 → 应急氧气瓶救浮头 → 离线模拟 → 离线报告`。
- 提交前必须：`npm run test` 通过、`npm run build` 通过（若已初始化）；没有跳过或只写 `.skip` 的测试。

---

## 9. 原型同步规则

- `prototype/index.html` 是单文件、无构建、直接可开的设计演示。
- 改动玩法规则时：优先改正式文档 → 再改正式代码与测试 → 最后视需要同步原型（可选，但不要让原型“看起来和文档矛盾”）。
- 原型内置 `window.__CF__` 调试句柄（`state` / `simulate` / `fastForward` / `canBuy` / `buy` / `useItem` 等）与「快进 2h」演示工具；它们只供原型调试，不是正式 API。
- 原型只用独立 key `cloud-fish-prototype-v1`，不要与正式存档 key `cloud-fish:save` 混用。
- 原型里可以简化（无每日任务 / 评分 / 图鉴等），但以下数值必须与设计一致：水质速率、喂食、产币、价格、解锁条件、离线规则、打氧袋过温过水惩罚、缸体尺寸与容量。
- 原型顶部的 **💰 +100** 与 **⏩ 快进 2h** 是测试工具，不得当作正式功能设计。

---

## 10. 禁止事项

- ❌ 在组件里写死价格、倍率、阈值。
- ❌ 在 `game/` 里 `import React`、`import { create } from 'zustand'`、直接用 `Date.now()` / `Math.random()` / `localStorage`。
- ❌ 每帧 `setState` 驱动鱼游动（用 `swarm.ts` + rAF 写 style）。
- ❌ 在 tick 中每次写 localStorage（10 秒节流 + 关键操作立即写 + pagehide）。
- ❌ 绕过 `canBuy` 直接扣币发货；绕过 `advance` 直接改时间/数值。
- ❌ 出售“无副作用”的数值（禁止把清洗 cycle 代价、拒食、待收上限、离线 8h 上限去掉）。
- ❌ 为了“过测试”删掉/放宽硬核机制。
- ❌ 引入新依赖前不说明理由（尤其游戏引擎、UI 组件库、状态库替代品）。

---

## 11. 提交规范（建议）

- `feat:` 新功能（如 `feat(shop): 6 分类商店与槽位替换`）
- `fix:` 修复（如 `fix(engine): 离线结算截断 8h`）
- `docs:` 文档（如 `docs: 更新商店商品表`）
- `test:` 测试
- `refactor:` 重构
- 提交信息中文或英文均可，保持单行摘要 + 可选正文说明。
- 每次提交包含对应测试；涉及数值/规则时包含文档更新。

---

## 12. 完成定义（DoD）

一个任务算“完成”需要同时满足：

- [ ] 行为符合 `docs/design.md` 与 `docs/data-interface.md`
- [ ] 纯函数实现 + 单元测试覆盖（含失败分支）
- [ ] UI 有明确反馈与不可用原因提示
- [ ] 相关文档同步更新
- [ ] `npm run test` / `npm run build` 通过
- [ ] 没有新增硬编码数值与架构反向依赖
