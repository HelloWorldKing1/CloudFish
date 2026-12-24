# 云养鱼 · 美术与音频资源方案

| 项 | 内容 |
|---|---|
| 对应设计 | [`design.md`](./design.md)（第 6 节 美术与音频方向）· [`art-style.md`](./art-style.md)（风格、tokens 与资产规格） |
| 目标 | 给出一份**可商用、授权清晰、风格可控、体积小**的资源获取与自制方案 |
| 自制流程 | 用 AI 自制素材的完整流程见 [`ai-art-workflow.md`](./ai-art-workflow.md) |
| 原则 | 先自研 SVG / WebAudio，再考虑 CC0 素材与购买；所有外部素材必须记录来源与授权 |

---

## 0. 当前使用情况（原型与 MVP）

- 原型 `prototype/index.html` **未使用任何第三方图片 / 音频**：鱼、绿植、造景、设备全部为内联自研 SVG + CSS；界面字体使用系统字体栈；emoji 由操作系统字体渲染（若要跨平台一致，再替换为 Fluent Emoji（MIT）或 Twemoji（CC-BY 4.0）并按要求署名）。
- MVP 计划相同：自研 SVG + WebAudio 合成，不引入需署名的第三方素材。
- 正式工程上线前，若引入任何外部素材：在仓库根目录维护 `CREDITS.md`（见第 6 节模板）；CC-BY 素材需在「关于」页可达。

---

## 1. 选型原则

1. **优先授权最干净**：CC0 > OFL / MIT / ISC / Apache-2.0 > CC-BY（需署名）> 厂商免费商用（需按其条款标注）> 付费商用授权。
2. **禁止使用**：CC-BY-NC / 仅个人学习 / 未注明授权 / 来源不明 / 从其他游戏扒取 / 未授权字体（如方正、微软雅黑等系统商用字体）。
3. **风格统一优先于数量**：本游戏是「通透玻璃缸 + 扁平矢量 + CSS 动画」，鱼和造景自研 SVG 最统一、最好做动画、体积最小。
4. **可追溯**：每个外部素材都写进 `CREDITS.md`（见第 6 节模板），保存原始 License 文件或页面截图。
5. **条款以官方页面为准**：本文件只做索引，下载前仍要核对官网 LICENSE。

---

## 2. 按品类推荐

### 2.1 鱼、绿植、造景（核心美术）

| 方案 | 来源 | 授权 | 说明 |
|---|---|---|---|
| **自研 SVG + CSS**（推荐） | 本项目 `prototype/index.html` 已有鱼 / 水草 / 石头 / 沉木 / 底砂的 SVG 雏形 | 自有 | 3 种鱼 + 3 种绿植 + 3 种造景 + 1 条金鱼成鱼，工作量可控；一致性好、可做摆尾 / 摇曳 / 转向动画 |
| Kenney Fish Pack | <https://kenney.nl/assets/fish-pack>（OpenGameArt 镜像 <https://opengameart.org/content/fish-pack-0>） | **CC0** | 120 个鱼类 / 水下元素，PNG（两种尺寸）+ SVG + spritesheet；卡通扁平风，适合做参考或直接改造 |
| Roku6 PixelFishes | <https://roku6.itch.io/pixelfishes> | **CC0** | 50+ 鱼图标 32×32 像素风；若切换像素风格可用 |
| itch.io / OpenGameArt 水下素材 | 搜索 `underwater` / `fish sprite` / `aquarium` | 逐项确认 | 很多免费包**未写明授权**，必须逐个核对；优先 CC0 / CC-BY 4.0 |
| CraftPix 免费素材区 | <https://craftpix.net/freebies/> | CraftPix 免费授权 | 免费包可用于商业游戏，但**不可转售 / 再分发素材本身**；下载时保存授权说明 |

> 建议：MVP 沿用原型风格自研 SVG（每条鱼一个组件 + CSS/rAF 摆尾）；Kenney Fish Pack 仅作为造型与配色参考，不直接引入，避免风格混杂。

### 2.2 UI 图标

| 来源 | 授权 | 适用 |
|---|---|---|
| **Lucide** <https://lucide.dev> | ISC（以仓库 LICENSE 为准） | 通用 UI：鱼、水滴、温度计、灯泡、硬币、购物袋、背包、设置等；支持 React 组件 / SVG |
| **Tabler Icons** <https://tabler.io/icons> | MIT | 约 5900 个线性图标，风格与 Lucide 接近 |
| **Material Symbols** <https://fonts.google.com/icons> | Apache-2.0 | 类型更全、可变字重；适合需要大量系统图标的场景 |
| **Game-icons.net** <https://game-icons.net> | **CC-BY 3.0**（需署名；部分 CC0） | 游戏向图标：鱼、水泡、过滤器、水族箱等；使用时按作者署名 |
| **Twemoji** <https://github.com/jdecked/twemoji> | CC-BY 4.0 | 原型里的 emoji 想要跨平台一致时的替换方案（需署名） |
| **Fluent Emoji** <https://github.com/microsoft/fluentui-emoji> | MIT | 微软 3D/扁平 emoji，MIT 授权，适合道具 / 成就图标 |
| **Noto Emoji** <https://github.com/googlefonts/noto-emoji> | 仓库 LICENSE 为 OFL 1.1（图像文件条款以各目录为准） | 备选 |

> 建议：功能图标统一 Lucide（或 Tabler），水族专属的 10 个左右道具图标自研 SVG；原型里的 emoji 只是占位。

### 2.3 图鉴插画与剪影

| 来源 | 授权 | 用法 |
|---|---|---|
| **PhyloPic** <https://www.phylopic.org> | 每张图单独标注（多为 CC0 / CC-BY） | 生物剪影，适合图鉴「未解锁剪影」与进化树式展示 |
| **Wikimedia Commons** | 逐文件确认（美国政府 NOAA / USFWS 作品多为公有领域） | 老式鱼类科学插画、真实鱼种参考图 |
| **Public Domain Vectors / SVG Repo** | 逐图标确认 | 公有领域 / CC0 矢量插画；SVG Repo 需看每个图标的具体授权 |
| **Pexels / Unsplash** | 各自 License（可商用，不可原样转售） | 仅适合做参考或背景氛围图，不适合直接当游戏素材 |
| AI 生成（Firefly / Midjourney / Recraft / SD） | 看各平台商用条款 | 可用于图鉴大图、背景插画；注意风格一致与不模仿在世画家 / 商业 IP |

### 2.4 场景背景、玻璃、水面质感

- **推荐自研 CSS**：玻璃高光、水面波纹、底砂、光束、浑浊遮罩、夜间遮罩——原型已全部实现，无需外部素材。
- 需要的纹理噪点可用 `SVG feTurbulence` 生成，零文件、零授权问题。
- 如果要做「大缸背景图」：AI 生成 + 自研鱼层叠加，或 Pexels / Unsplash 找海水底图（注意不要直接再分发原图）。

### 2.5 中文字体

| 字体 | 授权 | 建议用途 |
|---|---|---|
| **系统字体栈** `-apple-system, PingFang SC, Microsoft YaHei, sans-serif` | 系统自带，网页声明不构成嵌入分发 | 正文 / UI（原型与 MVP 方案，零加载成本） |
| **思源黑体 Source Han Sans SC / Noto Sans SC** | **OFL 1.1** | 正式版正文可选（子集化后引入） |
| **思源宋体 Source Han Serif SC** | OFL 1.1 | 图鉴 / 日志等叙事文本 |
| **霞鹜文楷 LXGW WenKai** | OFL 1.1 | 日志、纪念册、图鉴名称的手写感标题 |
| **得意黑 Smiley Sans** | OFL 1.1 | 标题 / Logo / 活动海报 |
| **MiSans（小米）** | 小米免费商用条款（需在软件中注明 MiSans，不可修改字形） | 备选 UI 字体 |
| **阿里巴巴普惠体** | 阿里免费商用条款 | 备选 UI 字体 |

**实践建议**

- MVP 直接用系统字体栈；正式版若要统一视觉，用「思源黑体 / 霞鹜文楷（标题）」+ 子集化。
- 中文 Web 字体务必按用字子集化：`cn-font-split`、`glyphhanger`、`fontmin`，避免几 MB 全量字库拖慢首屏。
- **不要使用**：方正 / 汉仪等商业字库（未购买授权）、微软雅黑（Windows 系统字体不可用于网页嵌入分发）等。

### 2.6 音效与 BGM

| 方案 | 来源 | 授权 | 说明 |
|---|---|---|---|
| **WebAudio 合成**（设计已采用） | 自研 | 自有 | 气泡、收币、连击、换水、购买、警告用振荡器 + 包络合成；零版权风险、体积为 0 |
| **Kenney Audio 系列** | <https://kenney.nl/assets/interface-sounds> 等 | **CC0** | Interface Sounds（100 个 UI 音效，OGG）、Impact Sounds、UI Audio 等，适合点击 / 开关 / 确认 / 错误 |
| **Freesound** | <https://freesound.org> | 逐条确认，搜索时筛选 **CC0** | 搜索 `aquarium`、`bubbles`、`water`、`filter`；如 CC0 的 "Water bubbles loop" |
| **OpenGameArt 音效** | <https://opengameart.org> | 逐条确认（优先 CC0） | 有 CC0 的水声 / 气泡 / UI 音效 |
| **Pixabay Sound Effects** | <https://pixabay.com/sound-effects/> | Pixabay Content License | 可商用、无需署名，**不可原样转售 / 再分发**；不是 CC0 |
| **Zapsplat** | <https://www.zapsplat.com> | 免费需署名，付费免署名 | 备选；使用前看最新条款 |
| BGM：Pixabay Music / Free Music Archive / Kevin MacLeod（incompetech） | 各自页面 | Pixabay License / CC-BY / CC-BY 4.0 | 水族氛围轻音乐；CC-BY 需署名；也可用 WebAudio 生成低频环境音 |
| ⚠ 不要用 | BBC Sound Effects、影视原声、其它游戏音频 | 仅个人 / 教育用途或版权不明 | 不能商用 |

**推荐组合**：P0 全用 WebAudio 合成（已规划 7 个音色）；P1 若想更饱满，用 Kenney Interface Sounds（CC0）替换按钮类音效 + Freesound CC0 的水声 / 气泡循环，并在 `CREDITS.md` 记录具体音频 ID。

---

## 3. 针对本项目的落地建议

### 3.1 零预算 · 最稳妥路线（推荐）

| 类别 | 方案 |
|---|---|
| 鱼（3 种） | 自研 SVG（沿用原型：草金鱼橙金、斑马鱼蓝白条纹、斗鱼紫粉大尾）+ CSS / rAF 摆尾、转向、生病白点、浮头 |
| 绿植造景（6+1 种） | 自研 SVG（水蕴草、莫斯、水榕、底砂、石头、沉木），用 CSS `sway` 动画 |
| 背景 / 玻璃 / 水面 / 灯光 / 浑浊 | 纯 CSS + SVG 滤镜，零素材 |
| UI 图标 | Lucide（免费功能图标）+ 自研约 10 个道具/鱼种图标 |
| 图鉴剪影 | PhyloPic（挑公共领域 / CC0 的鱼剪影）或自绘 |
| 字体 | 系统字体栈；标题可选得意黑（OFL） |
| 音效 | WebAudio 合成；补充分用 Kenney Interface Sounds（CC0） |
| 成本 | 0 元；授权风险最低；风格最统一 |

### 3.2 品质提升路线（有预算 / 有画师）

- 鱼与造景：在自研 SVG 基础上请插画师统一升级（扁平滑板 / 微渐变 / 多层阴影），或购买带**明确商用授权**的 itch.io 素材包（保留订单与 license）。
- 图鉴大图：AI 生成（Recraft / Firefly）或委托插画师，按鱼种出一张 512×512 插画。
- 皮肤 / 主题：夜晚水族箱、雨林缸等，可做付费内容（P2）。

### 3.3 文件与命名约定

```text
public/
├─ assets/
│  ├─ fish/        goldfish.svg · zebrafish.svg · betta.svg
│  ├─ decor/       elodea.svg · moss.svg · anubias.svg · sand.svg · stone.svg · driftwood.svg
│  ├─ icons/       items / ui 自研图标（Lucide 走 npm 包，不落 public）
│  └─ fonts/       子集化 woff2（如使用）
└─ audio/          sfx/*.ogg / bgm/*.mp3（若使用外部音频）
CREDITS.md         外部素材署名与授权清单（根目录或 public/assets/CREDITS.md）
```

- 自研 SVG 用 `SVGO` / `SVGOMG` 压缩，React 中通过 `vite-plugin-svgr` 或 `<img>` 引入。
- 位图统一 WebP / AVIF；音频 OGG（Safari 回退 MP3）。
- 每个外部素材下载时同步记录到 `CREDITS.md`。

---

## 4. 快速搜索关键词

- 鱼素材：`fish sprite pack`、`underwater game assets`、`aquarium sprites`、`koi svg`、`betta fish svg`
- 水草造景：`aquatic plants game assets`、`seaweed svg`、`driftwood game asset`、`aquarium decoration sprite`
- UI：`lucide icons`、`game icons aquarium`、`water drop icon`
- 音效：`aquarium bubbles cc0`、`water pour sfx cc0`、`ui coin sound cc0`、`underwater ambience loop`
- 字体：`思源黑体 OFL`、`LXGW WenKai OFL`、`Smiley Sans OFL`

---

## 5. 授权速查

| 授权 | 可商用 | 需署名 | 注意 |
|---|---|---|---|
| CC0 / Public Domain | ✅ | ❌ | 最安全 |
| MIT / ISC / Apache-2.0 | ✅ | 保留版权声明（不放 UI） | 图标库常见 |
| SIL OFL 1.1（字体） | ✅ | 保留 OFL 文本 | 字体文件不可单独售卖 |
| CC-BY 3.0 / 4.0 | ✅ | ✅ 需署名作者 + 来源 + 授权 | 统一放 About / CREDITS |
| Pixabay Content License | ✅ | ❌ | 不可原样转售 / 再分发素材本身 |
| CraftPix 免费授权 | ✅ | 看条款 | 不可再分发素材本身，需保留授权说明 |
| CC-BY-NC | ❌ | — | 不可商用 |
| 未标注 / 仅个人学习 | ❌ | — | 不用 |

---

## 6. CREDITS.md 模板

```markdown
# 素材署名与授权清单（CREDITS）

本项目的第三方素材：

| 素材 | 用途 | 作者 | 来源 URL | 授权 | 是否需署名 | 获取日期 |
|---|---|---|---|---|---|---|
| Lucide Icons | UI 图标 | Lucide Contributors | https://lucide.dev | ISC | 否（保留 License） | YYYY-MM-DD |
| Kenney Interface Sounds | UI 音效 | Kenney | https://kenney.nl/assets/interface-sounds | CC0 1.0 | 否 | YYYY-MM-DD |
| （示例）Water bubbles loop | 气泡音效 | GoldenTricycle | https://freesound.org/... | CC0 1.0 | 否 | YYYY-MM-DD |
| （示例）某鱼剪影 | 图鉴剪影 | 作者 | https://www.phylopic.org/... | CC-BY 4.0 | 是 | YYYY-MM-DD |

用户可见署名页（About / 关于）包含：

- CC-BY 素材的作者、标题、来源链接与授权名称
- 字体授权（OFL 文本放入 `public/fonts/LICENSE-*.txt`）
- 游戏自有美术与程序：© 云养鱼（cloud-fish）
```

---

## 7. 注意

- 授权条款可能更新，以官方页面 / 下载包内的 `License.txt` 为准；下载时保存一份。
- 免费素材不等于可转售素材：不要将下载的素材原样打包进公开仓库或作为素材包再分发。
- 使用 AI 生成内容时确认平台允许商用，并避免模仿受版权保护的具体作品或角色。
- 若将来发布到 Vercel / 应用商店，署名信息需在页面内可达（如「关于」弹窗或页脚链接）。
