# Frontend Craft

[English](README.md) · [中文](README.zh-CN.md)

![Frontend Craft — 冰淇淋色系的像素工作台。](docs/visuals/banner-canon.svg)

Frontend Craft（FC）是 Faye & Cove 为前端界面与代码渲染视觉作品维护的设计工程方法集合。一个 skill 入口按任务加载具体方法，覆盖理解需求、确定方向、构建、演进、修复、设计记录，以及真实界面的视觉验证。

它面向正在构建或维护真实产品界面的人——应用、页面、组件、流程，以及产品产出的视觉作品——也包括只想要一次懂设计的改动、而非整体重做的人。它可以复用经过实践的设计单元，也不需要先生成概念图才能开始。

它追求的是好看、可用的首个结果，解决根因且不丢失已认可成果的修改，以及随着相关经验积累，减少用户重复纠正的需要。这些是设计目标，不是经过测量的改进声明。

英文版是权威版本。本[中文版](README.zh-CN.md)以中文维护同一套能力、命令、边界与权利。

## 它能做什么

- **承担整体体验。** 将构图、操作预期、连续使用与设计材料共同落实；普通可逆设计决定由代理承担，无需用户先列出组件和素材清单。
- **使用正向制作知识。** 选择参照与有条件的制作方法，或复用带实际实现、材料、条件和证据的 [style slots](references/style-slots.md)、[材料生产](references/material-production.md)。Slot 可以覆盖完整体验或一个具体手法，不要求产品建立 theme engine。
- **基于真实内容构建。** 依据产品真实的内容与意图，创建页面、组件、应用外壳或流程，而不是占位数据或流行的脚手架。
- **按参考实现。** 依据截图、设计稿、Figma 导出或明确的视觉目标实现，同时保持应用的真实行为。
- **演进已有产品。** 新增能力或容纳增长，同时不破坏未受影响的承诺与用户成果。
- **修复具体缺陷。** 沿着操作、请求、存储事实与重新打开的视图，把一个失效的界面承诺追踪到真正的归属方。
- **依据反馈修改。** 诊断“能用但很困惑”“太空了”“修一下间距，保留美术”背后的原因，并保留已被认可的部分。追踪同一种被否定处理的相关实例，分别判断修复要覆盖多广、构图需要改多深。
- **仅评审。** 检查源码与渲染行为，报告可定位的发现，不做任何改动。

方法只在影响当前任务时加载，因此一个清晰的小修复就保持为小修复。

依据内容与体验选择排版、代码原生图形、摄影或其他媒介；代码绘制无需等到素材搜索失败才使用。明确参考与必需品牌素材继续约束对应范围。在任务与宿主的实际权限内制作所需材料。ImageGen 是可选手段，已有授权无需增加逐素材二次批准；明确限制、新费用、私人数据外发和工具自身要求继续有效。材料需要在真实布局与工作状态中检查。

[参考来源与制作方法](references/reference-sources.md)把问题连接到具体动作、实例与限制。UI UX Pro Max 的部分知识已选择性吸收，无需再安装它。Soundings 或已连接的参考图库可以按需辅助具体调查，均非开工前提；本包不附带外部完整语料或私人图库。

### 可以继续使用的参考与材料

[材料生产](references/material-production.md)把具体素材 brief、宿主已安装的生产工具、实际产物检查、字体覆盖与原物→衍生物接续连起来。[参考制作路线](references/reference-sources.md)补充空间／时间编排及可检查的源码来源；引用存在不代表每项技法都已本地实践。

离线 [catalog helper](references/catalog-operations.md)提供 `query`、`show`、`resolve`、`register`、`validate` 和 `gallery`。它保存准确的参考／材料版本、项目采用关系和不可变捕获。Styles / Palette / Elements combinations 是相互关联记录的角色；下载、采用与限定范围的反馈各自保留含义。项目画廊包含本项目参考及必要依赖，不摊开整个共享材料库；无需账号，也不自动上传。

生成的 **Reference desk／参考工作台**把准确的材料／结果／历史版本连接成可浏览路径，支持并排查看、真实下载、搜索和角色筛选。详情与比较可刷新接续，浏览器 Back／Escape 返回实际起点；中英 UI 不改写记录原文。窄屏优先展示预览，项目采用详情仍可用键盘展开。

可选[字体助手](scripts/fc_fonts.py)检查本地字体元数据、轴和字符覆盖，并从显式 UTF-8 文字输入生成 WOFF2 与加工 manifest。原文件保留，已有产物拒绝覆盖；需要可选的 [fontTools 环境](requirements-fonts.txt)。实际 OFL 中文[字体样张](examples/materials/README.md)和[合成 catalog 操作示例](examples/catalog/README.md)用于检查这些路线，属于技术材料。

可以从 [Reference desk 项目记录](examples/reference-desk/README.md)开始：它连接工具自身的真实源码、捕获状态、实际配色、已实践的交互关系和一次已观察到的项目采用。在仓库根目录生成本地画廊：

```bash
python3 scripts/fc_catalog.py gallery \
  --catalog examples/reference-desk/catalog.json \
  --root fc-reference-desk:package=. \
  --out examples/reference-desk/gallery
```

项目说明包含本地浏览和可重复的浏览器检查。截图里的示范记录是合成数据；工具运行、捕获和源码是真实的。

[完整开发规格](docs/specs/2026-10-08-visual-library-and-project-gallery.md)继续保留 repertoire、showcase 和自然调用目标。本阶段先实现 capabilities；新 showcase、被接受的视觉 slots、真实跨宿主接续与自然 agent 使用效果，不由这些工具的完成自动成立。

## 安装

本仓库既是权威源，也是可安装的技能包：仓库根目录就是技能目录。安装读取的是已发布的仓库修订。核心技能无需 Python，也无需 Cloudflare；下方可选助手才使用 Python。

让 Codex 从以下地址安装该技能：

```text
https://github.com/IndelibleVivi/frontend-craft
```

或使用 Codex 内置的技能安装器：

```bash
python3 "${CODEX_HOME:-$HOME/.codex}/skills/.system/skill-installer/scripts/install-skill-from-github.py" \
  --repo IndelibleVivi/frontend-craft \
  --path . \
  --name frontend-craft
```

如果目标位置已存在 `frontend-craft` 目录，安装器会刻意停止，不会覆盖或升级已安装的副本，该脚本也没有升级命令。更新时应先保留本地改动、查阅新修订，再让 Codex 更新已安装的副本；直接重跑上面的命令会因为目标已存在而停止。安装后，请新开一个 Codex 任务，或重新加载技能发现，然后才评估技能是否被激活。

## 使用

一句自然请求就够了——无需说出方法名。一个具体的示例提示词（笔记编辑器及其细节均为示意）：

```text
用 $frontend-craft 为这个笔记编辑器的工具栏加上必要的行内帮助，在窄屏上无需悬停
即可见。保留现有的笔记文本、控件与美术，沿用当前技术栈。验证编辑、保存与重新打开
笔记，验证键盘焦点，并覆盖宽屏与窄屏两个视口。在本任务已有权限内选择所需材料。
```

其他请求会自行路由：“能用但很困惑——请修复这些控件并保留美术”“帮我从这些内容里选一个方向”“只评审这个页面，不要改动”。

以上是 FC 能处理的一类提示词示例，不是该技能已产出的结果。预期得到的是完整的、被请求的界面，而不是外壳、静态稿或无效控件；交付应提供与改动相称的渲染证据。源码、构建、渲染行为、部署，以及你自己的认可，始终是相互区分的声明，而认可与否的权威仍然是你。

## 亲手试试这些示例

先看 **[Side A 音乐库](examples/products/music-library/README.md)**：八组原创示范合辑、24 首完整且有署名的录音。听一张唱片时可以翻看另一张，安排队列、建立歌单；重开后恢复位置，保持暂停。JSON 备份可先预览，再保留当前聆听并合并，或明确确认后暂停恢复。界面提供中英文，使用独立的 React/TypeScript/Vite 子包，见[运行说明](examples/products/README.md)。字体、封面与已准备音乐从本地加载，无账号、模型调用或流媒体请求。Git 不含录音；按文档明确执行 FFmpeg 准备命令后，本地约增加 56 MiB。[项目 catalog](examples/products/music-library/catalog.json)连接实际状态、可编辑实现、封面材料与字体。它是产品示例，不代表已被认可的视觉风格或经测量的 FC 改进。

[![Side A：翻看 Soft Focus 时，Blue Hour 仍在播放](examples/products/music-library/evidence/20261025-browse-and-listen-wide.zh-CN.png)](examples/products/music-library/README.md)

此前的[可交互风格展示](examples/showcase/README.md)保留像素冰淇淋店、阅读刊物，以及生成式视觉工作台。每个场景都有不同的构图与真正可用的控件。[像素 banner 合集](docs/visuals/README.md)展示的是仓库自己的冰淇淋配色，不要求其他产品也采用同一风格。

再看看[《流动的物质》](examples/showcase/README.md#making-study-choice-and-result)：可以旋转、暂停、切换主题的虹彩雕塑。作品居于中心，集合设置按需展开，用来观察选择与结果的联系。使用本地 WebGL 与原创源码，无外部素材；系统要求减少动态时默认暂停。这些是有指导制作的展示作品，不代表已被用户认可的风格或自主首稿质量。

| Soft Scoop · 像素小店 | Offscreen · 阅读小刊 | Chromatic Field · 程序艺术 |
| --- | --- | --- |
| [![可选择口味与数量的像素冰淇淋店](docs/visuals/showcase-scoop.zh-CN.png)](examples/showcase/README.md) | [![可切换完整原创随笔的阅读小刊](docs/visuals/showcase-offscreen.zh-CN.png)](examples/showcase/README.md) | [![可调密度、变化与动态的程序线场](docs/visuals/showcase-field.zh-CN.png)](examples/showcase/README.md) |

**让请求变得可见。** 沿着一个合成笔记编辑器的改动，从需求看到行内帮助，再亲手编辑、保存、丢弃草稿与重新打开笔记。切换中英文不会改写你的笔记内容。

[![笔记编辑器交互演示：需求说明与可实际操作的控件](docs/visuals/workflow-preview.zh-CN.png)](examples/workflow/README.md)

在仓库根目录用 Python 3 运行：

```bash
python3 -m http.server 4182 --bind 127.0.0.1
```

然后在浏览器打开[风格展示](http://127.0.0.1:4182/examples/showcase/)或[笔记工作流](http://127.0.0.1:4182/examples/workflow/)。这两个早期静态示例无需依赖、模型调用或账号，不发起外部请求。保存的笔记留在当前浏览器；写入被拒绝时会保留明确标注的页面内副本，重新打开另一份浏览器笔记后仍可通过恢复操作取回它。读取失败会保留草稿与恢复副本，后续操作仍会重试存储。示意的“改动前”和可操作的编辑器均为人工编写的示例，不是 FC 自主执行的录像，也不是质量评测。见[演示说明与存储细节](examples/workflow/README.md)。

## 方法导航

![架构：当前依据引导 skill 入口完成探索（单屏试片／可选 Reference Loom）、收口与验证；本地记录与可选冷路径助手按需加载](docs/visuals/architecture.zh-CN.svg)

箭头表示方法引导与反馈关系，不是强制流水线。[视觉语言与架构来源映射](docs/visuals/README.md)说明了这些关系，以及可编辑的图稿。

[SKILL.md](SKILL.md) 是日常入口，负责路由与共享契约。开放视觉方向与整体视觉救稿采用两阶段路径：先进入**探索态**（已安装时路由至 `$reference-loom`，否则用[设计方向](references/design-direction.md)，在铺开整站路由前先交一屏真实文案的浏览器 plate spike），方向成立后再进入**收口态**（在[构建](references/build.md)与 [QA 契约](references/qa-contract.md) 中完整继承 spike 的视觉契约、接入真实状态并清理局部碰撞与截断）。冷路径归档与治理文档（`catalog-operations`、`memory-operations`、`cloudflare-memory`、`lineage`、`behavior-cases`）仅按需触发加载，不作为日常界面开发的常驻负担。各参考文件负责聚焦方法；每个都有自己的触发条件，它们不是必需的流水线，也不是单独安装的技能。按意图分组：

- **理解请求：**[解读意图](references/intent-decipher.md)、[设计方向](references/design-direction.md)。
- **找到制作解法：**[参考来源与制作方法](references/reference-sources.md)、[style slots](references/style-slots.md)。
- **做出改动：**[构建](references/build.md)、[演进](references/evolve.md)、[视觉构造](references/visual-construction.md)、[应用交互](references/app-interaction.md)。
- **追踪与修复：**[状态与契约](references/state-contracts.md)、[批评与修改](references/critique-revision.md)。
- **记录与学习：**[设计记录与学习](references/design-learning.md)、[记忆操作](references/memory-operations.md)、[catalog 操作](references/catalog-operations.md)。
- **产出与验证：**[视觉作品](references/visual-works.md)、[平台证据](references/platform-evidence.md)、[QA 契约](references/qa-contract.md)、[界面场景](references/interface-scenarios.md)。

## 可选记录与数据流

FC 基于当前请求、项目的设计权威与渲染运行时工作。以下都是可选的，供需要按适用范围维护设计记录的人使用。

已有记录时，适用偏好应影响具体设计选择和正常的渲染 QA，不以案例检索命中或用户再次提醒为前提。这依靠 agent 实际应用记录，不是宿主自动注入，也不保证渲染结果已经满足偏好。

个人上下文、案例目录、凭据、配置、同步状态、原始会话与评估轨迹都留在**本包之外**。如果你维护按范围管理的记录，方法见[设计记录与学习](references/design-learning.md)，记录格式与日常操作见[记忆操作](references/memory-operations.md)。在 Codex 上，若操作者有意创建了限定适用范围的个人设计上下文，可将其放在 `${CODEX_HOME:-$HOME/.codex}/private-continuity/frontend-craft/context.md`；仅在相关的设计或修改工作中、且该文件存在时才会被完整读取，它留在本包之外。本包绝不挖掘聊天历史、扫描私有目录或收集后台记忆。

**本地助手（离线）。**[`scripts/fc_memory.py`](scripts/fc_memory.py) 是一个 Python 标准库工具，作用于显式传入的私有根目录。它返回完整的当前上下文加上有界的候选记录，不会推断、改写偏好，也不会把检索结果升级为指令。词法查询无需任何服务：

```bash
python3 scripts/fc_memory.py query --root "<authorized-root>" \
  --project "<project-slug>" --surface "<surface-name>" --term "<keyword>"
```

**视觉／材料 catalog（离线）。** 使用明确定位的项目或共享 catalog，以及按集合限定的根绑定。助手解析本地文件、把所选媒体复制进派生静态画廊，不抓取外部 URL、不执行制作脚本。私人捕获、路径与生成画廊在获得分享授权前留在本地。操作见 [runbook](references/catalog-operations.md)与[材料示例](examples/materials/README.md)。案例 schema 和 Cloudflare transport 不变；远端向量命中不会把字体或图像文件搬到另一宿主。

**Cloudflare 语义检索（可选，联网）。**[`scripts/fc_cloudflare.py`](scripts/fc_cloudflare.py) 为同一批本地记录增加语义检索： Workers AI 为每个案例的一小段白名单文本生成嵌入，Vectorize 存储派生向量与精简的 metadata。权威记录留在本地，且是唯一真相来源；远端索引是可重建的派生状态。该路径需要显式配置与显式的数据传输授权，同步会在 `--apply` 之前先给出 dry-run 计划。Cloudflare 接收用于嵌入的白名单案例检索文本与自然语言查询；当前上下文与证据指针留在本地，本仓库不附带任何偏好数据。见 [Cloudflare 记忆](references/cloudflare-memory.md)。

仅使用虚构案例的合成离线演示见 [examples/README.md](examples/README.md)；它演示的是检索边界，不是设计品质或真实反馈。请把你自己的授权记录目录放在**本仓库之外**，绝不把公开样本改成私人档案。

## 证据与限制

- **是目标，不是测量结果。** 更好的首个可用结果与更少返工，是预期目标，不是已被证明的改进率。
- **测试不证明设计品质。** 包的有效性与通过的助手测试说明符合规范，不说明初稿品质、审美认可或用户满意度。合成示例或智能体自评同样不能证明这些。
- **宿主工具继续外置。** 本包不附带浏览器、设备实验室、图像生成器、完整字体库、评估服务或自动截图基线审批，也不附带原生自动化 adapter；包含字体 helper 和有限文字的 OFL 样张；渲染检查使用项目已有的工具。浏览器截图无法验证原生应用或真实导出。Side A 单独附带获许可的图形与字体，提供明确选择的音频准备命令，并声明其应用和测试依赖；核心 skill 不要求该示例的运行环境。
- **技能是引导，不是强制。** 技能塑造智能体行为，它不是沙箱，也不保证某个宿主加载或遵循了更新后的指令。
- **分离的证据层。** 源码、构建、渲染运行时、部署与所有者认可，绝不合并为一个声明。

实质方法改动可使用[合成前向案例](references/behavior-cases.md)提出具体挑战；这是一组场景，不是已经取得的成功率。

## 贡献与检查

源码与被采纳的文档改动应提交到这里；请先阅读 [AGENTS.md](AGENTS.md)。仓库根目录就是可安装的技能目录——保持其完整，使相对引用保持可移植；新规则应留在其既有归属方，而不是复制到新文件中。共享契约变更时，请同时更新两个 README 版本。

```bash
scripts/check
```

这是贡献者和 CI 共用的离线入口：运行 helper／catalog／公开示例测试、DOM 与存储替身驱动的 workflow 检查、gallery／浏览器回调语法与补丁空白检查。需要 Python 和 Node.js，不启动浏览器。[CI 工作流](.github/workflows/ci.yml) 使用同一入口、Python 3.13 和 runner 已有的 Node.js，contents 权限只读，不使用密钥或实时 Cloudflare 调用；其结果不证明技能激活、渲染设计品质或线上服务就绪。技能或包的改动请在可用时运行 `skill-validate .`，然后检查引用链接与 `git diff --check`。

缺少 fontTools 时，字体测试会明确 skip。要运行它们，可在隔离环境安装 `requirements-fonts.txt`，或执行：

```bash
uv run --with 'fonttools[woff]==4.60.1' scripts/check
```

CI 先安装这个可选依赖，再运行同一个 Python suite。
画廊交互变更还需执行[真实浏览器回放](examples/reference-desk/README.md#replay-the-browser-contract)，并查看受影响的实际状态；离线入口不验证渲染或审美认可。

## 源、归属与权利

本仓库既是权威源（`main`），也是可安装的包。已安装的副本与发现链接是关于同一份源的不同层，而不是它的替代归属方：副本可能落后，需要有意更新；发现链接跟随实际解析到的修订。请分别报告源、已发布提交、安装、实际执行与所有者认可。历史机制来源与外部来源评审记录在 [references/lineage.md](references/lineage.md)。

FC 是**源码可见（source-available），并非 OSI 认可的开源许可**。项目原创材料采用两层许可：功能性技能指令、方法参考、配置、脚本、测试、合成记录数据与交互示例代码采用[SUL-1.0](LICENSE)；说明性文档与视觉资产——README、banner、架构图、demo 截图、lineage 与许可声明——采用 [CC BY-NC-SA 4.0](LICENSE-DOCUMENTATION.md)。[LICENSING.md](LICENSING.md)是权威的路径映射，包含确切范围。上游来源保留其自身条款，链接或致谢并不重新许可它们。
