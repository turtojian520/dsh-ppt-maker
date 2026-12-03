<p align="center"><strong>中文</strong> · <a href="README_en.md">English</a></p>

<div align="center">
<h1><img src="icon.svg" width="88" alt="Pre-PPT"><br>Pre-PPT · DSH</h1>

  <p><strong>先有证据，再有页面。</strong> DeepSeek Harness 的 PPTX 插件：保留 PPT Maker 的完整可编辑 PPTX 引擎，换上作者的证据方法、审美系统与改动纪律。</p>
  <p>成品是本地构建的 .pptx，每个字、每个形状、每张图表都能在 PowerPoint 里直接改。</p>

  <p>
    <a href="https://github.com/deepseek-ai/dsh"><img src="https://img.shields.io/badge/DSH-DeepSeek%20Harness-4D6BFE" alt="DSH"></a>
    <img src="https://img.shields.io/badge/version-1.0.0-7A1306" alt="Version">
    <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-1C1813" alt="License"></a>
    <a href="https://github.com/OMSociety/dsh-ppt-maker"><img src="https://img.shields.io/badge/fork%20of-dsh--ppt--maker-663C02" alt="Fork"></a>
  </p>

<a href="#这是什么">这是什么</a> • <a href="#和-ppt-maker-的关系">和 PPT Maker 的关系</a> • <a href="#快速开始">快速开始</a> • <a href="#作者的设计系统">设计系统</a> • <a href="#工作流">工作流</a> • <a href="#模型工具">模型工具</a> • <a href="#开发">开发</a> • <a href="#致谢与许可">致谢与许可</a>
</div>

## 这是什么

**Pre-PPT** 是 [DSH PPT Maker](https://github.com/OMSociety/dsh-ppt-maker) 的一个定制分支：**PPTX 引擎原样保留，内容方法与 taste 全部换成作者的标准。**

同方法另有一个 **HTML 演示**版本：[turtojian520/pre-ppt](https://github.com/turtojian520/pre-ppt)（在线示例：https://turtojian520.github.io/pre-ppt/examples/critical-thinking-demo/）。本仓库是它的 **PPTX 移植版**。

它把「做 PPT」拆成两段：

1. **Pre** —— 事实核验、信源审计、证据分级、一句话主张、叙事弧、三方向门。没有 `research.md` + `claims.csv`，不开工做页。
2. **PPT** —— 用十二个 `ppt_*` 工具写 PPTD 工程，渲出最终 .pptx 的真实图片来自查，跑规则质检与去 AI 味复测，最后导出可编辑 .pptx / PDF。

引擎仍是上游那套：PPTD（`deck.pptd` + `pages/*.page`）、原生图表/表格、177 个预设形状、SVG 页编译成原生形状、导入既有 .pptx、外科手术式 `ppt_patch`、字体嵌入、质检门禁、回读校验、右侧栏工作台。

## 和 PPT Maker 的关系

| | 上游 `dsh-ppt-maker` | 本分支 `Pre-PPT` |
|---|---|---|
| PPTX 引擎 | 完整 | **完整保留**（十二个 `ppt_*` 工具、PPTD、图表、SVG、导入、字体、导出） |
| 技能主轴 | 以「做页 + 审稿」为主 | **证据先于设计**：Preflight 研究档案、证据分级、主张台账、反方与四问 |
| 审美默认 | 30 套通用设计系统，不设默认 | **作者的三套**：`editorial/museum-paper`（默认）、`obsidian-gold`、`bordeaux-paper` |
| 文案 | 语言要具体 | **去 AI 味硬规则**：翻案腔、提示冒号、破折号、装饰引号、同构三连清零 |
| 验收 | 规则质检 + 看图 | 规则质检 + 量化线（对比度/字重/字号/节奏）+ **每轮只改最伤三处** |
| 改动 | 乐观锁 + 历史 | 追加**范围合同 / 留档 / 回滚 / 只改约定页**的纪律 |
| 交付 | PPTX/PDF | 加**彩排与备份**：演讲者视图、扩展屏、断网、PDF 备份 |

> 本分支是 fork，不是上游的下一版。上游的 30 套设计系统仍可用，只是不再作为默认；本分支新增 `editorial` 族。

## 快速开始

本分支尚未发布 npm，推荐用 **GitHub 分支**或**本地目录**安装。先停掉正在运行的 DSH。

**方式 A：GitHub 分支**

```bash
# 本 fork 的默认分支已切到 pre-ppt-dsh
dsh plugin --profile <profile> add "github:turtojian520/dsh-ppt-maker"
# 或显式指定分支
dsh plugin --profile <profile> add "github:turtojian520/dsh-ppt-maker#pre-ppt-dsh"
```

**方式 B：本地目录**

```bash
git clone -b pre-ppt-dsh https://github.com/turtojian520/dsh-ppt-maker.git
dsh plugin --profile <profile> add "/绝对路径/dsh-ppt-maker"
```

装好后**刷新浏览器页面**，右侧栏才会出现「Pre-PPT」工作台（界面是页面加载时取的，只重启宿主不够）。

1. 在对话里说「帮我做一份关于某某的 PPT」，或把现有 .pptx 交给模型说明怎么改。
2. 模型新建/导入工程后，右侧栏自动打开工作台；你可以双击改字、拖页序、换图。
3. 模型每轮用 `ppt_render` 渲真实成品图自查；你改的地方它下一步会读到。
4. 导出走 `ppt_export`（质检门禁 + 字体嵌入 + 回读校验）；工作台里也能点「导出 .pptx」。

> **依赖**：渲染/质检用的 `@deepseek-ai/libreoffice-kit` 随插件安装（约 183MB/平台）。只有 SVG 页需要 Python 3.10+：首次运行 `node scripts/prepare-vendor-env.mjs`（插件包根目录）建虚拟环境。pip 默认清华源，可用 `PIP_INDEX` 换源、`PYTHON` 指定解释器。
>
> **平台**：Windows / macOS（x64/arm64）原生渲染；Linux 用 WASM 引擎。

## 作者的设计系统

三套都在 `skills/ppt-maker/reference/design_system/editorial/`，带 `theme.yml`（可直接写进 `deck.theme`）与 `design.md`（版式/字体/密度/禁令）。

### `museum-paper` · 默认

博物馆档案纸 + 深浓墨 + 深朱砂 + 古金；全衬线中文，标题 900、正文 700；报刊 masthead、12 栏、24px 正文底线。

| 角色 | 色值 |
|---|---|
| 纸面 / 卡片 / 次级纸 | `#EEE9DF` / `#F7F4ED` / `#E4DFD4` |
| 墨 / 次要 / 线 | `#110E0B` / `#1F1A14` / `#1C1813` |
| 朱砂 / 古金 | `#7A1306` / `#663C02` |
| 深色页 | `#131210` + `#F5F1E8` + `#EBB956` |

适合：课堂 pre、案例分析、研究报告、深度分享。

### `obsidian-gold`

曜石黑 + 暖象牙 + 古金；发布会、夜场、影院级投屏。深底正文不用细体，金色只做小面积。

### `bordeaux-paper`

暗酒红 + 暖白 + 古金；6–10 页的强主张短片。超过 10 页改用 `museum-paper`，只把 1–2 页做成酒红高光。

调用方式：

```text
ppt_create(dir, title, designSystem="editorial", theme="museum-paper")
```

不指定时，`ppt_create` 默认写入 `editorial` / `museum-paper`；只指定 family 时保持上游行为（不写主题表），由你选主题。

## 工作流

```text
0 分诊 → 1 Brief → 2 Preflight → 3 Story → 4 三方向门 → 5 Build(PPTD)
→ 6 ppt_render 逐张看 → 改最伤三处 → 7 ppt_check + 去 AI 味 → 8 彩排/导出
```

**Gate（文件不在 = 环节没做）**：`brief.md`、`research.md`、`claims.csv`、`story.md`、`direction-approved.md`、`polish-log.md`、`rehearsal.md`。详见技能内 `reference/pre-ppt/`。

**量化线**（作者项目实测）：AA 失败 0；最低对比度 ≥7:1；平均 ≥11:1；字重 <600 的可见文字 0；正文 <24px 0；溢出 0；连续同底色 0；`hot` ≤2；去 AI 味 A 级 0。

## 模型工具

| 工具 | 作用 |
|---|---|
| `ppt_themes` | 列出内置设计系统（含 `editorial` 族） |
| `ppt_create` | 新建工程，写入主题表 |
| `ppt_edit` | 批量原子编辑（乐观锁 `baseRevision`） |
| `ppt_undo` / `ppt_redo` | 撤销 / 重做 |
| `ppt_svg` | 写 SVG 页源 / 编译早检 |
| `ppt_render` | 构建最终 pptx 并渲每页 PNG |
| `ppt_check` | 规则质检（溢出/出界/重叠/对比度/结构/缺字体） |
| `ppt_export` | 导出 .pptx / PDF（质检门禁 + 字体嵌入 + 回读校验） |
| `ppt_import` | 既有 .pptx 全量逆向成 PPTD |
| `ppt_patch` | .pptx 轻改（改字/换图/调页序） |
| `ppt_open` | 在右侧栏工作台打开工程 |

完整参数、乐观锁、PPTD 字段、图表/表格/SVG 的写法，见插件内 [`skills/ppt-maker/SKILL.md`](skills/ppt-maker/SKILL.md) 与 [`docs/pptd-spec.md`](docs/pptd-spec.md)。

## 开发

```bash
npm ci --cache /tmp/npm-cache-preppt   # 或 npm install
npm run typecheck
npm run build                          # 改 src/ 或 client/ 后必跑，并提交 lib/
npm run check:mounts
npm run check:pack
NODE_OPTIONS=--max-old-space-size=12288 npx vitest run --no-file-parallelism
```

目录：`src/` 宿主（技能注册 + 12 工具）、`client/` 右侧栏工作台、`plugin/` 路由与装载壳、`skills/ppt-maker/` 技能与设计系统、`docs/pptd-spec.md` 格式契约、`lib/` 构建产物（入库）。

> 构建产物必须随源码一起提交：`dsh plugin add` 只安装不构建。

## 致谢与许可

- 引擎与工作台来自 **[OMSociety/dsh-ppt-maker](https://github.com/OMSociety/dsh-ppt-maker)**（MIT）。本分支保留其 MIT 许可与版权声明，新增内容同样以 MIT 发布。
- 设计方法参考了作者此前的 `html-deck-studio` 与《黄仁勋 11 天辞职与复职》课堂项目；具体来源与边界见 [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) 与技能内 `reference/pre-ppt/`。
- 字体：设计系统推荐 `Noto Serif SC`（SIL OFL）；未安装时回退 Source Han Serif SC / Songti SC / SimSun，导出前请确认字体许可与嵌入策略。
- 上游的问题与建议请提交到 [OMSociety/dsh-ppt-maker](https://github.com/OMSociety/dsh-ppt-maker/issues)；本分支的改动请提交到 [本仓库](https://github.com/turtojian520/dsh-ppt-maker/issues)。
