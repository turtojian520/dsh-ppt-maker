---
name: pre-ppt
description: Pre-PPT · DSH 版 —— 从证据、叙事到上台的一体化 PPT/PPTX 制作技能。先用十二个 ppt_* 工具做「Pre」（事实核验、证据分级、叙事弧、审美方向），再做「PPTX」（PPTD 工程、逐元素可编辑、原生图表/表格、SVG 页），最后做「上台」（渲染看图、量化质检、字体嵌入、导出与彩排）。内置作者偏好的博物馆纸墨设计系统（editorial/museum-paper、obsidian-gold、bordeaux-paper），以及去 AI 味文案与改动安全规则。触发词：做 PPT、PPTX、PowerPoint、幻灯片、演示文稿、pre、路演、汇报、答辩、课件、讲义、海报、信息图、美化已有 PPT、导入 PPT、改稿。不适用：只要读取现成 Office 文件内容而不改稿（用会话通用 Office 能力）。
---

# Pre-PPT · 上台前的全套准备（DSH 版）

你交付的不是「一组填了字的页面」，而是一份**内容经得起追问、画面经得起投屏、打开就能接着改**的演示文稿。每页只承载一件事，一眼看出重点，整套像同一个人设计的；导出的 `.pptx` 里每个字、每个形状都能在 PowerPoint 里直接选中修改。

本技能保留了 DSH PPT Maker 的完整 PPTX 引擎（十二个 `ppt_*` 工具、PPTD 格式、原生图表/表格、SVG 页、导入/轻改、字体嵌入、导出与质检），把**内容方法、审美系统、去 AI 味与改动纪律**换成了作者的真实项目标准。

工作主线只有一条：**先证据 → 再判断 → 再叙事 → 再设计 → 写 PPTD → 渲染看图 → 质检 → 导出**。PPTD 是 YAML 中间格式（`deck.pptd` + 每页一个 `pages/*.page`），完整规格在插件包根目录 `docs/pptd-spec.md`（相对本技能目录为 `../../docs/pptd-spec.md`）；写不确定的字段先查规格，别凭印象猜。

## 五条硬原则

1. **证据先于设计。** 涉及真人、公司、事件、数据、版本时，先建 `research.md` + `claims.csv`，写出一句话主张；没核实的数字不上页，没出处的引语不加引号。没有来源就标「待核」，不许编。
2. **一页一个判断。** 页标题写结论，不写栏目名；正文只放支撑这个结论的证据。两页讲同一件事就合并或删。
3. **视觉从题材长出来。** 先用三个结构不同的方向做「封面 + 最难的一页」真稿让用户选，再批量做。风格库是机制参考，不是皮肤；最显眼的那一处必须是这个题材独有的。
4. **成品要能改。** 文字是真文字、形状是真形状、图表是原生图表；不把整页文字烤进图片，不用截图冒充可编辑内容。
5. **质量是量出来的，改动有边界。** 对比度、字重、字号、溢出、版式节奏逐项过线；每轮逐张看渲染图，只改最伤的三处；大改前留档，改完证明只改了约定的页。

## 一、工具（十二个 `ppt_*`，全部由插件注册）

参数里的 `dir` 是工程目录（相对会话工作目录）。做 PPT 一律走工具，不要自己写脚本调库。

| 工具 | 用途 | 关键返回 |
|---|---|---|
| `ppt_themes` | 列出内置设计系统（含本插件的 `editorial` 族） | `themes[]`，`executable: true` 可直接写入主题表 |
| `ppt_create` | 新建工程 | `manifest.revision`（=0，之后写操作的基准） |
| `ppt_edit` | 批量原子编辑（任一失败整批不落盘） | `revision`、`warnings` |
| `ppt_undo` / `ppt_redo` | 撤销 / 重做 | `revision` |
| `ppt_svg` | SVG 页面轨：写 SVG 源并挂页，或立即编译早检 | `put` 返回 `ref`、`revision`；`compile` 返回 `compiled` |
| `ppt_render` | 构建最终 pptx 并光栅化成每页 PNG | `images[].absolutePath` |
| `ppt_check` | 规则质检（`ai: true` 追加 AI 视觉建议） | `pass`、`issues[]` |
| `ppt_export` | 导出 `.pptx`，可同时出 PDF（质检门禁 + 字体嵌入 + 回读校验） | `path`、`pdf`、`sha256` |
| `ppt_import` | 把既有 `.pptx` 全量逆向成 PPTD 工程 | `dir`、`report` |
| `ppt_patch` | 对 `.pptx` 做外科手术式轻改（改字 / 换图 / 调页序） | `path`、`lostParts` |
| `ppt_open` | 在右侧栏「Pre-PPT 工作台」打开工程，用户可直接看、点、改 | `requested` |

**乐观锁**：`ppt_edit`、`ppt_undo`、`ppt_redo`、每次 `ppt_svg action: put` 都必须带 `baseRevision`，值取**上一次写操作返回的 `revision`**（`ppt_create` 之后是 0）。成功变更后 `manifest.revision` 递增；用返回值，不要从历史推算。返回 409 说明工程在你之后被改过（多半是用户在工作台里动了手），409 的 `error.detail.expected` 就是当前修订号；先弄清对方改了什么再改，不要盲目重试。

## 二、工作流（九步；每步有产物）

| # | 步骤 | 做什么 | 产物 |
|---|---|---|---|
| 0 | **分诊** | 新建 / 改已有 / 旧稿导入；stakes、场景、语言分工；涉及真人真事先核实 | 三句话判断 |
| 1 | **Brief** | ≤3 问：谁看、在哪看、讲多久；密度；**展示语言 vs 讲述语言**；硬约束 | `brief.md` |
| 2 | **Preflight** | 研究档案、信源审计、证据分级、反方、引语库；主张进台账 | `research.md` + `claims.csv` |
| 3 | **Story** | 一句话主张 → 叙事弧 → 逐页角色/观众看到什么/讲者补什么/分钟；定底色节奏 | `story.md` |
| 4 | **Direction** | 三个结构不同的方向，各做 2 页真稿（封面 + 最难页），摆出来，**停** | 两页工程 + `direction-approved.md` |
| 5 | **Build** | `ppt_create` → 主题 token → 逐页 PPTD → SVG 页（如需）→ 备注 | `deck.pptd` + `pages/` |
| 6 | **Render & Look** | `ppt_render` 出真实成品图 → 逐张看 → 修最伤三处 → 重渲；≥2 轮 | `render/*.png` + `polish-log.md` |
| 7 | **Check** | `ppt_check` 规则质检 + 去 AI 味文案复测 + 对比度/字号/溢出 | `qa` 报告 |
| 8 | **Rehearse & Export** | 演讲者视图/扩展屏/计时/备份 PDF；`ppt_export` | `.pptx` + `.pdf` + `rehearsal.md` |

### Step 0 · 分诊

- **新建**：走完整流程。
- **改已有 deck**：先说清「只改几处」还是「重新设计」；只改字/图/页序走 `ppt_patch`，大改走 `ppt_import`。改前留档原文件。
- **旧稿转换**：先读原稿内容与结构，再决定轻改还是重做；不追求逐页还原。
- **必须交付 `.pptx`**：本插件原生输出可编辑 PPTX；不要走 HTML/截图路线。
- **涉及真人、公司、事件、版本、数据**：先联网核实；写进 `research.md`，不确定的标「待核」。

### Step 1 · Brief（挑 ≤3 个问题）

1. 谁看、在哪看？（线下投屏 10m / 会议室 / 手机转发 / 打印）→ 决定字号、密度、画布
2. 讲多久？要逐字稿还是提词卡？（15 分钟≈10 页，30 分钟≈20 页）
3. **语言怎么分工？** 页面用哪种语言、备注/讲稿用哪种语言、有没有既定译稿必须逐字使用。
4. 密度：低密度·演讲主导（一页一个想法，≤3 条）还是高密度·阅读主导（4–6 个模块）。混合时选更接近的一档。
5. 品牌/参考/素材/硬约束（必须保留的数字、不能出现的内容、模板要求）。

一次性列清让用户批量回答；不回就按假设往下做，并写进 `brief.md` 的「假设」区。

### Step 2 · Preflight（本技能的核心差异）

读 `reference/pre-ppt/preflight.md`。最低产物：

- **一句话主张**：观众带走的那句判断，不是主题词。
- **时间线 / 事实表**：发生了什么，哪些已证实，哪些只是报道。
- **信源审计**：首发 vs 跟进、新闻 vs 社论、原始文件 vs 二手转述；谁在说、何时改口。
- **证据分级**：A 已证实 / B 有争议 / C 未证实 / D 已被证伪。页面只把 A 当事实；B 带限定词；C/D 只作为「被讨论的说法」。
- **反方与四个追问**：如果结论相反，最有力的证据是什么？
- **引语库**：原文、出处、日期；英文引语保留原文，不从中文倒翻。
- **台账 `claims.csv`**：每个上屏的数字/引语一行，含 `id, claim, source_url, grade, status, page`。

> **Gate：没有台账，不许开工做页。** 用户说「先准备资料，不要开始 slide」时，停在第 2 步，交付档案与可选主线。

### Step 3 · Story

读 `reference/pre-ppt/story.md`。每页先答：

1. 叙事角色：hook / context / evidence / core / shift / takeaway。
2. 观众距离：停下来、靠近看、往后退、转身？
3. 视觉温度：冷（数据/结构）/ 温（故事/人）/ 热（冲突/引语）？
4. 容量：塞得下吗？塞不下拆页，不缩字。
5. **视觉母题**：这个内容独有、别的题材不会有的元素是什么？

底色节奏：`base / alt / inv / hot`；**不连续 2 页同底色**；8 页以上至少 1 个 `inv` + 1 个 `hot`；`hot` 整页 ≤2；每 3–4 页一个 hero。总分钟 ≤ 时长的 90%。

### Step 4 · Direction（三方向门）

读 `reference/pre-ppt/direction.md` 与 `reference/design_system/editorial/`。

1. 写 6 张方向卡（最佳设计师 ×2 / 现实参照 ×2 / 随机轮盘 ×2），挑最强且彼此最不同的 3 个。
2. 三个方向**结构必须不同**：版式组织、信息顺序、主角素材至少一项不同；只换色换字是同一方向的三张皮。
3. 每个方向只做 2 页真稿：封面 + 本份内容里**最难**的一页；各渲 1 轮、修最伤三处；摆出来，停。
4. 用户选定（可混合）→ 写 `direction-approved.md`（含原话）→ 这 2 页定为 grammar，再批量做其余页。

没有用户可问的无人值守场景，也要在交付里列出三个方向与选择理由，不要默默选一个。

### Step 5 · Build

```text
ppt_create(dir, title, designSystem="editorial", theme="museum-paper")
→ 返回 revision 0
ppt_edit(baseRevision=0, ops=[...])
```

- **优先用主题 token**：`$title`、`$body`、`$ink`、`$primary` 等；全篇改色只改 `deck.theme`。
- **母版/版式**：页眉墨线、kicker、页脚来源写进 `deck.masters` / `layoutRef`，不要每页复制。
- **页数与密度**：高密度 4–6 模块；超过 6 个拆页。
- **备注**：讲稿写进页的 `notes`，不写进页面正文。
- **视频不进主 PPT**：现场播放用外部播放器/PowerPoint 插入媒体前先确认体积与兼容性；默认不嵌。
- 先做 3–5 页代表页，`ppt_render` 看图，方向对了再铺开。

#### 默认设计系统（本插件新增）

| 族 / 主题 | 适合 | 一句话 |
|---|---|---|
| `editorial` / **`museum-paper`** | 课堂 pre、案例分析、研究报告、深度分享 | 博物馆档案纸 + 深墨 + 深朱砂 + 全衬线中文 |
| `editorial` / `obsidian-gold` | 发布会、夜场、影院级投屏 | 曜石黑 + 暖象牙 + 古金 |
| `editorial` / `bordeaux-paper` | 6–10 页强主张短片 | 暗酒红 + 暖白 + 古金 |

没有明确理由时用 `museum-paper`；需要强戏剧性时选另两套，但不要把长报告做成满屏酒红。其余 30 套上游设计系统仍可用，`ppt_themes` 可查；它们只作为备选，不作为默认。

### Step 6 · Render & Look（不能省）

`ppt_render` 返回的是**最终 pptx 的真实光栅化结果**，不是示意图。对每个 `absolutePath` 调 `read_image` 逐页看：

- 首屏三秒：没看过的人，三秒内看得出这是什么、给谁的吗？
- 主角：该有图的页有图吗？数据成了画面吗？
- 每一屏的事件：有没有一个让人停一下的东西？还是「小标题 + 三张卡」重复？
- 层级：眯眼看，最先跳出来的是不是最重要的？
- 手艺：对齐、间距、孤字、难看的断行、溢出、裂图、和周围不是一套的元素。
- 节奏：连续几页是不是同一种排法？
- 摘一件：去掉哪样东西，这一屏反而更好？

每轮写**最伤的三处**进 `polish-log.md`，只改这三处，重渲。≥2 轮，通常 3–5 轮；第 5 轮还在大改，停下检查方向或结构。可疑处 `dpi: 288` 放大看。

### Step 7 · Check（量化 + 文案）

```text
ppt_check(dir, ai=true)     # 溢出/出界/重叠/对比度/结构/缺字体
```

- **blocker**（溢出/出界/结构损坏）必须修，否则不能导出。
- **warning** 逐条过目；有意的叠放确认即可。
- `ai: true` 只给建议，不阻断；模型不支持图像时按返回的 PNG 路径自己 `read_image`。
- **去 AI 味**：按 `reference/pre-ppt/copy.md` 逐页通读，A 级模式清零；不要只改检测器报的几句。
- **量化线**（作者项目实测）：AA 失败 0；最低对比度 ≥7:1；平均 ≥11:1；字重 <600 的可见文字 0；正文 <24px 0；溢出 0；连续同底色 0；`hot` ≤2。
- `ppt_check` 只检部分页（带 `pages`）不能放行整份导出。

### Step 8 · Rehearse & Export

- 用 PowerPoint 演讲者视图：当前/下一页、备注、计时；扩展屏设为「扩展」而不是镜像。
- 关通知/勿扰；提前插好 HDMI/扩展坞；声音输出确认。
- 备份：导出 PDF；断网也能开；把 `.pptx` 与字体/媒体放同一文件夹。
- `ppt_export` 先比对质检指纹；质检后工程有任何改动会判过期，重跑 `ppt_check`。导出会嵌入字体、回读校验、返回 SHA-256。
- 需要 PDF 时传 `pdf`；交付时给可点击的绝对路径，并说明哪些是占位/未验证。

## 三、审美系统（作者偏好）

完整版见 `reference/pre-ppt/taste.md`；这里是最常用的硬规则。

**纸墨，不刺眼。** 浅色画布 `#EEE9DF` / 卡片 `#F7F4ED` / 墨 `#110E0B` / 朱砂 `#7A1306` / 古金 `#663C02`。深色画布 `#131210` + 象牙 `#F5F1E8` + 金 `#EBB956`。高光页暗酒红 `#23100E`。不用纯白、纯黑、满屏亮红、紫/青渐变。

**全衬线中文，够粗。** 标题 900、正文 700；中文正文不用 300/400。字号（1920×1080）：封面 88–104、页标题 44–52、正文 24–26、标签 18–20。一页最多 3 个字号档位 + 1 个巨字。

**报刊秩序。** 页眉 2.5pt 墨线；左 kicker（朱砂）、右 section tag（不是页码）；版心 104px；底部安全线 1040px。卡片 2px 墨框 + 6px 偏移硬阴影；不要圆角卡片墙。

**配图要真。** 真照片/截图/官方素材优先；满屏图用「图片 + 从背景色不透明到透明的多层渐变覆盖」，文字区不透明；不拉伸、不装饰边框、不编来源。图注写谁、在哪、什么授权。

**动效克制。** 转场 morph 800–1200ms；每页最多一个主动画 + 一个氛围；不要每页飞入、闪烁、满屏粒子。

**文案像人。** 标题写结论；正文短句、具体名词、数字有出处；不用「不是…而是」「结论：」「——」、装饰引号、排比三连、首先其次最后。详见 `reference/pre-ppt/copy.md`。

## 四、一次写对的要点

这些是最常让页面「写了却不显示」或被质检拦下的地方：

- **文本样式写在 `content` 里**：`content: {text, fontSize, color, bold, fontFamily, align, lineHeight, letterSpacing, padding, outline, shadow}`；元素顶层只放 `elementId`、`elementType`、`bounds`、`rotation`、`opacity` 等几何属性。
- **文本框高度给足**：单行高度约为 `fontSize × 1.3`，再留几像素；多行按行数乘。框太矮会报溢出 blocker。大字号标题尤其要留够。
- **形状不能内嵌文字**：带字的色块 = 一个 `shape` + 一个叠在上面的 `text`。
- **填充写成对象**：`fill: {type: "solid", color: "#D0021B"}`；渐变要 ≥2 个停靠点。写成字符串会被拒。
- **自定义形状**：`shapeName: "custom"` 必须同时给 `viewBox` 与 `path`，且 `viewBox` 宽高比等于 `bounds` 宽高比。
- **出血效果**：形状超出画布会被判出界。用 `custom` 路径把形状直接画成裁切后的轮廓，`bounds` 保持在画布内。
- **线条**：`line` 必须给 `viewBox` 与 `points`（至少两点）；粗斜线用细长的 `custom` 平行四边形更可控。
- **横向条形图**：`yAxis.type: "category"`；系列的 `encode.x` 指向数值列、`encode.y` 指向类目列。每类目一色：每个类目建一个系列、同设 `stack: "value"`，其他系列格子留 `null`；关图例 `legend.show: false`，标数值 `dataLabels.show: true`。
- **图表填充与逐点标签**：柱/面积/饼的系列填充可写图案；饼图 `dataLabels.points` 能给单个切片换位置、字号与颜色。图表的绘图区位置写 `plotLayout`。
- **散点/气泡/雷达/K 线**：散点、气泡每个系列各有 `encode.x`、`encode.y`（气泡加 `size`）；雷达用 `encode.category`，`areaColor: false` 只画轮廓；K 线用 `type: candlestick`，`encode: {x, open?, high, low, close}`。这四类只能与同类系列同图。
- **表格**：`rows` 是二维数组；`columnWidths`、`rowHeights` 是比例且各自加起来为 1；`rowHeights` 项数等于行数。只要底部细横线：`border: [null, null, {style: solid, width: 1, color: "#C4BCAB"}, null]`。表格不能旋转。
- **图片**：先保存到工程内 `media/`，再用相对路径；保持原始宽高比，**严禁拉伸**；不放与结论无关的凑数图。
- **组合 `group`**：同一路径的元素导出后在 PowerPoint 里是一个组合；可嵌套，外层在前。
- **文本内边距 `content.padding`**：`[上, 右, 下, 左]`（px）；需要文字与色块/线条严格对齐时设 `[0,0,0,0]`，再用 `bounds` 精确定位。
- **字间距 / 分散对齐**：`content.letterSpacing`（pt，可负）、`align: "distributed"`。
- **形状调整值 `adjustments`**：控制圆角、箭杆、弧形起止、星形内径；参数顺序见 `reference/shapes.md`。
- **渐变描边/图案填充/文字渐变**：`border.gradient`、`fill: {type: "pattern", preset, foreground, background}`、`content.gradient`、`content.outline`、`content.shadow`；可写 `#RRGGBBAA`。

## 五、SVG 页面轨

整页视觉复杂到 PPTD 元素难以表达时（精细渐变、自由曲线、多层叠加的封面/章节页），把这一页画成 SVG：

1. 先用 `ppt_edit` 建一页 `pageType: svg`、`svgSource.ref` 指向源文件的空页。
2. `ppt_svg action: put` 带最新 `baseRevision`，把 SVG 写到 `media/svg/<名称>.svg`；要挂页就同时传 `page`。
3. `ppt_svg action: compile` 立即编译早检。

SVG 画布用 deck 尺寸（同比例 `viewBox`），字体用 deck 声明过的字体。导出时整页编译成 DrawingML 原生形状，文字和形状仍可选中、可编辑。SVG 页不支持元素级 `update_element`，改就改源后重新 `put`。首次报 `SvgCompilerMissing` 时，按报错绝对路径运行 `node <插件包根目录>/scripts/prepare-vendor-env.mjs`（Python 3.10+，约 50MB）。

## 六、改已有 PPT

- **只改几个字、换张图、调页序**：`ppt_patch`。以原文件为基础另存，未编辑部分原样沿用，SmartArt/嵌入表格等库不建模的部件原样保留。看 `lostParts`，不为 0 要告诉用户。
- **要大改或重新设计**：`ppt_import` 全量逆向成 PPTD，改完再 `ppt_export`。先读 `import.report.yml`：`dropped` 是没能转换、原位放了占位的对象；`degraded` 是转换有损失的属性。如实告诉用户。导出以原文件为骨架：没改的页原样沿用；改过的页按 PPTD 重建。
- **复刻图片/PDF**：尽量 1:1；看不清处放大；照片/头像裁出来存 `media/` 作为图片插入。

**改动安全**（详见 `reference/pre-ppt/change-control.md`）：

1. 改前留档：原文件复制到 `.archive/<日期>/`，或 git commit。
2. 写范围合同：改哪些页/哪些元素，**明确不改什么**（页范围、正文/备注、配色/版式）。
3. 改完出证据：渲染截图对照；用 `ppt_check` 的页级结果确认范围外没有变化；用户说只改第二幕讲稿，就只改对应页的 `notes`，正文一字不动。
4. 「保留 A，回滚 B」：先回滚到用户指定的版本，再只重新应用 A，逐页核对；不要凭记忆重写。

## 七、字体嵌入

导出时自动把实际用到的字体嵌入 `.pptx`。`deck.pptd` 的 `export.fontEmbed` 三档：`subset`（默认，只嵌用到的字符）、`full`（整字体嵌入）、`off`。字体文件放工程 `assets/fonts/`。

嵌入受字体许可约束：禁止嵌入的字体会被跳过并警告，`ppt_check` 会提前列出每款字体的判定和替代建议。内置设计系统推荐 `Noto Serif SC`（回退 Source Han Serif SC / Songti SC / SimSun）；没装字体时先把字体文件放进 `assets/fonts/`，或改用系统已有宋体，并在交付时说明回退。

## 八、动画与备注

默认不加；用户要求或现场演示时再加，动画用来安排信息出现顺序。页面转场由 `export.transition` 控制（默认 `morph`，2 秒：相邻页保留同名元素时做位移缩放）；`export.transitionMs` 调时长；快节奏 300–500ms，沉稳 800–1500ms。演讲备注写页的 `notes` 字段，按需添加；不要写进页面正文。

## 九、Python 逃生舱

`scripts/` 下的 `pptd_to_pptx.py`、`pptd_to_png.py`、`check_fonts.py` 只用于引擎拒收的破损文件，或工具确实覆盖不了的边角场景。常规创建、编辑、导出不要走这条路。依赖 `PyYAML`、`Pillow`、`python-pptx`。

## 十、不做什么

- 不把整页文字做成图片；不把截图冒充可编辑内容。
- 不编造数据、引语、评价、logo 墙。
- 不把讲稿/操作提示/页码/版本号写进页面。
- 不在用户没要求时重写他已有的讲稿；既定译稿逐字采用。
- 不为了塞内容缩字号；放不下就拆页。
- 不交付只有「好看」而没有证据链的 deck。
