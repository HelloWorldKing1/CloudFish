# 云养鱼 · AI 自制美术资源方案

| 项 | 内容 |
|---|---|
| 目标 | 用 AI（生图模型 + 编码 Agent）在 1 个工作日内做出符合 [`art-style.md`](./art-style.md) 的 P0 全套美术资源 |
| 风格前提 | 深色仪表盘 + 通透玻璃缸 + 扁平矢量微渐变；鱼和造景需要**分层 SVG**（可做摆尾 / 鳍动画） |
| 核心结论 | **AI 出参考图 → 用编码 Agent 重建分层 SVG → 截图对比迭代**；位图（图鉴插画 / 宣传图）才直接使用 AI 成图 |
| 合规 | 只用可商用工具，逐项登记到 `CREDITS.md`（见 [`assets.md`](./assets.md) 第 6 节） |

---

## 1. 路线总览：三类资产、三条路线

| 资产类别 | 推荐路线 | 工具 | 产出物 | 是否直接入包 |
|---|---|---|---|---|
| 鱼（3 种，需摆尾 / 鳍动画） | **A. 参考图 → 分层 SVG 重建** | 生图模型 + 编码 Agent（LLM）+ headless 截图对比 | `*.svg`（`viewBox 104×64`，含 `.tail/.fin-pect/.fin-dorsal`） | 是（SVG） |
| 绿植 / 造景 / 设备 / 打氧袋 | **A'.** 规格直出 SVG（或参考图辅助） | 编码 Agent（按 `art-style.md`） | `*.svg` | 是（SVG） |
| 道具图标（24px 线性）/ 图鉴剪影 | **A'.** LLM 生成 SVG + Lucide 功能图标 | 编码 Agent / Lucide / PhyloPic | `*.svg` | 是（SVG） |
| 图鉴插画 / 启动图 / 分享卡（P1） | **B. 位图直出** | 生图模型（带风格参考） | WebP/AVIF 512–1024 | 是（位图） |
| 音效 / BGM | **C.** 首选 WebAudio 合成；不足时 AI 音效 | WebAudio / ElevenLabs SFX / Stable Audio | 代码 / OGG | 视情况 |

> **为什么不直接用 AI 图当鱼贴图？**
> 1) 风格难统一（每条鱼建模不一致）；2) 位图无法拆分尾巴 / 鳍做 CSS 动画；3) 体积大、缩放糊；4) 透明底 / 白边难处理。
> **为什么不能只靠自动矢量化（Image Trace）？**
> 自动描摹得到的是整块路径，**不会按尾 / 胸鳍 / 背鳍分层**，游戏里做不了独立动画，也难以换色和统一描边。所以分层 SVG 必须“按规格重建”（LLM 写代码 + 少量手工修）。

---

## 2. 工具清单（按预算）

| 用途 | 0 预算 | 小预算 / 主力 | 说明 |
|---|---|---|---|
| 概念 / 参考图（位图） | 即梦★、通义万相、LiblibAI、本地 Stable Diffusion / ComfyUI、Krea 免费档 | Midjourney、Adobe Firefly、ChatGPT 图像、Flux（API） | 选能设置「风格一致性 / 参考图」且**允许商用**的工具；记录模型与日期 |
| 直出矢量 SVG | 编码 Agent（Claude / GPT 等 LLM 写 SVG） | Recraft（直接生成矢量 + 风格参考） | 矢量生成后仍需按 `art-style.md` 校色、拆层 |
| 位图 → 矢量 | Inkscape（Trace Bitmap）、SVGcode | Illustrator Image Trace、Vectorizer.ai、Recraft 矢量化 | 只用于参考或大块形状提取，不用于分层鱼 |
| 抠图 / 修复 / 放大 | rembg、Upscayl | Photoshop、Magnific | 位图路线使用 |
| SVG 压缩 / 清理 | SVGO、SVGOMG | — | 目标单鱼 ≤ 6KB |
| 渲染 / 对比 | 仓库的 headless Chrome 截图脚本 + 原型页面 | — | 同屏对比原图与实装效果 |
| 设计 / 拆层（可选） | Figma 免费、Inkscape | Figma / Illustrator | 微调节点、色彩校对 |
| 图鉴 / 分享图排版 | Figma | — | 统一版式与文字 |
| 音效 | WebAudio 合成（零素材） | ElevenLabs Sound Effects、Stable Audio | 商用条款逐项确认 |

> 商用提示：Midjourney 需付费订阅才有商用权；ChatGPT / Firefly 等以官网条款为准；开源模型注意 License（如 Flux schnell 为 Apache-2.0、Flux dev 非商用、SDXL 为 OpenRAIL 类允许商用但需自行确认）；国内平台（即梦 / 通义 / LiblibAI）看各自会员与商用协议。**不确定时只用 LLM 直写 SVG——输出是代码，无素材授权问题。**

---

## 3. 步骤详解

### 阶段 0 · 准备（约 30 分钟）

1. 读 `docs/art-style.md`，把**色板、鱼种设定、动效节奏**当作唯一标准。
2. 建一份「AI 美术日志」`docs/ai-art-log.md`（模板见第 7 节），每个资产记录：工具、模型、日期、prompt、seed、原始文件、修改说明。
3. 选定 2–3 个工具（推荐：1 个生图 + 1 个编码 Agent + SVGO + headless 截图）。确认该生图工具的商用条款并截图存档。
4. 把原型 `prototype/index.html` 当前鱼 SVG 当“锚点基准”——新素材与它同屏对比。

### 阶段 1 · 概念参考图（每条鱼 8–12 张，约 1–2 小时）

**目标**：为每种鱼找到“一眼识别点”（草金鱼鳞弧 / 斑马鱼条纹 / 斗鱼大尾），而不是得到最终贴图。

通用 prompt 模板（英文，模型效果更稳）：

```text
flat vector game illustration, side view facing right, centered,
[SPECIES BLOCK],
smooth 3-stop gradient shading, soft top-left highlight, no outline,
rounded shapes, clean silhouette, big bright eye with highlight,
isolated on pure white background, no shadow, no text,
professional mobile game asset, minimalist, flat colors,
palette: [PALETTE BLOCK]
```

三个 `SPECIES BLOCK` / `PALETTE BLOCK`：

```text
goldfish:
  plump round goldfish, flowing forked tail fin, small dorsal fin,
  subtle scale arcs, friendly calm look
  palette: #FDE68A, #FBBF24, #EA580C, #FDBA74, #F97316

zebrafish:
  slim streamlined zebrafish, five vertical royal-blue stripes,
  small forked tail, quick agile look
  palette: #7DD3FC, #E0F2FE, #38BDF8, #1D4ED8, #0369A1

betta:
  elegant betta fish, huge flowing fan tail, long dorsal and anal fins,
  fin rays, regal look
  palette: #C084FC, #A855F7, #7E22CE, #F9A8D4, #E879F9
```

负向 prompt（有负向栏就填，没有就在正文强调不要）：

```text
photo, 3d render, pixel art, thick outline, heavy outline, text, watermark,
multiple fish, aquarium background, plants, realistic scales, scary,
extra fins, human face, eyelashes, cartoon mascot, logo
```

**操作要点**

- 同一鱼种先生成 8–12 张，挑 1 张作**锚点**；其余用作变体参考。
- 支持参考图的工具：Midjourney `--sref`（风格参考）/ `--cref`（角色参考）/ 固定 seed；Firefly 风格参考；Recraft 风格（Style）与固定风格；SD 用同一 checkpoint + LoRA + IP-Adapter；即梦 / 通义选择“参考图 / 角色一致”。
- 单独生成**三视图 / 转面表**（可选）：`character sheet, same goldfish, 3 poses (swimming, resting, turning), white background`，帮助后续重建分层结构。
- 记录被选中锚点的 prompt + seed + 原图文件，放 `art-source/fish/goldfish-ref-01.png`。

### 阶段 2 · 分层 SVG 重建（约 2–4 小时，核心步骤）

**思路**：编码 Agent 读 `art-style.md` + 看参考图 → 输出**分层、可动画、符合色板**的 SVG → 渲染截图 → 对比迭代（2–3 轮）。

给编码 Agent 的提示模板：

```text
请严格按 docs/art-style.md 的「4.2/4.3/4.4 鱼种设定」实现 <goldfish> 的 SVG：
- viewBox="0 0 104 64"，鱼头朝右，中心约 (58,33)
- 必须分组：<g class="tail">、<g class="fin-pect">、<g class="fin-dorsal">、身体（含眼睛高光）
- 渐变 id 用 gb-<species> / gf-<species>；色值只用 art-style.md 2.3 的色表
- 禁止外链、<script>、文字、滤镜；压缩后 ≤ 6KB
- 同时给出 3 个候选方案（A 接近原型 / B 更大胆 / C 更圆润），
  用 headless Chrome 在 106×68 与 212×136 下截图，放到原型里同屏对比
- 自检清单：无粗描边、有 2–3 阶渐变、眼睛有高光、识别点存在（鳞弧/条纹/大尾）
```

**迭代环（每轮 5–10 分钟）**：

1. Agent 输出 3 个候选 SVG → 替换进测试页（或直接注入原型 `fishSVG()`）。
2. headless Chrome 截图（亮灯 / 关灯 / 浑浊 3 种状态 + 5 条鱼同屏）。
3. 按 `art-style.md` 第 9.4 交付检查清单逐条打分：色板、识别点、比例、动画钩子、体积。
4. 把问题反馈给 Agent 修（例：“尾鳍与身体重叠导致摆尾穿模，尾鳍起点右移 2px”“斑马鱼条纹太粗，改为 4.5px”“斗鱼背鳍超出 viewBox 被裁”）。
5. 2–3 轮后定稿 → SVGO 压缩 → 放入 `public/assets/fish/`，记录日志。

**从参考图重建的具体做法**

- 有视觉能力的 Agent 会读图：告诉它“参考图中的配色 / 轮廓比例 / 鳍形状”，但**要求它按规格重写路径**，而不是照抄细节。
- 也可以让 Agent 直接以现有原型 `fishSVG()` 为起点改：给“目标参考图 + 现有 SVG 代码”，让它对齐配色和结构。
- 需要手工微调时：Figma / Inkscape 打开 SVG，调节点与渐变，保持分组名不变。

**同法批量产出**：

- 绿植 / 造景 / 设备 / 鱼袋：不需要生图，直接让 Agent 按 `art-style.md` 第 2.4 / 5.4 节的尺寸、色值、对齐方式（顶部 / 底部）生成 SVG，同样渲染对比。
- 打氧袋：让 Agent 复刻 `art-style.md` 2.4 的 CSS 参数，内部嵌入缩小的鱼 SVG。

### 阶段 3 · 造景 / 设备 / 道具 / 图标（约 2–3 小时）

**SVG 生成提示（通用）**：

```text
按 docs/art-style.md 2.4 与 9.2 生成 <elodea 水蕴草> 的 SVG：
- viewBox 0 0 60 120（宽 56 / 高 112 渲染），底部对齐鱼缸基线
- 颜色只用 art-style.md 2.4 的水蕴草色（茎 #22C55E、叶 #4ADE80）
- 无描边、无外链；给可摇曳部分保留 <svg> 根节点（CSS 动画作用于整个 svg）
- 输出到 public/assets/decor/elodea.svg，并给截图对比
```

**道具图标（24×24 线性）**：

```text
设计一个 24×24 线性道具图标：<硝化菌液>，2px 圆头描边，颜色 currentColor，
24 网格对齐，留 2px 内边距，风格与 Lucide 一致；输出 SVG 路径。
```

- 功能图标直接用 **Lucide**（ISC），不要自己画（水滴、温度计、灯泡、硬币、购物袋、背包、鱼…）。
- 道具图标 9 个自研（普通鱼食、高级鱼食、白点净、硝化菌液、净水剂、应激灵、应急氧气瓶、硝化滤材包、水草液肥）。
- 鱼种剪影 / 图鉴剪影：用 PhyloPic（CC0 / CC-BY 逐项确认）或让 Agent 从鱼 SVG 生成单色剪影（只改 fill / 去渐变）。

### 阶段 4 · 位图路线：图鉴插画 / 启动图 / 分享卡（P1）

```text
flat vector illustration, [goldfish in a planted freshwater aquarium],
soft gradient, dark navy background with cyan glow, calm cozy mood,
square 1:1, no text, consistent palette: #08101D #101B2E #38BDF8 #FBBF24,
clean composition, mobile game codex card art
```

- 一次生成 4–8 张，选 1 张；需要同系列时用 `--sref` / 风格参考 / 固定 seed。
- 放大到 1024（Upscayl / 平台自带）→ 导出 512 WebP（≤ 120KB）→ 记录来源。
- 排版与文字（标题、评级字母）在 Figma / 前端做，**不要让模型生成文字**。

### 阶段 5 · 音效（可选）

- 优先按 `architecture.md` 第 9 节用 WebAudio 合成（零素材、零授权）。
- 想更饱满：ElevenLabs Sound Effects / Stable Audio 生成 `aquarium bubbles loop`、`water pour`、`coin collect` 等，剪辑为 OGG ≤ 30KB；逐条登记授权；Kenney CC0 音频可兜底。

---

## 4. 一致性控制清单（最重要的 6 条）

1. **色板锁死**：prompt 里写 hex；SVG 里只允许 `art-style.md` 色表内的颜色；最后用脚本检查 SVG 中的 hex 是否在白名单。
2. **同一“锚点”贯穿**：每条鱼只留 1 张锚点参考图；后续变体（图鉴、图标、生病状态）都基于它。
3. **按规格重建而非描摹**：`viewBox`、分组名、渐变 id 命名、动画 class 一个不能少。
4. **同屏对比**：每次改完都在原型的 3 种环境（开灯 / 关灯 / 浑浊）下截图比对，而不是只看白底单图。
5. **体积与性能**：SVG 压缩 ≤ 6KB；每张图单独检查 headless 渲染 60fps 不卡（5 鱼 + 特效）。
6. **迭代 2–3 轮就停**：避免过度打磨；达到 `art-style.md` 9.4 清单即可进入下一资产。

---

## 5. 质量门（每个资产过一遍）

- [ ] 色值全部来自 `art-style.md` tokens（SVG 内 hex 在白名单内）
- [ ] 识别点明确：一眼能区分草金鱼 / 斑马鱼 / 斗鱼
- [ ] 无粗描边、有 2–3 阶渐变、高光方向统一为左上
- [ ] SVG：`viewBox` 正确、无外链 / 文字 / 脚本 / 滤镜、id 带前缀且不冲突、压缩后 ≤ 6KB
- [ ] 动画钩子：`.tail / .fin-pect / .fin-dorsal` 齐全；动画周期符合 4.2–4.4
- [ ] 在开灯 / 关灯 / 浑浊遮罩下都能辨认；`prefers-reduced-motion` 下无持续动画
- [ ] 鱼卡片 / 看板 / 商店卡片里的对比度达标（≥ 4.5:1）
- [ ] 已登记 `docs/ai-art-log.md` + `CREDITS.md`；原图与 prompt 存档

---

## 6. 建议排期（0 预算 / 1 人 + AI）

| 时段 | 内容 | 产出 |
|---|---|---|
| 0.5h | 阶段 0 准备 + 工具授权确认 | 日志模板、锚点基准 |
| 1.5h | 三条鱼概念图（各 8–12 张）+ 选锚点 | 3 张锚点参考图 |
| 3h | 三条鱼分层 SVG 重建 + 2 轮迭代 | 3 个鱼 SVG + 状态 class 验证 |
| 2h | 绿植 / 造景 / 设备 / 鱼袋 SVG（Agent 直出） | 10+ 个 SVG |
| 1.5h | 9 个道具图标 + Lucide 接入 + 剪影 | 图标集 |
| 1h | 原型集成、三环境截图、色板白名单检查、CREDITS | 可验收的 P0 美术包 |
| （P1） | 图鉴插画 3–6 张、分享卡、音效 | 位图 / 音频 |

合计约 **1 个工作日**拿到 P0 全套（不含图鉴插画与音效）。

---

## 7. `docs/ai-art-log.md` 记录模板

```markdown
# AI 美术生成日志

| 资产 | 工具 / 模型 | 日期 | 用途 | 是否直接入包 | 原始文件 | 备注 |
|---|---|---|---|---|---|---|
| goldfish 锚点参考 | 即梦 vX | 2026-xx-xx | 草金鱼概念参考 | 否 | art-source/fish/goldfish-ref-01.png | seed 12345；仅参考 |
| goldfish.svg | Claude 编码 Agent（手写 SVG） | 2026-xx-xx | 草金鱼游戏贴图 | 是 | public/assets/fish/goldfish.svg | 3 轮迭代，SVGO 压缩 4.8KB |

## 记录项
- prompt（原文）、seed、模型版本、平台、账号套餐（确认商用）
- 生成的原始文件路径（建议放 `art-source/`，不随发布包打包）
- 人工修改说明（改了哪些路径 / 颜色 / 节点）
- 最终文件与体积
```

---

## 8. 合规清单

- 只用**允许商用**的生成工具；免费档不能商用就不要用其产出。保存条款截图（放 `art-source/licenses/`）。
- prompt 不写 “in the style of [在世艺术家 / 知名 IP]”，不模仿受保护角色、品牌 logo、真实产品。
- AI 生成/辅助的素材在 `CREDITS.md` 单列一节「AI 辅助生成」，说明工具与改动；LLM 直写 SVG（纯代码）也记录 prompt。
- 位图原图、prompt、seed 留在仓库 `art-source/`（或仅本地归档），发布包只带压缩后的 `public/assets/`。
- 版权存疑的素材一律不用；能用 LLM 直写 SVG 解决的，优先不依赖位图模型。
