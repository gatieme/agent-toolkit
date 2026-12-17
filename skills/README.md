本目录包含了为 AI Agents 安装的所有 Skills, 按功能分类整理.

[2026/04/20, meng shao @shao__meng, 世界上所有 Skills 本质上可以归纳为四类: 设计、技术、管理和身体 ](https://x.com/shao__meng/status/2046026766503092242)


# 📊 1 图表与可视化
-------

## 1.1 excalidraw
-------


| 技能名称 | 项目 | 描述 | 支持 | 推荐星级 | Star 数量 |
|:-------:|:---:|:----:|:---:|:-------:|:--------:|
| [`excalidraw-diagram-generator`](https://skills.sh/github/awesome-copilot/excalidraw-diagram-generator) | [`awesome-copilot/skills/excalidraw-diagram-generator`](https://github.com/github/awesome-copilot/tree/main/skills/excalidraw-diagram-generator) | 从自然语言描述生成 `Excalidraw` 图表, 支持流程图、关系图、思维导图和系统架构图. | `npx skills add https://github.com/github/awesome-copilot --skill excalidraw-diagram-generator` |
| [`excalidraw-diagram`](https://skills.sh/axtonliu/axton-obsidian-visual-skills/excalidraw-diagram) | [`axtonliu/axton-obsidian-visual-skills`](https://github.com/axtonliu/axton-obsidian-visual-skills) | 从文本内容生成 Excalidraw 图表, 支持三种输出模式(Obsidian、Standard、Animated). | `npx skills add https://github.com/axtonliu/axton-obsidian-visual-skills --skill excalidraw-diagram` |
| [`excalidraw`](https://skills.sh/davila7/claude-code-templates/excalidraw) | [`davila7/claude-code-templates`](https://github.com/davila7/claude-code-templates) | `Excalidraw` 文件操作代理, 通过子代理委托防止上下文耗尽. | `npx skills add https://github.com/davila7/claude-code-templates --skill excalidraw` |
| [`excalidraw-diagram-skill/excalidraw-diagram`](https://skills.sh/coleam00/excalidraw-diagram-skill/excalidraw-diagram) | [`coleam00/excalidraw-diagram-skill`](https://github.com/coleam00/excalidraw-diagram-skill) | 一款面向 `Excalidraw` 绘图工具的专业制图能力包, 核心是生成能实现视觉论证的. `excalidraw` 格式 `json` 文件, 而非简单的信息展示型图表, 同时定义了一套标准化、高专业性的 `Excalidraw` 制图方法论、设计规范和工作流, 适配技术、产品、教学等多场景的专业绘图需求, 集成在 `kimi-cli、gemini-cli、GitHub Copilot` 等主流开发工具中. | `npx skills add https://github.com/coleam00/excalidraw-diagram-skill --skill excalidraw-diagram` |
| [`yctimlin/mcp_excalidraw`](https://github.com/yctimlin/mcp_excalidraw) | [`yctimlin/mcp_excalidraw`](https://github.com/yctimlin/mcp_excalidraw) | 运行一个实时的 Excalidraw 画布, 并由 AI 代理控制. 该仓库提供 MCP Server 和 Agent Skill. | NA |
| [`bruc3van/bruce-drawio`](https://github.com/bruc3van/bruce-drawio) | [`bruc3van/bruce-drawio`](https://github.com/bruc3van/bruce-drawio) | 图表生成技能, 适用于 OpenClaw. 用自然语言生成流程图、架构图等, 并发回文件给你. | NA |
| [](https://github.com/liujuntao123/smart-excalidraw-next) |
| [](https://github.com/kostyay/pi-k-excalidraw) |
| 手绘白板风格技术讲解视频生成器 | [goatbroai/whiteboard-video](https://github.com/goatbroai/whiteboard-video) | [2026/09/24, Simon聊AI @HanZhang415188, Codex + Excalidraw 带你一句话出片: 手绘白板风格视频, 不露脸、不剪辑、高质感](https://x.com/HanZhang415188/status/2103030353174630574) 这篇讲的是作者如何用 Codex + Excalidraw 搭一套"一句话出片"的手绘白板视频流水线: 输入一行选题, 自动产出 1080p 成片、横竖封面、发布稿和资料来源, 全程不露脸、不剪辑. 文章分三块——白板形式的优劣与运营判断(先写定位、一期只答一问、开场别留白纸、数字先查再写、每平台单写文案、守住红线); Skill 的七步流程(查证→先写旁白后配画面→Logo/贴纸/漫画像→画场景看静帧→封面→渲染验收→发布稿); 以及几条写死的规矩: 字幕区与水印区是禁区、不变的写进配置、scenes.js 是唯一手写源. 核心观点是: 制作被压到一分钟, 账号比拼的只剩选题与判断. | Codex, Claude Code | ⭐ | 5 |
| Excalidraw CLI | [excalidraw/cli](https://github.com/excalidraw/cli) | Excalidraw CLI 已发布! 登录您的 Excalidraw+ 账户, 或使用本地文件. |


## 1.2 draw-io
-------

| 技能名称 | 开源地址 | 简要描述 | 安装方式 |
|:-------:|:------:|:-------:|:-------:|
| [`drawio`](https://skills.sh/bahayonghang/drawio-skills/drawio) | [`bahayonghang/drawio-skills`](https://github.com/bahayonghang/drawio-skills) | AI 驱动的 Draw.io 图表生成, 支持设计系统、实时浏览器预览. | `npx skills add https://github.com/bahayonghang/drawio-skills --skill drawio` |
| [](https://github.com/Agents365-ai/drawio-skill) | 架构图半年没更新了? 别再打开 http://draw.io 手动画一下午了. 最近看到个 drawio-skill, 直接让 AI 帮你生成 http://Draw.io 图, 连代码库、Terraform、K8s 配置都能反推架构图. |

几个比较实用的点:
1️⃣ UML、时序图、网络拓扑、泳道图等 11 种模板
2️⃣ 生成的是可编辑源文件, 不是只能看的图片
3️⃣ 支持 PNG、SVG、PDF 导出
4️⃣ 内置 1 万+官方图形, AI、云服务这些素材也有
| [](https://github.com/DayuanJiang/next-ai-draw-io) |
| [](https://github.com/pmlaowangba-lab/drawio-generator) |

## 1.3 mermaid
-------


| 技能名称 | 开源地址 | 简要描述 | 安装方式 |
|:-------:|:------:|:-------:|:-------:|
| [`mermaid-diagrams`](https://skills.sh/softaworks/agent-toolkit/mermaid-diagrams) | [`softaworks/agent-toolkit`](https://github.com/softaworks/agent-toolkit) | 使用 Mermaidia 语法创建软件图表, 支持类图、时序图、流程图、ER 图等 | `npx skills add https://github.com/softaworks/agent-toolkit --skill mermaid-diagrams` |
| [`pretty-mermaid`](https://skills.sh/imxv/pretty-mermaid-skills/pretty-mermaid) | [`imxv/pretty-mermaid-skills`](https://github.com/imxv/pretty-mermaid-skills) |对 beautiful-mermaid 进一步封装, 使用 beautiful-mermaid 库渲染 Mermaid 图表为 SVG 或 ASCII, 支持 15+ 主题. | `npx skills add https://github.com/imxv/pretty-mermaid-skills --skill pretty-mermaid` |
| [`beautiful-mermaid`]https://skills.sh/intellectronica/agent-skills/beautiful-mermaid) | [`intellectronica/agent-skills`](https://github.com/intellectronica/agent-skills) | 借助 `beautiful-mermaid` SKILLS 来渲染 Mermaid 图表为 SVG 和 PNG. | `npx skills add https://github.com/intellectronica/agent-skills --skill beautiful-mermaid` |
| [`smart-illustrator`](https://skills.sh/axtonliu/smart-illustrator/smart-illustrator) | [`axtonliu/smart-illustrator`](https://github.com/axtonliu/smart-illustrator) | 智能配图与 PPT 信息图生成器, 支持文章配图、PPT 批量生成、封面图. | `npx skills add https://github.com/axtonliu/smart-illustrator --skill smart-illustrator` |
| [`okooo5km/beautiful-mermaid-cli`](https://github.com/okooo5km/beautiful-mermaid-cli) | [`okooo5km/beautiful-mermaid-cli`](https://github.com/okooo5km/beautiful-mermaid-cli) | 通过命令行渲染美人鱼图, 使用 beautiful-mermaid, 以漂亮的 SVG/PNG/ASCII 形式呈现. | NA |


## 1.4 paper-framework-figure-studio-pro
-------

| 技能名称 | 开源地址 | 简要描述 | 安装方式 |
|:-------:|:------:|:-------:|:-------:|
| [](https://github.com/c-narcissus/paper-framework-figure-studio-pro) | 250 |

## 1.5 科研绘图
-------

[2026/10/24, riba2534 @riba2534, Opus 5.5 的牛逼之处, 画这种技术架构图基本都是无需任何画图 Skill 直出, 文档写得多的人自然知道含金量有多少. 在几年前, 我一度以为资深的研发和初级的研发的竞争力, 就是因为资深的研发文档里的图画得好.](https://x.com/riba2534/status/2113983972409856266)

| 技能名称 | 项目 | 描述 | 支持 | 推荐星级 | Star 数量 |
|:-------:|:---:|:----:|:---:|:-------:|:--------:|
| [](https://github.com/c-narcissus/paper-framework-figure-studio-pro) |
| NA | [](https://github.com/Haojae/scipilot-figure-skill) | 原来科研画图的瓶颈不在工具, 而在决策——手上一堆数据, 不知道用什么图讲清结论.
这个项目直接把“先思考后绘制”做成了8步流程: 先剖析数据类型和样本量, 按论证目标推荐图型, n<10的均值柱会被主动拦截, 再按期刊规范渲染.
v2.1还加了出图后的视觉自检闭环: 程序查缺字裁切, AI读图看图例遮挡和灰度可读性, 发现后回改直到通过. 画图的正确顺序被重新定义了.  | 391 |
| [](https://github.com/yjz211/vivid-figures-skill) | 264 |
| [](https://github.com/dream-rec/dreampaper) | 252 |
| [](https://github.com/ChenLiu-1996/figures4papers) | 做科研画论文图, 从此不必每次都从 Matplotlib 配色开始折腾了. figures4papers 这款论文绘图 Skill, 专给 Codex、Claude Code、Cursor 使用. 把数据丢进去, 柱状图、折线图、雷达图、趋势图这些论文级图表, 它直接就能给你生成出来.  |
| [](https://github.com/peterbruce716-art/sciplot-figure-skill) | [2026/12/04, HaruhI凉宫 @CommunismHaruh1, 把一张科研论文里的图表截图扔给Codex, 居然可以尝试提取曲线数据, 再重新绘制成可编辑的矢量图！](https://x.com/CommunismHaruh1/status/2128754502379667955) |
| [](https://github.com/doop-design/doop) | Doop 是 Paper.design 的开源替代——一块人和 AI Agent 实时共处的设计画布, 内置 MCP 服务, MCP 只是它接入 Agent 的方式之一. 你在浏览器里画, Claude Code / Codex / Cursor / ChatGPT 通过 MCP 连上来, 在同一个 Canvas 里"长"出设计, 你能看见它的光标、状态和每一帧改动. |
| [](https://github.com/dwzhu-pku/PaperBanana) | 专门为科研论文生成学术插图的多 Agent 框架. 它有意思的地方在于, 并不是简单地把论文内容丢给图像生成模型, 而是设计了一套五阶段协作流程: 1. Retriever: 寻找参考图, 从 PaperBananaBench 数据集中检索相关的学术插图, 让后续生成有具体的视觉参考, 而不是凭空发挥. 2. Planner: 规划图的结构, 读取论文中的方法描述, 理解各个模块之间的关系, 把科学内容转换成结构化的绘图描述. 3. Stylist: 统一视觉风格,根据学术插图的审美规范, 进一步调整配色、布局、视觉层级和整体风格; 4. Visualizer: 真正生成图像, 调用图像生成模型, 将前面的规划转化为实际的学术插图.  5. Critic: 检查并迭代, 对生成结果进行评估, 再把反馈交给 Visualizer 修改, 形成多轮优化闭环. 这套设计最值得关注的地方, 是它把科研插图生成拆成了检索、规划、风格控制、视觉生成和反馈优化, 而不是寄希望于一个 Prompt 解决所有问题. |


## 1.6 手绘风格
-------

| 技能名称 | 项目 | 描述 | 支持 | 推荐星级 | Star 数量 |
|:-------:|:---:|:----:|:---:|:-------:|:--------:|
| 手绘风格与排版图型提示词库(Hand-drawn Style & Layout Prompter) | [yang0/handraw-style](https://github.com/yang0/handraw-style) | 本项目整理了 001–274 种手绘风格 与 118 种排版图型(社媒卡、信息图、漫画分镜). 不管是做小红书爆款图文、公众号题图、知识科普长图, 还是绘制多格叙事条漫, 你都不需要背诵复杂的画风术语, 也不需要费心构思版面结构——只要选定风格编号与排版编号, 告诉 AI 你想表现的主题, 就能立即获得经过实测验证的中英双语生图提示词, 直接复制到支持生图的 AI 工具中出图. | Claude Code | ⭐ | 2,836 |


## 1.6 其他绘图
-------

| 技能名称 | 项目 | 描述 | 支持 | 推荐星级 | Star 数量 |
|:-------:|:---:|:----:|:---:|:-------:|:--------:|
| [`yofine/skills/blueprinter`](https://skills.sh/yofine/skills/blueprinter) | [`yofine/skills`](https://github.com/yofine/skills) | 按照"平面工程蓝图"风格指南, 使用 HTML/CSS 生成技术图表. | `npx skills add https://github.com/yofine/skills --skill blueprinter` |
| [`yizhiyanhua-ai/fireworks-tech-graph`](https://github.com/yizhiyanhua-ai/fireworks-tech-graph) | 专为 Claude Code 打造的技术图生成 Skill, 一句话就能出图, 效果直接起飞: ✅ 自动识别图类型, ✅ 智能语义形状 + 颜色编码(流程蓝、控制橙、数据绿…)✅ 支持玻璃态、Neon 等高级风格✅ 高清 SVG + PNG 一键导出 8 种图类型 + 5 种视觉风格, AI/Agent 常见 Pattern 全覆盖！ | ⭐⭐ | 2,295 |
| [`architecture-diagram`](https://skills.sh/cocoon-ai/architecture-diagram-generator/architecture-diagram) | [Cocoon-AI/architecture-diagram-generator](https://github.com/Cocoon-AI/architecture-diagram-generator) | ⭐⭐⭐⭐ | 2,295 |
| NA | [tt-a1i/archify](https://github.com/tt-a1i/archify) | 让 Claude 用自然语言描述生成精美的架构图、流程图、时序图、数据流图和状态生命周期图, 支持深色/浅色主题切换和多种图片格式导出, 基于 Cocoon-AI 的 architecture-diagram-generator fork 重写而成. 用户只需用大白话描述系统架构或流程, Claude 就会生成一个单文件 HTML, 内含精细渲染的技术图. |
| [ZeroZ-lab/gmdiagram]()
| [](https://github.com/openclaw/skills/tree/main/skills/matthewyin/diagram-generator)
| [](https://github.com/markdown-viewer/skills)
| [](https://github.com/yzlnew/infra-skills/blob/main/tikz-flowchart/SKILL.md)
| [](https://github.com/cathrynlavery/diagram-design)
| [](https://github.com/datadrivenconstruction/DDC_Skills_for_AI_Agents_in_Construction/blob/main/2_DDC_Book/3.3-4D-BIM-CO2-Simulation/gantt-chart) |
| [](https://github.com/Rss3208/Visiomaster) |
| [](https://pixelpoint.io/skills/animate-text) |
| [](antvis/chart-visualization-skills) | 一个数据分析 skills 交互式图表仪表盘. 不用手动画图, 不用先整理成复杂 BI 看板, 不用写一堆前端代码, 直接把 Excel 数据发给 agent, 就能自动生成: 经营仪表盘, 趋势图, 渠道关系图, 透视表, KPI 卡片, 信息图, 数据叙事报告, 交互式图表仪表盘. |
| [](https://github.com/oh-my-mermaid/oh-my-mermaid)
| 岚叔动态架构图 | [cclank/lanshu-animated-architecture-diagram](https://github.com/cclank/lanshu-animated-architecture-diagram) | [岚叔 @LufzzLiz](https://x.com/LufzzLiz/status/2070440720394256403) 的动态架构图 Skill, 实现原理: 把文章或架构内容先压缩成一份结构化 JSON spec, 再由本地 Python + Pillow 渲染出黑底手绘风格的 PNG、GIF 和可编辑的 Excalidraw JSON. | ⭐⭐⭐⭐ | 582 |
| [](https://github.com/bybit-exchange/svg-diagram) | 写技术文档让 Claude Code 顺手配张架构图, 出来的 SVG 经常会存在一些连线、字体问题. svg-diagram 这个 Agent Skill, 给 Agent 定了一套画图的规矩, 框的高度按字号算, 连线拐弯只走曲线, 箭头离目标框留 11 像素. 配一个零依赖的检查器, 读的是最终 SVG 文件, 12 项检查覆盖转义、留白、字体、重叠和配色, 报错直接写明「边距 11, 应为 20 到 25」 | 283 |
| [](https://github.com/lilyzhng/chalkboarding) |
| [](https://github.com/caru-ini/stack-diagram) |
| [](https://github.com/nilbuild/stick-scene) |

# 2 🌐 浏览器自动化
-------


| 技能名称 | 开源地址 | 简要描述 | 安装方式 |
|:-------:|:------:|:-------:|:-------:|
| [`agent-browser`](https://skills.sh/vercel-labs/agent-browser/agent-browser) | [`vercel-labs/agent-browser`](https://github.com/vercel-labs/agent-browser) | 浏览器自动化 CLI, 用于 AI agents 与网站交互、导航、填写表单、截图、提取数据. | `npx skills add https://github.com/vercel-labs/agent-browser --skill agent-browser` |
| [](https://github.com/anysearch-ai/anysearch-skill) |

# 3 🔧 基础代码与开发工具
-------

## 3.1 代码提交
-------

| 技能名称 | 开源地址 | 简要描述 | 安装方式 |
|:-------:|:------:|:-------:|:-------:|
| [`git-commit`](https://skills.sh/github/awesome-copilot/git-commit) | [`github/awesome-copilot`](https://github.com/github/awesome-copilot) | 使用约定式提交信息分析、智能暂存和消息生成执行 git commit. | `npx skills add https://github.com/github/awesome-copilot --skill git-commit` |
| [`gh-stack`](https://github.github.com/gh-stack) | 将大型变更拆分成小型、可审查的拉取请求, 这些请求相互构建——结合原生 GitHub 支持和 gh stack CLI. |


## 3.1 代码检视
-------

[2026/10/26, Addy Osmani @addyosmani, How the Claude Code team does code review ](https://x.com/addyosmani/status/2114604912520921136) Anthropic 发现 Claude Code 约 90% 代码由 Claude 编写后, 把代码审查从“人逐行看”改成“多层自动化 + 风险分级人工”. 6–9 月合并 PR 翻倍多, 回退率反降 40%+. 核心是六层检查加快速回滚: ① [Pre-PR verification](https://x.com/bcherny/status/2007179861115511237): PR 前让 Claude 跑测试、构建、截图比对, 并用子代理复审 diff; ② [AI review on every pull request](https://code.claude.com/docs/en/code-review) 每个 PR 先过 AI 审查(多代理投票去噪、按严重度分级); ③④ 再过可阻塞的安全审查(Security review that can block)和 CI(Automated checks that block); ⑤ Human approval, scaled by risk: 人工审批按变更风险分级, 敏感路径、CI、计费、自动更新等仍必须真人点头; ⑥ Merge queue, feature flags and staged rollouts: ⑦ Fast feedback and rollback: 最后靠合并队列、特性开关、灰度发布和一键回滚兜底. 团队用“事故集”当评测集持续调审查器, 并限制复审轮次避免代理互搏. 人的精力转向判断“该不该做”、架构、危险代码和担责; 想了解代码就临时生成 explainer. 口号是“谁合入谁负责”, 小改动出错自己修, 大爆炸半径的改动自然加人看. 目标是每次变更人力更少, 但回退率不升.

[2026/12/11, How to Read and Understand Existing Code: A Practical Guide for Developers](https://www.reddit.com/r/CodesByAbhay/comments/1xw0x3k/how_to_read_and_understand_existing_code_a) 如何高效阅读一个陌生的 GitHub 项目？最近在学习开源项目时, 发现了一套比较实用的源码阅读方法: 1、阅读 README, 了解项目的目标、核心功能以及解决了什么问题; 2、安装并运行项目, 实际体验功能, 建立对项目的整体认知; 3、分析目录结构, 了解源代码、配置文件、文档及各模块的职责; 4、找到程序入口, 顺着代码执行逻辑逐步阅读; 5、选择一个核心功能, 追踪函数调用关系、模块依赖和数据流向; 6、使用 VS Code 的断点调试功能, 观察程序的实际运行过程; 7、尝试修改部分代码, 观察功能变化, 验证自己的理解; 8、记录阅读过程中产生的问题, 借助 AI 逐个解决; 不要试图一次性读懂整个项目, 也没必要逐行阅读所有代码; 从整体到局部, 从功能到实现, 从静态阅读到动态调试; 真正理解一个项目, 不是看完了多少行代码, 而是弄清楚代码为什么这样写, 以及各个模块是如何协同工作的.

| 技能名称 | 项目 | 描述 | 支持 | 推荐星级 | Star 数量 |
|:-------:|:---:|:----:|:---:|:-------:|:--------:|
| [Mieluoxxx/code-review](https://github.com/Mieluoxxx/opcd/tree/opencode/.opencode/skill/code-review)
| [sanyuan0704/sanyuan-skills](https://github.com/sanyuan0704/sanyuan-skills/tree/main/skills/code-review-expert)
| [agent-skills-code-review-router](https://github.com/win4r/agent-skills-code-review-router)
| [review-implementation/SKILL.md](https://github.com/golbin/agent-skills/blob/main/skills/review-implementation/SKILL.md)
| [](https://github.com/ehmo/code-overhaul-skill) | NA | 每次完成重要任务后都会运行它, 用于清理代码、生成测试、验证逻辑等. 它在清理错误模式、冗余和幻觉方面非常出色. [2026/04/21, Rasty Turek @synopsi](https://x.com/synopsi/status/2046361328831570185) |
| [code-review-excellence](https://www.skills.sh/awesome-skills/code-review-skill/code-review-excellence) | [awesome-skills/code-review-skill](https://github.com/awesome-skills/code-review-skill) | 面向 Claude Code 的全面模块化代码审查技能 | `npx skills add https://github.com/awesome-skills/code-review-skill --skill code-review-excellence` |
| [vikingmute/review-forge](https://github.com/vikingmute/review-forge) | review-forge 是用于结构化、可审计代码审查工作流程的代理技能. 它协调多遍 LLM 审查、发现综合、人工批准的修复选择、实施、回归测试、独立验证和状态跟踪. 参见 [2026/05/30, Viking @vikingmute, 开源一个我最近 Review AI Code 流程的 skills, review-forge ](https://x.com/vikingmute/status/2060609423165534354) 和 [我是怎样使用 AI 来做 Code Review 的？](https://vikingz.me/ai-code-review). |
| [](https://github.com/199-biotechnologies/claude-deep-research-skill) |
| [](https://github.com/amElnagdy/guard-skills) |
| [](https://github.com/hyhmrright/brooks-lint) |
| [](https://github.com/alibaba/open-code-review) | 7,438 |
| [](https://github.com/sgl-project/sglang-omni/blob/main/.claude/skills/code-review/coding-style.md) | [2026/11/20, 扣子是谁呀 @owmio39659, 分享 sglang 赵晨阳治理开源社区 AI slop 、垃圾冗余代码的终极杀器【代码独裁者】, 用一个 skill分析出代码的坏习惯并杀掉, 核心点如下: ](https://x.com/owmio39659/status/2123594972125659470)
| [](https://github.com/janestreet/agent_skills/tree/master/socratic-tutor)
| []() | 让编码 Agent 读当前代码, 挑一个流程, 用 D2 图 + 可交互的独立 HTML 页面, 一步步把代码逻辑讲给读者听.  |
| [](https://github.com/backnotprop/plannotator) | Plannotator 是一个本地运行、浏览器界面的 AI 编程智能体审阅层: 让 Agent 的计划、文档、HTML 产物和代码 Diff 在浏览器里被你划线批注, 批注再结构化回传给 Agent, 形成「Agent 产出 → 人工审阅 → 反馈回传」的闭环. 它本身不写代码, 只负责「审」和「把意见送回去」. 它解决什么痛点. CLI 里的计划、Markdown、跨文件 Diff 都是纯文本, 很难精准指出「这一段要改」「这一行有问题」, 复制粘贴反馈也容易丢失上下文. Plannotator 把这些内容搬到浏览器里, 用可视化标注替代终端来回追问.


## 3.3 代码重构
-------

| 技能名称 | 开源地址 | 简要描述 | 安装方式 |
|:-------:|:------:|:-------:|:-------:|
| [`simplify`](https://skills.sh/brianlovin/claude-config/simplify) | simplify 是一款代码专业简化与优化技能, 核心定位为「代码清晰度专家」, 专注于在完全保留代码原有功能的前提下, 按照项目标准化规范优化代码的结构、命名、格式, 提升代码的可读性、一致性和可维护性, 拒绝过度精简的「炫技式」代码, 适配开发全流程的代码优化、规范统一需求, 目前已在 opencode、GitHub Copilot、gemini-cli 等主流开发工具中落地. | `npx skills add https://github.com/brianlovin/claude-config --skill simplify` |
| [](https://github.com/lencx/skills) | 整个代码库进行系统性的架构降熵、规范化归一、模块解耦和复杂度治理, 将其逐步演进为一个高度规整、极易理解、极易维护、适合大量 Agent 并行开发的工程系统. [Keel 是一个给编码 Agent 用的架构 Skill](https://x.com/lencx_/status/2126485811264934335), 可以做架构决策、评审已有方案和治理长期演进中的边界漂移. 遇到模块职责、接口契约、依赖方向或状态归属的问题, Keel 会先明确谁负责、谁能拍板、按什么标准判断, 再找可能改变结论的证据. 影响小、容易撤回的选择, 简短比较就够. 涉及公开接口或持久化数据时, 就把兼容、迁移和恢复的条件说清楚. |

## 3.4 代码分析
------

| 技能名称 | 项目 | 描述 | 支持 | 推荐星级 | Star 数量 |
|:-------:|:---:|:----:|:---:|:-------:|:--------:|
| [yzddmr6/repo-analyzer](https://github.com/yzddmr6/repo-analyzer) |
| [KieranGao/general-readme-skill](https://github.com/KieranGao/general-readme-skill) |
| improve | [shadcn/improve](https://github.com/shadcn/improve) | 负责审计任何代码库并为其他代理编写实现计划. 这个想法是: 用你最有能力的模型来完成智能积累——理解代码库、 判断什么值得做、编写规范——然后把执行交给更便宜的模型. 这个技能本身从未实现任何东西. 计划就是产品. | ALL | ⭐ | 5,022 |
| "反向 grill-me"| [](https://github.com/Mola-maker/knowledge_alignment) | [2026/11/28, lihua chen @molamaker11, 写了一个折磨自己的skill, 类似于反向的grill me. 让ai在你彻底理解它改了什么之前动不了😂](https://x.com/molamaker11/status/2126598098097250403)在 AI 完成代码后强制开发者解释因果链, 对抗黑盒知识债. 它想解决的问题是: AI 很快能写出 LSM-tree、限流器、并发队列之类的代码, 但开发者自己未必真懂; 一旦 review 或线上出问题, 就没人能解释/调试/背锅. AI 写完代码之后, 反过来“拷问”开发者, 直到开发者能用自己的话解释清楚; 解释不清就记录为 Knowledge Debt. |

## 3.5 HandOff
-------


| 技能名称 | 项目 | 描述 | 支持 | 推荐星级 | Star 数量 |
|:-------:|:---:|:----:|:---:|:-------:|:--------:|
| [](https://github.com/anthropics/knowledge-work-plugins/blob/65f6fdbb53be937a3611c9648db985b79fb8782d/design/skills/design-handoff/SKILL.md) |
| [](https://github.com/mattpocock/skills/blob/733d312884b3878a9a9cff693c5886943753a741/skills/in-progress/handoff/SKILL.md) |
| [](https://github.com/limin112/branchnew) | [2026/06/09, 实践哥MinLi @MinLiBuilds, 一个 skill 成为 TOP 1% Context 管理大师, 比官方好用 100x 的 /fork](https://x.com/MinLiBuilds/status/2064326837971595509) |
| handoff | [dazuiba/handoff](https://github.com/dazuiba/handoff) | 在 Claude Code / Codex 会话中直接把任务委托给 DeepSeek 或其他模型, 它最典型的用法是让 Claude 负责规划和审阅、DeepSeek 负责执行, 省钱的同时不损失战力.  DeepSeek 成跑腿的了. | NA | ⭐ | 65 |

## 3.6 HTML
-------

| 技能名称 | 开源地址 | 简要描述 | 安装方式 |
|:-------:|:------:|:-------:|:-------:|
| [plannotator/effective-html](https://github.com/plannotator/effective-html) |


## 3.8 内核开发
-------

几个做的不错的内核日报

[LFL Linux 内核前线见闻录](https://www.linuxfrontline.cn/?start=0&per=6)


### 3.8.1 一些内核相关的 skills
-------

#### 3.8.1.2 内核特性开发
-------



| 技能名称 | 项目 | 描述 | 支持 | 推荐星级 | Star 数量 |
|:-------:|:---:|:----:|:---:|:-------:|:--------:|
| [linux-kernel-development](https://github.com/oywjun/opencode-skills/tree/main/skills/linux-kernel-development) |
| [h0x0er/ebpf-skill](https://github.com/h0x0er/ebpf-skill) | [h0x0er/ebpf-skill](https://github.com/h0x0er/ebpf-skill) | [An eBPF skill for coding agents](https://www.reddit.com/r/eBPF/comments/1sjd34d/an_ebpf_skill_for_coding_agents/)
| [ebpf](https://skills.sh/mohitmishra786/low-level-dev-skills/ebpf) | [mohitmishra786/low-level-dev-skills](https://github.com/mohitmishra786/low-level-dev-skills) | 内核 eBPF 开发指导 | `npx skills add https://github.com/mohitmishra786/low-level-dev-skills --skill ebpf` |
| [low-level-dev-skills/ebpf-rust](https://skills.sh/mohitmishra786/low-level-dev-skills/ebpf-rust) | rust 的内核 eBPF 开发指导 | `npx skills add https://github.com/mohitmishra786/low-level-dev-skills --skill ebpf-rust` |
| [discover-ebpf](https://skills.sh/rand/cc-polymath/discover-ebpf) | [rand/cc-polymath](https://github.com/rand/cc-polymath) | 内核 eBPF 开发指导 | `npx skills add https://github.com/rand/cc-polymath --skill discover-ebpf` |
| [ebpf-observability](https://skills.sh/bagelhole/devops-security-agent-skills/ebpf-observability) | [bagelhole/devops-security-agent-skills](https://github.com/bagelhole/devops-security-agent-skills) | 内核 eBPF 开发指导 | `npx skills add https://github.com/bagelhole/devops-security-agent-skills --skill ebpf-observability` |
| [rust-ebpf](https://skills.sh/huiali/rust-skills/rust-ebpf) | [huiali/rust-skills](https://github.com/huiali/rust-skills) | rust 的内核 eBPF 开发指导| `npx skills add https://github.com/huiali/rust-skills --skill rust-ebpf` |
| [](https://github.com/happydog-intj/luban-skill/blob/master/skills/linux-kernel.skill/SKILL.md) | Linux 内核编码风格 Skill. 蒸馏自 Linux 内核源码、Documentation/process/coding-style.rst、 Linus Torvalds 的代码审查邮件(LKML)、Greg KH 的贡献者指南.  触发词: 「Linux 内核风格」「像内核一样写 C」「kernel style」「写底层 C」.  适用: 系统级 C 代码、驱动、嵌入式、底层库开发. |
| Kernel Dev | [tzussman/kernel-dev-skill](https://github.com/tzussman/kernel-dev-skill) | 一个 Claude Code 插件(市场), 捆绑 Linux 内核开发工作流程的技能. 提供了 4+ Skill, 通过 b4 向邮件列表提交补丁或者拉取邮件列表的补丁; git-bisect 提供非交互式 git 二分, 配合 vng 启动测试进行内核回归; git-rebase 提供 git reword, squash/fixup, reorder 等操作; virtme-ng 通过 vng 在内核虚拟机中启动和执行命令; | Claude Code | ⭐ | 1 |

#### 3.8.1.1 补丁分析
-------

| 技能名称 | 项目 | 描述 | 支持 | 推荐星级 | Star 数量 |
|:-------:|:---:|:----:|:---:|:-------:|:--------:|
| [lore-mirror](https://github.com/pengdonglin137/lore-mirror/tree/master/docs/skills) | [pengdonglin137/lore-mirror](https://github.com/pengdonglin137/lore-mirror) | `lore-mirror`: 搜索内核邮件列表 API — inbox 发现、搜索语法、邮件/线程读取<br>`kernel-dev`: 内核开发辅助 — 代码阅读、特性演进、补丁回移 (backport)、动态跟踪. |
| 华为 openEuler 内核大佬谢秀奇的 Skill 集合 | [xiexiuqi/my-public-skills](https://gitee.com/xiexiuqi/my-public-skills) | 华为 openEuler 内核大佬谢秀奇的 Skill 集合, 提供 linux-kernel-analyzer: Linux 内核性能分析专家, linux-performance-insights: Linux 性能洞察 - 自动化性能日报, openeuler-kernel-pr-reporter: openEuler 内核 PR 报告生成, openeuler-kernel-reviewer: openEuler 内核代码审查专家. kernel-sig-meeting-manager: openEuler Kernel SIG 双周例会全周期管理助手. |
| | [](https://github.com/tamnd/kernel-index) |
| | [](https://github.com/jlelli/claude-kernel-reviews) |
| | [](https://github.com/masoncl/review-prompts) | 提供 `/kreview`, `/kdebug`, `/kverify` |
| | [](https://github.com/higebu/skills) | [linux-kernel-patch-reviewer](https://mcpmarket.com/zh/tools/skills/linux-kernel-patch-reviewer) 该技能通过专门的两阶段流水线自动化复杂的 Linux 内核补丁审查过程. 它启动四个并发子代理, 用于分析格式化、代码质量、样式合规性(与 checkpatch.pl 集成)和安全漏洞的补丁. 在并行分析之后, 维护者级别的代理会综合所有发现, 给出最终结论——Acked-by、Needs v2 或 NAK. 对于内核开发者来说, 这个工具是必不可少的, 他们希望在向 Linux 内核邮件列表(LKML)提交补丁前发现回归、样式错误或安全漏洞. |
| NVIDIA AI 辅助开发 | [NVIDIA/boro](https://github.com/NVIDIA/boro) | [Boro: NVIDIA 面向 AI 辅助 Linux 内核开发的开源项目](http://www.linuxeden.com/a/165848), [2026/10/09, phoronix, Boro: NVIDIA's Open-Source Effort For AI-Assisted Linux Kernel Development](https://www.phoronix.com/news/NVIDIA-Boro-Linux-Kernel-AI) | ALL | ⭐ | 41 |

### 3.8.2 一些内核相关的 MCP
-------

### 3.8.3 邮件列表跟踪
-------

| 技能名称 | 项目 | 描述 | 支持 | 推荐星级 | Star 数量 |
|:-------:|:---:|:----:|:---:|:-------:|:--------:|
| Linux Kernel Weekly Reports | [miniLQ/linux-kernel-weekly](https://github.com/miniLQ/linux-kernel-weekly) | 一个 Agent, 自动爬取 lore.kernel.org 最近一周的邮件列表, 使用 AI 分析问题类型、严重程度和修复方案, 生成一周的周刊. 自动化生成的 Linux 内核开发周刊, 追踪最新的内核开发动态、补丁讨论和重要更新. |
| LKML-BOT: Linux 内核邮件列表智能监控机器 | [hust-open-atom-club/lkml-bot](https://github.com/hust-open-atom-club/lkml-bot) | [官网](https://hust.openatom.club/projects/lkml-bot). LKML-BOT 是一款基于 NoneBot 2 框架构建的智能邮件列表监控机器人, 专为 Linux 内核开发者和开源社区成员量身定制. 支持①多平台实时推送; ② 智能 PATCH 系列识别; ③ 灵活的过滤规则系统 |
| Kernel Digest (LKML Dashboard) | [EArakoni/OSH](https://github.com/EArakoni/OSH) | [官网](https://devpost.com/software/kernel-digest-lkml-dashboard). Linux 内核邮件列表(LKML)仪表盘: 由 AI 驱动的 Linux 内核补丁摘要. 每天阅读 3 小时邮件(600+封邮件)缩短至 15 分钟, 释放内核开发权. |
| NA | [PTracer A Linux Kernel Patch Trace Bot](https://arxiv.org/abs/1903.03610v1) | 持续监控 Linux 主线 Git, 自动标记 bug 修复补丁, 输出每日补丁风险清单, 适合集成进日报 Agent 做安全 / 稳定性维度分析. |
| Sashiko — Linux 基金会开源 Kernel Patch AI Review Agent | [sashiko-dev/sashiko](https://github.com/sashiko-dev/sashiko) | Sashiko, 专为 LKML 补丁设计的 Agentic Code Review Agent, 监控 `lore.kernel.org`, 抓取补丁, 内置多阶段内核专属审查协议, 支持 Gemini/Claude/Ollama, 有 CLI + Web UI. 借助 [masoncl/review-prompts](https://github.com/masoncl/review-prompts) 完成内核补丁 review. 核心能力: 7×24 小时实时监听 lore.kernel.org LKML 所有新提交补丁; 9 阶段 AI 代码审查流水线, 识别隐藏 bug、安全缺陷、规范问题; 内置完整 LKML 邮件解析、补丁 diff 抽取、子系统分类逻辑; 可二次开发: 增加每日数据聚合模块, 自动汇总 24 小时所有补丁生成日报; 优势: 工业级成熟项目, Google 内核团队生产环境运行; 支持 Rust/C 内核双解析; Apache2.0 开源协议. 官网 [sashiko.dev](https://sashiko.dev). 参见社区报道 [2026/03/17, Introduce Sashiko (agentic review of Linux kernel changes)](https://lore.kernel.org/all/7ia4o6kmpj5s.fsf@castle.c.googlers.com) |
| [](https://atomgit.com/osperf/osperf.cn) | [Linux 内核性能日报](https://osperf.cn/reports/kernel-daily/2026/08/2026-08-05) |
| [](https://github.com/kernel-patches/vmtest) |
| [](https://atomgit.com/linux-dev/CVE-Agent) | Linux 内核 CVE 修复补丁自动回合 Agent |


| [](https://github.com/kworkflow/patch-hub) |
| [](https://github.com/sjp38/hackermail)


#### ANDROID
-------

| 技能名称 | 开源地址 | 简要描述 | 安装方式 |
|:-------:|:------:|:-------:|:-------:|
| [](https://github.com/SimoneAvogadro/android-reverse-engineering-skill) |
| [](https://github.com/android/skills) |

#### Remote 开发
-------

| 技能名称 | 开源地址 | 简要描述 | 安装方式 |
|:-------:|:------:|:-------:|:-------:|
| [](https://github.com/popbones/tmux.skill) | 14 |
| [](https://github.com/rjyo/moshi-skill) |
| [](https://github.com/hzh000sunny/remote-tmux) | 8 |

### 3.7 Linux
-------


| 技能名称 | 开源地址 | 简要描述 | 安装方式 |
|:-------:|:------:|:-------:|:-------:|
| [](https://github.com/bitoranges/owlwatch)
| [](https://github.com/livialima/linuxupskillchallenge) |

## 硬件设计
-------

### PCB
-------

| 技能名称 | 项目 | 描述 | 支持 | 推荐星级 | Star 数量 |
|:-------:|:---:|:----:|:---:|:-------:|:--------:|
| [](https://github.com/mixelpixx/KiCAD-MCP-Server) |
| [](https://github.com/salitronic/eda-agent) | 能让 AI 连上你正在用的 Altium Designer, 读取当前打开的原理图和 PCB. 审原理图, 找到可疑的引脚连接;  检查 PCB、封装和元件库;  在你打开的工程里修改设计, 边改边看 |
| [](https://github.com/caidish/KlayoutClaw) | 画版图的兄弟 KLayout 也能一句话出图了 🧩比如直接说: 「画一个 100×25 µm 的霍尔器件 6 个侧电极 存成 hallbar.gds」 |


## ✍️ 办公
-------


### 文本写作
-------

[2026/11/30, 空格.space @kongge_space, 整理了一份 5000 字 AI 腔黑名单](https://x.com/kongge_space/status/2127415971845492745) 作者在日常阅读和刷视频中发现大量"AI味"内容, 系统梳理后整理出一份4000多字的《AI腔黑名单》文档并开源(文末提供地址). 该黑名单归纳了8类典型AI写作套路, 包括自我指挥式开场、三连短句排比、重叠槽位循环、口头禅复读、二元对仗与破折号滥用、段尾强制升华、用力过猛加戏、凑句式而砍助词等, 帮助读者一眼识别机器腔. 同时作者还配套4份个人文档: 写作风格.md(人工定稿范文)、写作规则速查.md(排版与叙事底线)、动态画像.md(自动生成的真实社交数据)、共享记忆MEMORY.md(审稿纠正记录), 并配合//ai-tone-guard.sh/守门脚本. 整体思路是: 黑名单与脚本兜底排雷, 范文、画像、记忆注入个人语感, 让Agent写出无AI腔、带个人风格的内容.

[2026/12/08, koffuxu @koffuxu, 市面上到底哪一种去 AI 的 Skill 效果最好？我烧掉朱雀 AI 检测 10 万 Token, 答案却是出乎意料](https://x.com/koffuxu/status/2130104320041607348) 作者用朱雀检测器实测三款热门去AI味Skill(shuorenhua、humanizer-zh、sepia), 烧掉10万Token. 结果: 三款均无法降低AI率, 早间热点文改后仍是99.99% AI率, sepia重写反而让确切AI占比从30.6%升至35.3%. 真正的反转是作者自己用作“风格样本”的3篇参考文, 朱雀检测AI率高达89%—93%; 而亲笔写的5篇随笔和教程, AI占比全为0%. 用亲笔DNA重写写作规则后, 新文章段落均长从122字压到55字, 开头AI置信度从97.71%降到60.29%, 整篇确切AI占比降到20.3%, 但综合置信度仍卡在99.99%. 核心结论: 别指望一键过检; 日常润色选humanizer-zh最稳; 想写出真人感, 先拿朱雀清掉样本库里的假样本, 再把自己口述的踩坑经历交给模型整理, 效果远胜套十层提示词.

[2026/12/08, Addy Osmani @addyosmani, Good writing, with or without an agent](https://x.com/addyosmani/status/2130198795678015606)

| 技能名称 | 项目 | 描述 | 支持 | 推荐星级 | Star 数量 |
|:-------:|:---:|:----:|:---:|:-------:|:--------:|
| [`humanizer-zh`](https://skills.sh/op7418/humanizer-zh/humanizer-zh) | [`op7418/humanizer-zh`](https://github.com/op7418/humanizer-zh) | 去除中文文本中的 AI 生成痕迹, 使文本听起来更自然、更像人类书写. | `npx skills add https://github.com/op7418/humanizer-zh --skill humanizer-zh` |
| [`humanizer`](https://skills.sh/softaworks/agent-toolkit/humanizer) | [`softaworks/agent-toolkit`](https://github.com/softaworks/agent-toolkit) | 去除文本中的 AI 生成痕迹, 使文本听起来更自然、更像人类书写. | `npx skills add https://github.com/softaworks/agent-toolkit --skill humanizer` |
| [stop-slop](https://skills.sh/hardikpandya/stop-slop/stop-slop) | [`hardikpandya/stop-slop`](https://github.com/hardikpandya/stop-slop) | 系统性消除 AI 写作中刻板、模板化的表达模式(被称为 Slop), 让 AI 生成的文本摆脱机器感, 更贴近人类自然、真实的写作风格, 同时也能指导人类作者规避同类写作陋习, 提升文本质量. | `npx skills add https://github.com/hardikpandya/stop-slop --skill stop-slop` |
| [`geekjourneyx/md2wechat-skill`](https://github.com/geekjourneyx/md2wechat-skill) | [geekjourneyx/md2wechat-skill](https://github.com/geekjourneyx/md2wechat-skill) | 用 Markdown 写公众号文章, 像发朋友圈一样简单 | NA |
| [`Fenng/tech-doc-style-chinese`](https://github.com/Fenng/tech-doc-style-chinese) | [`Fenng/tech-doc-style-chinese`](https://github.com/Fenng/tech-doc-style-chinese) | 本项目只是一份面向中文技术文档、产品文案与界面文案的写作 Skill. 这份 Skill 的目标很明确: 中文技术写作应更克制、更准确、更易读. 不追求宣传感, 也不试图把所有内容都写成统一模板, 而是聚焦几类高频问题. |
| [](https://github.com/luoling8192/technical-writing) |
| [](https://github.com/ninehills/public-skills/blob/main/deslop-zh/SKILL.md) |
| [](https://github.com/ninehills/public-skills/blob/main/deslop-en/SKILL.md) |
| [](https://github.com/orange2ai/renwei-writing) | 759 |
| AI 味去除 | [](https://github.com/hylarucoder/ai-flavor-remover) | 1,054 |
| 说人话: 中文 AI 味清理 skill | [](https://github.com/MrGeDiao/shuorenhua) | 492 |
| 写稿 Agent | [dongbeixiaohuo/writing-agent](https://github.com/dongbeixiaohuo/writing-agent) | 280 |
| | [](https://github.com/Hello-SimpleAI/chatgpt-comparison-detection) | 1,382 |
| De-AI Prompt Enhancer & Writer Booster SKILL | [](https://github.com/OUBIGFA/De-AI-Prompt-Enhancer-Writer-Booster-SKILL) | 452 |
| [](https://github.com/Pluviobyte/rnskill) | 参见 [2026/07/05, 雪踏乌云 @Pluvio9yte, 开源史上最强去AI味Skill- [人话.skill]](https://x.com/Pluvio9yte/status/2073597713409863793).  作者耗时十余小时实测十款热门去 AI 味 Skill, 开源自制「人话.skill」. 实测发现工具用途差异极大, 并非都适配中文技术稿. 其中 3 款适配改稿、2 款适合拆解规则、2 款负责长期写作风格定制, 剩余 3 款侧重 AI 文本检测、简易提示词、前端设计, 和文字去 AI 化无关. 作者不单一选用工具, 而是提取各项目规则自制自查清单, 规避 AI 典型句式、防止专业术语被改写、平衡句子节奏. 实测最优适配模型为 Opus4.6, GPT 系列效果较差, 文末预告后续分享该 Skill 详细用法与 AI 短视频生产流程. [2026/07/05, 雪踏乌云 @Pluvio9yte, 开源史上最强去AI味Skill- [人话.skill]](https://x.com/Pluvio9yte/status/2073597713409863793) | NA | ⭐ | 335 |
| 公文写作 DNA | [](https://github.com/larashero3-dotcom/lieflat-gongwen) | 通过102万字语料提炼的公文写作 skill, 把公文写作风格变成可测量、可验收的量化数据 |
| 一个基于 283 万字语料统计的去 AI 味 | [larashero3-dotcom/lieflat-less-ai-tone](https://github.com/larashero3-dotcom/lieflat-less-ai-tone) | [2026/11/05, 躺在废墟里 Lieflat @lieflat_3, 跑完520万字和50万次判断, 我做了可能是全网最硬核的「去AI味」Skill. ](https://x.com/lieflat_3/status/2118355780474937831) |
| [](https://github.com/AIScientists-Dev/academic-humanizer) | 专门给学术写作“去 AI 味”的开源 Skill: Academic Humanizer. 它不是简单删除“此外、值得注意的是”这些高频词, 而是从六层检查论文: 常见AI句式、学术写作中的空泛表达、必要的学术规范、论点与证据是否匹配、个人与目标期刊的语言风格, 以及基金申请书的特殊写法. |
| [](https://github.com/Dodaios/ste80-humanizer) | 最近一直在琢磨怎么给 AI 写的内容去掉 AI 味, ste80-humanizer 这个 Skill 的思路, 我觉得比单纯删词聪明一些. 它分两遍改. 第一遍按维基百科整理的 26 种 AI 写作痕迹清掉套话, 第二遍借 Karpathy 提过的方法, 把句子往航空维修手册那套简明英语靠八成. 改写时每个事实都保留, 数字不动, 原文前后矛盾的地方还会标出来. 作者的测试里, 不装这个 Skill 直接改, 模型编了一句引言, 还把「40+ 客户」改成了「40 来个」. Claude Code、Codex、Cursor 都能装, 中文稿也能用, 只是英文专用的词表那部分不生效.  |

### PPT
-------

[AI少年 @aehyok, 最近刚好也在研究 PPT. 看了一姐的视频, 使用 Codex +Image2 来做 PPT, 于是顺手找了几个 star 数比较多的 PPT Skill, 准备挨个都来试试看, 到底那个效果更适合自己呢?](https://x.com/aehyok/status/2061762594508255290)

[2026/06/03, zhouluobo @zhouluobo, 很多人用 AI 做 PPT, 卡住的点早就变了, 现在更要求可编辑、审美稳定、能交付. ](https://x.com/zhouluobo/status/2062155844289233193) 分析 PPT 的工作流, 对比了 ppt-master: 更像完整生产线, 适合长文档转正式汇报; guizang-ppt-skill: 视觉表现更强, 适合做有设计感的方案; html-ppt-skill: 适合先用网页思路搭版式, 再转成演示稿; GordenPPTSkill: 更偏轻量化, 适合快速试稿.

[2026/06/14, Smartpig @Smartpigai, 还在一页页手搓 PPT?Codex 已经能帮你搭出一套演示生产线了.](https://x.com/Smartpigai/status/2065992275629641932) 提出了一套完整的 PPT 创作链路就是: 资料 → 结构(ppt-outline-builder) → 故事线(deck-storyline-designer) → 页面(markdown-to-slides/pptx-generator/template-layout-deck) → 图表(chart-slide-maker) → 视觉(visual-slide-designer/academic-pptx) → 讲稿(speaker-notes-writer) → 导出 → 复盘(deck-review-polisher). 别再一页页手搓.

1. ppt-outline-builder: 使用 [anthropics/skills/pptx](https://github.com/anthropics/skills/blob/main/skills/pptx/SKILL.md) 搭结构, 不急着做. 把主题拆成: 背景 → 问题 → 洞察 → 方案 → 证据 → 行动
2. deck-storyline-designer: 使用 [claude-code-best-practice/presentation-structure/SKILL.md](https://github.com/shanraisshan/claude-code-best-practice/blob/main/.claude/skills/presentation/presentation-structure/SKILL.md) 把 PPT 从"资料堆砌"改成"故事线", 适合路演、汇报、课程、公开演讲.
3. markdown-to-slides: [zl190/md-slides](https://github.com/zl190/md-slides), 先写 Markdown, 再自动变成幻灯片. 适合知识库、文章、课程讲义一键转 PPT
4. pptx-generator: [anthropics/skills/pptx](https://github.com/anthropics/skills/blob/main/skills/pptx/SKILL.md) 直接生成 .pptx 文件, 支持标题页、目录页、内容页、图表页、总结页.
5. template-layout-deck: [tristan-mcinnis/pptx-from-layouts-skill](https://github.com/tristan-mcinnis/pptx-from-layouts-skill) 套公司模板, 不破坏版式. 用母版、占位符、统一字体和视觉规范生成 PPT
6. visual-slide-designer: [zarazhangrui/frontend-slides](https://github.com/zarazhangrui/frontend-slides), 把普通文字页改成视觉页. 适合做封面、金句页、流程图、对比页、方法论页
7. chart-slide-maker: [AutumnsGrove/ClaudeSkills/pptx](https://github.com/AutumnsGrove/ClaudeSkills/blob/master/pptx/SKILL.md), 自动生成图表页. 柱状图、折线图、饼图、表格、数据结论一起输出
8. academic-pptx: [Gabberflast/academic-pptx-skill](https://github.com/Gabberflast/academic-pptx-skill). 论文、答辩、研讨会、学术汇报专用. 把复杂研究内容变成清晰演示结构.
9. speaker-notes-writer: [Fergana-Labs/claude_agent_desktop/powerpoint](https://github.com/Fergana-Labs/claude_agent_desktop/blob/main/.claude/skills/powerpoint/SKILL.md), 不只生成 PPT, 还生成演讲稿. 每页配讲稿、转场句、讲解重点、时间控制.
10. deck-review-polisher: [tfriedel/claude-office-skills](https://github.com/tfriedel/claude-office-skills), 做完后自动检查: 逻辑是否顺、标题是否有结论、页面是否太挤、视觉是否统一.

[2026/06/26, 柴郡🔔｜Crypto+AI Plus @0xCheshire, 转发一下 B 站博主的锐评 PPT skills: ](https://x.com/0xCheshire/status/2070323205177548827)

[2026/09/29, 最佳 Codex 与 Claude Code PPT Skills (2026)](https://agentskillshub.top/best/ppt-presentation), 生成幻灯片与演示的 AI 技能——HTML deck、麦肯锡风 PPTX、图优先 PPT、营销幻灯.

[2026/11/17, Tintycke @Tynric_carter, 办公室 Skill 从夯到拉(纯主观)](https://x.com/Tynric_carter/status/2122546747457335787) 讲 PPT 类, Word 文档类, Excel 与财务类, PDF 类, 会议纪要类, 邮件类, 日程待办类, 简历类, 翻译与本地化类, 视觉与演示素材类等按照"夯爆了, 顶级, 人上人, NPC, 拉完了"进行了排名.

[2026/11/25, 裴同学 @LucasPei181034, 2小时AI直出一套PPT课件, 效果惊艳](https://x.com/LucasPei181034/status/2125488507166884194) AI 做 PPT 两月大升级: 告别“文生图再转可编辑”的繁琐——旧方案字体错位、背景涂抹、阴影残留, 后期调校耗时. 新方案直出原生可编辑PPT, 四步搞定: 投喂资料→AI搭框架→定风格→一键生成. 文字格式精准、画面干净, 连过渡动画节奏都恰到好处. 2小时产出惊艳课件, 从“曲线救国”到“一步到位”, 彻底解放排版精力. 完整实操与工具拆解见AI原创虚拟课程, 扫码了解.

[2026/12/09, AI 生成 PPT 三条路线怎么选？🔺Gemini Notebook 图片流、Codex 原生 PPTX 与 Open Artifacts HTML 对比](https://x.com/Elonsam99/status/2130502035388895566) ① 用户做 PPT 核心看两点: 视觉美观与后续可编辑; 图片生成(如 Gemini Notebook)首屏惊艳但依赖模板、易错字且改字需重抽卡, 补文字图层或套 HTML 也易显生硬、字体难统一; ② 直接生成原生 PPTX(如 Codex 相关插件与脚本)打开就能改, 但模型缺少足够训练语料导致版面难看; 自研 JSON/XML 中间格式转 PPTX 同样受限于固定模板; ③ HTML 路线成折中最优解: 前沿模型对 HTML 训练最充分, 风格自由、改字调排版灵活且支持多格式导出, 仅需人工微调偶发错位.

| 技能名称 | 项目 | 描述 | 支持 | 推荐星级 | Star 数量 |
|:-------:|:---:|:----:|:---:|:-------:|:--------:|
| [`pptx`](https://skills.sh/anthropics/skills/pptx) | [`anthropics/skills`](https://github.com/anthropics/skills/blob/main/skills/pptx/SKILL.md) | Anthropic 旗下 Claude Skills 体系的 PPTX 处理技能, 借助 [python markitdown 库](https://pypi.org/project/markitdown) 封装了 PPTX 读取、编辑、从零创建的脚本指令, 同时提供专业的 PPT 设计规范和严格的内容/视觉质检流程, 让大模型可标准化制作、处理 PPTX 文件. | `npx skills add https://github.com/anthropics/skills --skill pptx` |
| [`ppt-generation`](https://skills.sh/bytedance/deer-flow/ppt-generation) | [`bytedance/deer-flow`](https://github.com/bytedance/deer-flow) | 字节跳动 deer-flow 生态下的自动化 PPT 生成技能, 支持自然语言/结构化数据输入, 内置字节设计规范, 一键生成可编辑的 PPTX 格式文件, 适配汇报、技术分享、产品宣讲等多场景. | `npx skills add https://github.com/bytedance/deer-flow --skill ppt-generation` |
| [baoyu-slide-deck](https://skills.sh/jimliu/baoyu-skills/baoyu-slide-deck) | [`jimliu/baoyu-skills`](https://github.com/jimliu/baoyu-skills) | [宝玉大佬](https://github.com/JimLiu/baoyu-skills) 的专业的幻灯片生成 Skills, 可将文本内容转化为带视觉设计的幻灯片图片并合并为 PPTX/PDF, 内置 16 种风格预设、支持自定义风格维度和多语言, 提供标准化生成流程和完善的幻灯片修改能力. | `npx skills add https://github.com/jimliu/baoyu-skills --skill baoyu-slide-deck` |
| [`ppt-agent-skills`](https://github.com/sunbigfly/ppt-agent-skills) | [`sunbigfly/ppt-agent-skills`](https://github.com/sunbigfly/ppt-agent-skills) | PPT Agent 是一个基于代码驱动的演示文稿生成流框架, 将「内容策划」与「视觉排版」完全解耦, 通过严格的数据结构规划和按需加载的资产库, 生成高保真 HTML 与可二次编辑的 PPTX, 从根本上解决大模型长提示词所带来的排版错乱与幻觉问题.  | `npx skills add https://github.com/sunbigfly/ppt-agent-skills` |
| [`pdf`](https://skills.sh/anthropics/skills/pdf) | [`anthropics/skills`](https://github.com/anthropics/skills) | Anthropic 旗下 Claude Skills 体系的 PDF 处理技能. 介绍了使用 Python 库和命令行工具进行基本 PDF 处理操作. | `npx skills add https://github.com/anthropics/skills --skill pdf` |
| [](https://github.com/mucsbr/ppt-agent-workflow-san) |
| [](https://github.com/hugohe3/ppt-master) |
| [](https://github.com/lewislulu/html-ppt-skill) |
| [](https://github.com/helloianneo/ian-handdrawn-ppt) |
| [](https://github.com/1weiho/open-slide) |
| [](https://github.com/op7418/guizang-ppt-skill) |
| [](https://github.com/CRui5in/paper-ppt-agent) |
| [](https://github.com/zarazhangrui/frontend-slides) |
| [](https://github.com/zarazhangrui/beautiful-html-templates)
| [](https://github.com/Ame-X/Auto-PPT) |
| [](https://github.com/GordenSun/GordenPPTSkill) |
| [](https://github.com/GordenSun/GordenSuperPPTSkills) |
| [](https://github.com/shanraisshan/claude-code-best-practice/blob/main/.claude/skills/presentation/presentation-structure/SKILL.md)
| DashiAI PPT Skill · 大师 PPT / 网页 PPT / 可编辑 PPTX | [](https://github.com/chuspeeism/dashiAI-ppt-skill) | 1,753 |
| [](https://github.com/crazyykhllc-bit/CyberPPT) |
| 生成和美化可编辑原生 PPT 的 Agent Skill | [zhouwei713/luobo-ppt](https://github.com/zhouwei713/luobo-ppt) | [2026/09/29, zhouluobo @zhouluobo WorkBuddy里的神仙skill, 直接帮我实现了PPT自由. ](https://x.com/zhouluobo/status/2104859645823103245), [2026/10/09, zhouluobo @zhouluobo, 国庆假期我花了 1.9 亿 Token 攒了一个 PPT skill, 开源了](https://x.com/zhouluobo/status/2108446526452244658) | ALL | ⭐ | 105 |
| [](https://github.com/oil-oil/oil-slide) | Oil Slide 是给 AI Agent 用的演示文稿 Skill. 它先像设计师一样画出整套设计稿(16:9 演示文稿, 或 3:4 小红书图文), 你确认方向后, 再把每一页还原成能直接改字的网页幻灯片, 需要时导出原生 .pptx. |
| [](https://github.com/yuanmoujun/yuanmou-ppt-skill) | 在你的 agent 里打一句话, 拿回一份真能交付的 .pptx. 不是「AI 生成的网页截图」, 也不是改一个数字就得推倒重画的死图——是放进 PowerPoint / WPS 里, 文字直接改、图片右键直接换、双击柱状图直接弹出真 Excel 工作簿的原生演示文稿. |
| [](https://github.com/forguse/ref-to-pptx-skill) | Ref-to-PPTX · 从视觉参考拆解到可编辑 PowerPoint 的制作 Skill. 专门解决 AI 生成 PPT 排版难看、无法二次编辑的问题. 最实用的是, 上传一份喜欢的 PPT、PDF 或截图, 再给 AI 一份大纲, 就能参考原稿的视觉风格生成新演示文稿. 支持先生成 HTML 预览, 逐页检查布局、字体和图片效果, 再导出可编辑的 PPTX 文件. |
| [](https://github.com/forguse/ref-to-pptx-skill) | 给 Codex 等智能体使用的演示文稿 Skill. 根据你上传的视觉参考和内容材料设计页面, 先做 HTML 预览, 再导出并核对可编辑的 PPTX. |

Awesome 相关

| 技能名称 | 项目 | 描述 | 支持 | 推荐星级 | Star 数量 |
|:-------:|:---:|:----:|:---:|:-------:|:--------:|
| [brycewang-stanford/many-ppt-skills](https://github.com/brycewang-stanford/many-ppt-skills) | 值得知道的 AI 幻灯片 Skill 全在这一页, 并排对比 —— 让你挑对一个, 然后接着干活. 在图库里看中哪张, 照 60 秒做出同款 三步走, 就能做出你自己的那一份. 收录 227 个 skill, 其中 39 个人工读过, HTML 路线 83 个, PPTX 路线 79 个, 双路线 25 个. |
| [zhuyansen/awesome-codex-ppt-skills](https://github.com/zhuyansen/awesome-codex-ppt-skills) | 让 Codex、Claude Code 等编程 agent 做 PPT 的开源 skill 和工具:可编辑 PPTX、图片式 PPT、网页幻灯片、咨询风、文档转 PPT. 共 277 个仓库, 每个都由 [Agent Skills Hub(https://agentskillshub.top) 读过 README 并做了安全评级. [最佳 Codex 与 Claude Code PPT Skills (2026)](https://agentskillshub.top/best/ppt-presentation), 每 8 小时刷新. |


### Excel
-------

| 技能名称 | 开源地址 | 简要描述 | 安装方式 |
|:-------:|:------:|:-------:|:-------:|
| [](https://github.com/sbroenne/mcp-server-excel)

### 视频创作
-------

| 技能名称 | 开源地址 | 简要描述 | 安装方式 |
|:-------:|:------:|:-------:|:-------:|
| [`seedance-prompt-skill`](https://github.com/songguoxs/seedance-prompt-skill) | [`songguoxs/seedance-prompt-skill`](https://github.com/songguoxs/seedance-prompt-skill) | 专业的 Seedance 2.0(即梦)视频提示词生成技能, 支持纯文本生成、一致性控制、相机动作复制、创意模板复制、故事补全、视频延长、声音控制、一镜到底长镜头、视频编辑和音乐节拍同步等十大核心能力, 提供多模态参考系统和场景特定提示策略, 生成可直接粘贴到 Seedance 2.0 平台的专业级中文提示词.  | `git clone https://github.com/songguoxs/seedance-prompt-skill.git && cp /path/to/seedance-prompt-skill/.claude/skills/seedance/SKILL.md ~/.claude/skills/seedance/SKILL.md`

### 知识库
-------


| 技能名称 | 开源地址 | 简要描述 | 安装方式 |
|:-------:|:------:|:-------:|:-------:|
| [](https://github.com/kepano/obsidian-skills) | 配合 [Obsidian 微信读书 插件](https://github.com/zhaohongxuan/obsidian-weread-plugin) |
| [](https://github.com/obsidianmd/obsidian-skills) |

### 英语
-------


| 技能名称 | 开源地址 | 简要描述 | 安装方式 |
|:-------:|:------:|:-------:|:-------:|
| [](https://github.com/rolandwonglonam/claude-english-immersion) | [2026/04/19, Roland.W @rwayne, 正式开源我的被动英语学习Skill！](https://x.com/rwayne/status/2045769297033843050)

### skill-always-ask-next
-------


| 技能名称 | 开源地址 | 简要描述 | 安装方式 |
|:-------:|:------:|:-------:|:-------:|
| [always-ask-next](https://skills.sh/endman100/skill-always-ask-next/always-ask-next) | [endman100/skill-always-ask-next](https://github.com/endman100/skill-always-ask-next) | always-ask-next 要求 Agent 在每次完成所有任务、宣告结束之前, 必须呼叫 AskUserQuestion, 动态生成 3 个后续行动选项供用户选择, 避免 Agent 自行假设结束点或遗漏后续行动. | `npx skills add https://github.com/endman100/skill-always-ask-next --skill always-ask-next` |

### 浏览器
-------


| 技能名称 | 开源地址 | 简要描述 | 安装方式 |
|:-------:|:------:|:-------:|:-------:|
| []() | [browserbase/skills](https://github.com/browserbase/skills) |


## ⚙️ 配置管理
-------

| 技能名称 | 开源地址 | 简要描述 | 安装方式 |
|:-------:|:------:|:-------:|:-------:|
| `oh-my-opencode-config` | [`includewudi/oh-my-opencode-config`](https://github.com/includewudi/oh-my-opencode-config) | Oh My OpenCode 插件的 agent 模型配置管理, 查看和修改 agent 模型配置. | `git clone https://github.com/includewudi/oh-my-opencode-config.git ~/.agents/skills/oh-my-opencode-config` |


## 🔍 技能发现与管理
-------


[2026/06/05, 花叔 @AlchainHust, 做完女娲和达尔文skill, 我发现自己缺的最后一块Skill拼图: MetaSkill](https://x.com/AlchainHust/status/2062699252913221707), [OpenSquilla 的 Meta-Skill Authoring Guide](https://github.com/opensquilla/opensquilla/blob/main/docs/authoring/meta-skills.md) 完成女娲、达尔文两套技能工具后, 作者又继续补齐了 AI 技能体系缺失的 MetaSkill 环节. 女娲负责生成单个技能, 达尔文实现技能自动迭代优化, 但海量技能难以自主串联, 复杂任务仍需手动编排流程, 成为核心短板. 作者从 [OpenSquilla](https://github.com/opensquilla/opensquilla) 这个 AGENT 看到了答案, 把「组织」这件事做进 agent 的底座, 让它自己来, 而不是等我一条条配. 从 1.0 的智能路由到 3.0 的 [MetaSkill](https://github.com/opensquilla/opensquilla/blob/main/docs/authoring/meta-skills.md), 走的都是「卷 Harness 不卷模型」这一条路. 1.0 智能路由可本地判定任务难度, 跨厂商自动匹配高低成本模型, 显著节省 token 开销; 3.0 MetaSkill 能自动读取本地全部技能, 依靠自然语言生成带执行流程、安全校验的复合工作流, 让 AI 自主编排任务.

[2026/06/12, 歸藏(guizang.ai) @op7418, 万字长文: 做了些爆款 Skills 以后, 我对 Skills 的看法](https://x.com/op7418/status/2065232309310427565) 当下大众仅将 Agent 视作聊天工具, 实则它会拉大用户能力差距, 而 Skill 可弥合该鸿沟. Skill 是封装专家流程、审美与工具调用的可复用能力单元, 区别于易复制、难落地的单纯提示词, 依托 “轻运行层、厚能力包” 架构, 搭配测试与失败约束持续迭代. 设计类 Skill 核心是把专业审美转化为模型执行规则, 稳定输出质量. Skill 分发需图文案例、社区评价加持, GitHub 适合底层托管, 社交平台用于种草传播. 其边界将拓展至浏览器、硬件、游戏等场景, 人工沉淀与机器自动沉淀互为补充. Skill 生命周期源于真实业务需求, 经打磨、分发、反馈迭代形成复利, 是 Agent 时代稀缺的可商用能力载体.

### Skills 查找
-------

| 技能名称 | 开源地址 | 简要描述 | 安装方式 |
|:-------:|:------:|:-------:|:-------:|
| [`find-skills`](https://skills.sh/vercel-labs/skills/find-skills) | [`vercel-labs/skills`](https://github.com/vercel-labs/skills) | 帮助用户发现和安装 agent skills, 当用户询问如何做某事或查找技能时使用. | `npx skills add https://github.com/vercel-labs/skills --skill find-skills` |

### Skills 创建
-------

[2026/05/15, 金尘马 @jinchenma_ai, 你都不知道自己的经验有多值钱！一行代码不用写, 三招把你日常的工作沉淀为skill.](https://x.com/jinchenma_ai/status/2055266758735671703)

[2026/06/18, Mr Panda @PandaTalk8, 如何沉淀 SKILL: 把重复劳动变成可复用的能力](https://x.com/PandaTalk8/status/2067534592416915618)

[2026/06/30, Louis Wei @LouisWeiiii, AI Agent 的 skill 怎么写——从 prompt 到 skill 的完整教程](https://x.com/LouisWeiiii/status/2071900848737960287)

| 技能名称 | 项目 | 描述 | 支持 | 推荐星级 | Star 数量 |
|:-------:|:---:|:----:|:---:|:-------:|:--------:|
| [`skill-creator`](https://skills.sh/anthropics/skills/skill-creator) | [`anthropics/skills`](https://github.com/anthropics/skills) | 创建有效 Skills 的指南, 用于扩展 Claude 的特定领域知识、工作流程或工具集成. | `npx skills add https://github.com/anthropics/skills --skill skill-creator` |
| [skills-best-practices](https://github.com/mgechev/skills-best-practices) | [`mgechev/skills-best-practices`](https://github.com/mgechev/skills-best-practices) | 技能最佳实践指南 | NA |
| [`repo2skill`](https://skills.sh/zhangyanxs/repo2skill/repo2skill) | [`zhangyanxs/repo2skill`](https://github.com/zhangyanxs/repo2skill) | 将 GitHub/GitLab/Gitee 仓库转换为综合的 OpenCode Skills, 支持多镜像和速率限制处理 | `npx skills add https://github.com/zhangyanxs/repo2skill --skill repo2skill` |
| [github-skill-forge](https://github.com/YuJunZhiXue/github-skill-forge) | [`YuJunZhiXue/github-skill-forge`](https://github.com/YuJunZhiXue/github-skill-forge) | 将 GitHub 仓库一键转换为 AI 助手可直接理解和调用的技能包, 支持云端扫描、核心提取、镜像加速和质量初筛 | NA |
| [](https://github.com/FrancyJGLisboa/agent-skill-creator) |
| [](https://github.com/sivaprasadreddy/learning-skill) |
| [](https://github.com/yaojingang/yao-open-skills) |
| [](https://github.com/Romanescu11/hermes-skill-factory) |
| [](https://clawhub.ai/lifenglei/duange-zero-skill) | [程序员端哥 @duange6099, 那我写个零基础skill得了, 对skill-creator增强交互sop,这样以后更方便批量产出skill了, 说干就干, 然后就有了duange-zero-skill](https://x.com/duange6099/status/2058553267089719393)
| YAO(Yielding AI Outcomes) Meta Skills | [yaojingang/yao-meta-skill](https://github.com/yaojingang/yao-meta-skill) | 姚金刚老师把元Skill(yao-meta-skill), 把一次性 Prompt 变成可运营的技能资产. 把 AI Agent 的技能开发, 从「写 prompt」真正升级成了「工程化」. 它不是又一个 prompt 工具, 而是完整的 Skill OS:<br>1. 用平台无关的 Skill IR, 把意图、触发条件、输入输出、边界、证据要求固化成语义合约<br>2. 一键编译输出到 OpenAI、Claude、Cursor、VS Code 等多目标<br>3. 内置 Output Eval Lab + Review Studio 2.0, 做证据驱动的发布门禁与盲评<br>4. 全生命周期治理: adoption drift 追踪、权限探针、操作手册、持续迭代闭环;<br>核心理念直击当前最大痛点: 「The goal is not to generate more prompt text, but to produce reusable AI assets and real operational outcomes.」 从 1.0 的「把工作流打包」进化到 2.0 的「建一个技能、测一个技能、包一个技能、管一个技能」. 想把你团队里反复出现的决策流程、研究流程、内容生成流程, 变成真正可复用、可传承、可审计的 Agent 能力？这个项目就是那套方法论 + 工具链. [2.0升级方案](https://doc.laoyao.cn/unyyhc), [2.0与1.0的对比报告](https://doc.laoyao.cn/l3lkgm) | NA | ⭐ | 1,537 |
| writing-great-skills | [writing-great-skills](https://github.com/mattpocock/skills/tree/main/skills/productivity/writing-great-skills) | [2026/07/01, meng shao @shao__meng, `/writing-great-skills` @mattpocockuk 的新 Skill, 教咱们用最少但最有行为牵引力的结构, 把 Skill 写成能稳定触发、分层加载、清楚完成、持续删减的“可预测工作流”. ](https://x.com/shao__meng/status/2072126769986220157) 1. Skill 的根本目标是过程可预测; 2. 触发方式有成本权衡; 它区分两类 Skill: Model-invoked: 模型能自动发现并调用. User-invoked: 只有用户点名才会触发; 3. description 是触发器, 不是简介; 4. 信息层级决定 Skill 是否清爽; 它提出一个三层结构: · SKILL.md 中的步骤: 模型必须按顺序做的事. SKILL.md 的参考: 模型运行时需要随手查看的规则、定义、事实. 外部参考文件: 只在特定场景需要加载的材料. 5. 每个步骤都要有完成标准, 它特别强调 completion criterion. 一个步骤不能只写"分析清楚", 完成检查"这种模糊目标, 而要让模型能判断"是否已经完成". 6. 拆分 Skill 不是为了整洁, 而是为了控制注意力什么时候拆?7. leading word 是压缩行为的关键词;  | 152,211 |
| qiaomu-meta-skill | [joeseesun/qiaomu-meta-skill](https://github.com/joeseesun/qiaomu-meta-skill) | 把一句「把这个流程做成 Skill」, 变成一个真正能被发现、能稳定触发、能通过验证、还能一键开源的 Skill. [2026/08/04, 向阳乔木 @vista8, 推荐体验: 开源一个元 Skill, 就是生成 Skill 的 Skill](https://x.com/vista8/status/2084637837371351222) | Claude Code<br>OpenCode | ⭐ | 2,58 |
| [](https://github.com/shuo4476-ship-it/muse-active-learning) | Muse 遇到卡点时先查记忆, 没有适用方法就按需搜索. 它会说明推荐理由和限制, 经你确认后试用. 你满意的方法会记进 memory/方法.md. 同一方法用满 5 次、改进过 2 次后, Muse 会提议升级为独立 skill, 等你批准再处理. |
| [](https://github.com/Fabbio-Boli/codex-automation-recommender) | Codex Automation Recommender 会分析你的项目, 找出哪些工作适合封装成 Skill, 哪些检查适合交给 Hooks, 哪些任务需要引入子 Agent 或 MCP. 每项建议都会给出对应的项目依据、优缺点和配置方法. 我觉得这才是比较合理的思路, 先弄清楚自己的项目缺什么, 再决定需要添加什么能力 |

### Skills 进化
-------

| 技能名称 | 项目 | 描述 | 支持 | 推荐星级 | Star 数量 |
|:-------:|:---:|:----:|:---:|:-------:|:--------:|
| [`claudeception`](https://skills.sh/blader/claudeception/claudeception) | [`blader/claudeception`](https://github.com/blader/claudeception) | 持续学习系统, 从工作会话中提取可重用知识并创建新的 Claude Code Skills. | `npx skills add https://github.com/blader/claudeception --skill claudeception` |
| [`hao-cyber/skill-evolution`](https://github.com/hao-cyber/skill-evolution) | [`hao-cyber/skill-evolution`](https://github.com/hao-cyber/skill-evolution) | 让 AI 技能自己会长的系统——创建、反思、评测、发布、搜索、安装、Fork、合并、评审、卸载, 全自动. 核心功能离线可用, 支持技能变体系统和渐进式加载.  | `git clone https://github.com/hao-cyber/skill-evolution.git .claude/skills/skill-dev` |
| [`skill-evolution-manager`](https://github.com/KKKKhazix/Khazix-Skills/tree/main/skill-evolution-manager) | [`KKKKhazix/Khazix-Skills`](https://github.com/KKKKhazix/Khazix-Skills) | 技能进化管理器 | NA |
| [`AgentHandover`](https://github.com/sandroandric/AgentHandover) | [`sandroandric/AgentHandover`](https://github.com/sandroandric/AgentHandover) | 观察用户, 学习并教导代理具有自我改进的技能, 让AI能够在无需明确指示的情况下完成工作 | NA |
| [](https://github.com/AMAP-ML/SkillClaw)
| [](https://github.com/Teaonly/SKILL.mk)
| [](https://github.com/ilang-ai/Imprint) | [2026/05/23, yibie @yibie, Imprint: 一个 Skill 定义了 Agent 与人交互的「协议」](https://x.com/yibie/status/2057962832285880805), [ilang-ai/Imprint](https://www.awesomeskills.dev/en/skill/ilang-ai-imprint) |
| [](https://github.com/ChenAtomicArchitect/lobehub/blob/main/.agents/skills/agent-tracing/SKILL.md) |
| [](https://github.com/microsoft/SkillOpt) |
| 达尔文.skill | [alchaincyf/darwin-skill](https://github.com/alchaincyf/darwin-skill) | 达尔文.skill 2.0, 像训练模型一样优化你的 Agent Skills. 受 Andrej Karpathy 的 autoresearch 启发, 将自主实验循环从模型训练搬到 Skill 优化领域. 一个只能向前转的棘轮. v2.0 更新于 2026-05-28, 吸收微软研究院 [2026/05/22, SkillLens: From Raw Experience to Skill Consumption: A Systematic Study of Model-Generated Agent Skills](https://arxiv.org/abs/2605.23899)(研究skill应该怎么被评估) 与 [2026/05/22, SkillOpt: Executive Strategy for Self-Evolving Agent Skills](https://arxiv.org/abs/2605.23904)(研究skill应该怎么被优化) 两篇论文做的系统性升级. 参见 [2026/05/28, 花叔 @AlchainHust, 达尔文.skill 2.0正式开源发布！让你的所有skill左脚踩右脚实现自我进化](https://x.com/AlchainHust/status/2059913202507633024) | Claude Code | ⭐ | 4,284 |


### Skills 路由
-------

| 技能名称 | 开源地址 | 简要描述 | 安装方式 |
|:-------:|:------:|:-------:|:-------:|
| [skill-router](https://skills.sh/charon-fan/agent-playbook/skill-router) | [charon-fan/agent-playbook](https://github.com/charon-fan/agent-playbook) | 通用 AI 技能智能路由器, 一站式解决「不知道该用哪个技能完成任务」的核心痛点. 是所有 AI 开发工具的基础通用型技能(安装量最高, 普适性最强). | NA | `npx skills add https://github.com/charon-fan/agent-playbook --skill skill-router` |
| [recur-help](https://skills.sh/recur-tw/skills/recur-help) | [recur-tw/skills](https://github.com/recur-tw/skills) | Recur 整合入门, Recur 的专属技能导航,  聚焦 Recur 支付/订阅系统的整合开发, 是垂直技术工具的专属使用指南技能. 核心使用场景. 开发者需要在项目中接入 Recur 金流系统, 不清楚从哪开始, 通过该技能快速获取从 SDK 安装到基础配置」的一站式指引. | `npx skills add https://github.com/recur-tw/skills --skill recur-help` |
| [skill-marketplace](https://skills.sh/cityfish91159/maihouses/skill-marketplace) | [cityfish91159/maihouses](https://github.com/cityfish91159/maihouses) | AI 技能市集智能挖掘与集成工具, 突破本地技能库限制, 从 38000+ 外部技能市集中自动找、装、用适配技能, 是本地技能库的延伸补充型技能. | `npx skills add https://github.com/cityfish91159/maihouses --skill skill-marketplace` |
| skill-ten-prompt-generator | [liangdabiao/skill-ten-prompt-generator](https://github.com/liangdabiao/skill-ten-prompt-generator) | 基于 Claude Code Agent Skills 的 AI 提示词工程系统 - 10个场景化专家, 自动路由, 精准生成优秀提示词. 通过自然语言请求, 系统会自动路由到对应的专业 Skill, 帮助用户写出高质量的 AI 提示词. |
| [](https://github.com/aresbit/spcl) |
| [](https://github.com/MemTensor/skills-vote)



### Skills 评分
-------

[](https://x.com/snwiki238337/status/2099052462653002157)


| 技能名称 | 开源地址 | 简要描述 | 安装方式 |
|:-------:|:------:|:-------:|:-------:|
| [huifer/skill-security-scan](https://github.com/huifer/skill-security-scan) |
| [Skill Analyzer](https://glitchward.com/skill-analyzer) | NA | 用于分析 GitHub 仓库的技能, 可获取仓库信息、问题统计和提交历史 | 需配置 GitHub API Token, 通过 SKILL.md 定义使用方法 |
| [Skill Security Scan](https://github.com/huifer/skill-security-scan) | [huifer/skill-security-scan](https://github.com/huifer/skill-security-scan) | 扫描和检测 Claude Skills 的安全风险, 防止恶意代码窃取数据或破坏系统 | `pip install skill-security-scan` 或 `pip install -e .` |
| [Context Hub](https://github.com/andrewyng/context-hub) | https://github.com/andrewyng/context-hub | 为编码代理提供经过整理的、版本化的文档, 使其能够在每个任务中变得更智能 | `npm install -g @aisuite/chub` |
| [agent-scan](https://github.com/snyk/agent-scan) | Snyk Agent Scan 发现并扫描机器上的 Agent 组件, 以便及时注入以及漏洞(包括代理、MCP 服务器、技能). |
| [`bug-hunter`](https://github.com/codexstar69/bug-hunter) | [`codexstar69/bug-hunter`](https://github.com/codexstar69/bug-hunter) | AI 驱动的对抗性 Bug 发现工具, 通过三个 AI 代理互相辩论(Hunter 发现 Bug、Skeptic 质疑发现、Referee 最终裁决)来发现真实漏洞并安全地自动修复它们, 消除误报和修复引入的回归问题. 支持 STRIDE 威胁建模、CWE/CVSS 评分、依赖 CVE 扫描、战略性修复规划, 兼容 TypeScript、JavaScript、Python、Go、Rust 等多种语言和主流框架.  | `npx skills add codexstar69/bug-hunter` 或 `npm install -g @codexstar/bug-hunter` |
| NA | [thedaviddias/skill-check](https://github.com/thedaviddias/skill-check) | Skill-Check 通过清晰的诊断、自动修复支持、质量评分和可选的安全扫描来验证客服技能. | NA |
| NA | [darkrishabh/agent-skills-eval](https://github.com/darkrishabh/agent-skills-eval) | agent-skills-eval 给同一个 prompt 跑两遍——一遍带技能、一遍不带——再用评审模型对照断言打分, 看技能到底有没有实际效果. CLI 一行命令就能跑, SDK 可以嵌入 CI 或自定义流水线, 任何走 OpenAI chat API 的后端都能接. 输出是 JSON 制品加静态 HTML 报告, 目录结构完全贴合 agentskills 规范. 参见 [2026/01/22, Testing Agent Skills Systematically with Eva](https://developers.openai.com/blog/eval-skills) | 769 |
| []() | [](https://skillguard.vip)
| [](https://github.com/nvidia/skillspector) | 7,234 |
| Guizang Skill Review | [](https://github.com/sugarforever/guizang-review-skill) | 2 |



### Skills 管理
-------


| 技能名称 | 开源地址 | 简要描述 | 安装方式 |
|:-------:|:------:|:-------:|:-------:|
| [`skill-flow`](https://github.com/VintLin/skill-flow) | [`VintLin/skill-flow`](https://github.com/VintLin/skill-flow) | 基于工作流的AI代理技能管理工具, 支持技能分组、多代理部署、交互式配置和健康诊断.  | `npm install -g skill-flow` |
| `OpenSkills` | [`numman-ali/openskills`](https://github.com/numman-ali/openskills) | 为所有 AI 编码代理(Claude Code、Cursor、Windsurf、Aider、Codex 等)提供通用的技能加载器, 采用与 Claude Code 相同的 SKILL.md 格式, 支持技能的按需加载和管理. | `npx openskills install <source>` (如 `npx openskills install anthropics/skills`) |
| [midudev/autoskills](https://github.com/midudev/autoskills) | [midudev/autoskills](https://github.com/midudev/autoskills) | 扫描你的项目, 检测你的技术栈, 并自动安装 skills.sh 中最优秀的 AI 代理技能. [官网](https://www.autoskills.sh) |
| [`skillshare`](https://github.com/runkids/skillshare) | [`runkids/skillshare`](https://github.com/runkids/skillshare) | AI CLI 技能、代理、规则、命令的统一管理工具, 一个命令同步到 50+ 平台. 目标: 解决每个 AI CLI 都有独立技能目录导致的同步问题. 技术: Go 语言开发的单二进制工具, 无依赖, 支持离线运行, 内置安全审计功能(提示词注入和数据窃取检测). 使用场景: 个人/团队技能统一管理、新机器快速配置、多平台技能同步、项目级技能管理、技能安全审计.  | `curl -fsSL https://raw.githubusercontent.com/runkids/skillshare/main/install.sh | sh` 或 `brew install skillshare` |
| [`skills-manage`](https://github.com/iamzhihuix/skills-manage) | [`iamzhihuix/skills-manage`](https://github.com/iamzhihuix/skills-manage) | 跨平台 AI 编码代理技能管理桌面应用, 遵循 Agent Skills 开放模式. 目标: 提供中心化技能库 + 多平台安装卸载流程. 技术: Tauri v2 + React 19 + TypeScript + Tailwind CSS 4 + Rust 后端 + SQLite, 支持双语界面. 使用场景: 技能集中管理、跨平台批量安装、技能集合组织、本地项目技能发现、Marketplace 浏览、GitHub 仓库导入.  | 从 [Releases](https://github.com/iamzhihuix/skills-manage/releases/latest) 下载, 或从源码运行 `pnpm install && pnpm tauri dev` |
| [`CodexSkillManager`](https://github.com/Dimillian/CodexSkillManager) | [`Dimillian/CodexSkillManager`](https://github.com/Dimillian/CodexSkillManager) | 原生 macOS SwiftUI 应用, 用于管理 Codex 和 Claude Code 的本地技能, 支持从 Clawdhub 浏览远程技能. 目标: 为 macOS 用户提供原生体验的技能管理工具. 技术: SwiftUI + SwiftPM(无需 Xcode 项目), Markdown 渲染使用 swift-markdown-ui, 远程技能目录来自 Clawdhub. 使用场景: 浏览本地技能、Markdown 渲染预览、导入技能、删除技能、搜索和下载 Clawdhub 远程技能.  | `swift build && swift run CodexSkillManager` 或使用打包脚本 `./Scripts/compile_and_run.sh` |
| [`skillsgate`](https://github.com/skillsgate/skillsgate) | [`skillsgate/skillsgate`](https://github.com/skillsgate/skillsgate) | AI 代理技能的可视化管理器, 提供桌面应用和终端 UI 两种界面. 目标: 让用户从单一界面浏览、安装和管理 20+ 个 AI 代理的技能, 拥有 91,000+ 技能目录. 技术: 前端使用 React Router v7, 桌面应用用 Electron, API 基于 Hono (Cloudflare Workers), 终端 UI 是 npm 包 `skillsgate`, 使用 SQLite 本地存储. 使用场景: 统一管理多个 AI 代理的技能、一键安装技能到多个代理、浏览和搜索大量技能目录、私有技能管理和团队共享、远程服务器技能同步. | `npx skillsgate` (TUI) 或从官网下载桌面应用 (macOS/Windows/Linux) |
| [`skills-hub`](https://github.com/QuentinHsu/skills-hub) | [`QuentinHsu/skills-hub`](https://github.com/QuentinHsu/skills-hub) | AI 代理技能的可视化管理平台, 核心理念是"Install Once, Sync Everywhere". 目标: 解决 Skills 碎片化问题, 让用户只需维护一份 Skill 代码, 所有工具都能同时享受到最新更新, 避免重复安装和版本不一致. 技术: 引入中心仓库概念(默认位于 ~/.skillshub), 通过 Symlink(软链接)或 Junction(Windows 下的联接点)将 Skill 映射到各个 AI 工具的配置目录, 基于 Tauri + React 开发桌面端界面, 使用目录指纹(Content Hash)技术识别重复 Skill. 使用场景: 在多个 AI 工具间同步 Skills、可视化管理所有 Skills、智能扫描和接管已安装的 Skills、从本地/Git 导入 Skills. |
| [](https://github.com/tiangolo/library-skills)
| [](https://github.com/Autoloops/upskill) |
| [](https://github.com/rohitg00/skillkit) |
| [](https://github.com/steipete/agent-scripts/blob/main/skills/skill-cleaner/SKILL.md)
| [](https://github.com/zjunlp/SkillNet) | |
| [](https://github.com/Shpigford/chops) | Claude Code、Cursor、Codex 这些工具用多了, Skills 和 Agent 配置很容易越堆越乱. Chops 是一个 macOS 原生 App, 专门把分散在各处的配置集中管理: ① 统一搜索、整理、编辑 Skills 和 Agent, 还能自己建集合; ② 内置编辑器, Cmd+S 就能保存; ③ 磁盘里的配置有变化, App 会实时同步; ④ 整理时不会直接改动原始文件; 不用再为了改一个 Skill 翻半天 dotfiles. |


## 科研
-------

### 论文精读
-------

| 技能名称 | 开源地址 | 简要描述 | 安装方式 |
|:-------:|:------:|:-------:|:-------:|
| [`read-arxiv-paper`](https://skills.sh/karpathy/nanochat/read-arxiv-paper) | [`karpathy/nanochat`](https://github.com/karpathy/nanochat) | 从 ArXiv 论文 URL 到 nanochat 项目化总结的全自动化流程, 无需人工干预 TeX 源码下载、解包、解析, 最终输出贴合 nanochat 项目的论文应用参考, 解决了 AI 助手处理学术论文时「流程繁琐、与项目脱节」的问题. |`npx skills add https://github.com/karpathy/nanochat --skill read-arxiv-paper` |
| [`paper-craft-skills/paper-analyzer`](https://skills.sh/zsyggg/paper-craft-skills/paper-analyzer) | [`zsyggg/paper-craft-skills`](https://github.com/zsyggg/paper-craft-skills) | 学术论文深度解析自动化工具, 核心基于 MinerU Cloud API 实现高精度 PDF 论文解析, 能自动提取图片、表格、LaTeX 公式等核心元素, 并支持按多种风格生成结构化的解析文章, 还可按需结合公式详解、开源代码分析, 最终输出可直接使用的 Markdown/HTML 格式内容, 大幅降低学术论文阅读、解读和分享的门槛,  适配科研、学习、技术科普等多类场景. | `npx skills add https://github.com/zsyggg/paper-craft-skills --skill paper-analyzer` |
| [`ljg-skill-xray-paper/ljg-xray-paper`](https://skills.sh/lijigang/ljg-skill-xray-paper/ljg-xray-paper) | [`lijigang/ljg-skill-xray-paper`](https://github.com/lijigang/ljg-skill-xray-paper) | 李继刚大佬的论文解读 skills. | `npx skills add https://github.com/lijigang/ljg-skill-xray-paper --skill ljg-xray-paper` |
| [`ljg-skills/ljg-paper`](https://skills.sh/lijigang/ljg-skills/ljg-paper) | [`lijigang/ljg-skills/ljg-paper`](https://github.com/lijigang/ljg-skills/tree/master/skills/ljg-paper) | [`ljg-skill-xray-paper/ljg-xray-paper`](https://skills.sh/lijigang/ljg-skill-xray-paper/ljg-xray-paper) 的新版本, 读论文读论文不是做学术, 是猎取思想. 把别人的发现拆解成自己能用的认知. | `npx skills add https://github.com/lijigang/ljg-skills --skill ljg-paper` |
| [`awesome-claude-skills/ai-paper-reader`](https://skills.sh/frostant/awesome-claude-skills/ai-paper-reader) | [`frostant/awesome-claude-skills/ai-paper-reader`](https://github.com/frostant/awesome-claude-skills/tree/master/ai-paper-reader) | 论文阅读助手. | `npx skills add https://github.com/frostant/awesome-claude-skills --skill ai-paper-reader` |
| [`dailypaper-skills/paper-reader`](https://skills.sh/huangkiki/dailypaper-skills/paper-reader) | [`huangkiki/dailypaper-skills`](https://github.com/huangkiki/dailypaper-skills) | 学术论文阅读助手(Paper Reader), 专注 CV/DL 领域, 支持 Zotero 集成和 Obsidian 笔记保存. 按优先级获取: arXiv HTML > arXiv PDF > DOI > WebSearch 标题 的顺序获取和下载论文. | `npx skills add https://github.com/huangkiki/dailypaper-skills --skill paper-reader` |
| [`paper-mentor-skill`](https://github.com/sellerbubble/paper-mentor-skill) | [`sellerbubble/paper-mentor-skill`](https://github.com/sellerbubble/paper-mentor-skill) | 用于深入理解学术论文的 Claude Code Skill, 基于多 Agent 架构, 从 HuggingFace Papers 搜索相似论文, 提取研究方向和核心概念, 基于 Bloom 分类法生成问题, 提供交互式学习体验 | `npx paper-mentor-skill install` 或 `git clone https://github.com/sellerbubble/paper-mentor-skill.git ~/.claude/skills/paper-mentor` |
| [`huggingface/skills/hf-cli`](https://skills.sh/huggingface/skills/hf-cli) | [huggingface/skills](https://github.com/huggingface/skills) | [向阳乔木 @vista8, 如果你喜欢到 Huggingface 读最新的AI论文. 可以安装官方的 cli](https://x.com/vista8/status/2053489584009552020) |
|  Auto Paper Digest (APD) | [brianxiadong/auto-paper-digest](https://github.com/brianxiadong/auto-paper-digest) | 自动获取 AI 前沿论文 → 下载 PDF → 生成视频讲解 → 发布到 HuggingFace/抖音 → 门户网站展示 | Codex | ⭐ | 550 |
| [](https://github.com/aeroxy/paper-bro) |
| [](https://github.com/CRui5in/paper-ppt-agent) |  上传论文, AI 自动生成演示文稿. 基于多智能体协作的学术论文演示文稿自动生成工具. 上传论文 PDF 或 TeX 源码, 由 AI 完成内容提炼、结构规划、版式设计与视觉质量审查, 最终输出可编辑的 PowerPoint 文件.  |
| [](https://github.com/917Dhj/DeepPaperNote) | 精读一篇重要论文, 最累的往往不是“看”, 而是把读懂的东西整理成以后还用得上的笔记.  找原文、对照图表、搬运数据、理清方法主线, 一篇笔记常常要花掉大半天. 而读过的论文散落各处, 彼此之间没有任何联系. DeepPaperNote 把一篇论文交给它, 它会读完全文, 写成一篇图文并茂的精读笔记, 存进你的 Obsidian 知识库, 并连到你读过的其他论文上. 每读一篇, 你的学术 Wiki 就长大一点.


### 论文撰写
-------

| 技能名称 | 开源地址 | 简要描述 | 安装方式 |
|:-------:|:------:|:-------:|:-------:|
| [Master-cai/Research-Paper-Writing-Skills](https://github.com/Master-cai/Research-Paper-Writing-Skills) |
| [](https://github.com/lishix520/academic-paper-skills) |
| [](https://github.com/wooly99/geng-academic-fraud-detector) |
| Paper Deconstruction · 论文拆解与写作素材库 | [](https://github.com/LunarXuan/paper-deconstruction) | . 从目标刊会范文中逆向拆解结构、逻辑、语言与版面, 沉淀可检索写作素材库与你的专属写作 Skill |

### 自动化科研
-------

[2026/06/30, Phoenix Yin @Phoenixyin13, 社科研究十大 Skills & 工具排名！](https://x.com/Phoenixyin13/status/2071924508798165061)

| 技能名称 | 开源地址 | 简要描述 | 安装方式 |
|:-------:|:------:|:-------:|:-------:|
| [](https://github.com/K-Dense-AI/scientific-agent-skills) |
| [](https://github.com/anysearch-ai/anysearch-skill) | [2026/05/30, 马东锡 NLP, @dongxi_nlp, 我用 Codex + AnySearch 做了一个搜索+决策 cockpit: AnySearch Lens. ](https://x.com/dongxi_nlp/status/2060634398676992061) |
| [](https://github.com/HKUSTDial/Supervisor-Skills) | 将博导十年科研经验炼化为可直接调用的 AI 技能. 从 Idea 构思到论文投稿, 你的 AI 科研副导师. |
| [](https://github.com/zLanqing/codex-claude-academic-skills) |
| [](https://github.com/imbad0202/academic-research-skills) |
| [](https://github.com/K-Dense-AI/scientific-agent-skills/tree/main/skills/scientific-visualization) | 用这个开源 Skill, 把你的 AI 智能体变成科学可视化助手！科学可视化 Skill. 你是否还在 Origin 或 GraphPad Prism 中花费数小时, 为科研论文制作和打磨图表？借助这个开源 Skill, Codex 和 Claude Code 等 AI 智能体就能帮助你将原始科研数据转化为达到发表标准的图表. 它能做什么？<br>📊 生成统计图、散点图、箱线图、热力图等. 🎨 按照 Nature 等期刊的视觉规范制作图表. 🧩 组合并编排多面板科学图表. 📐 优化字体排版、配色方案、分辨率和图表尺寸. 🔍 识别具有误导性的可视化呈现, 并检查科学绘图规范. 📁 导出高分辨率图像和矢量图形. 💻 保留绘图脚本, 便于研究可复现. 由 Matplotlib、Seaborn 和 Plotly 提供支持.只需提供原始数据、目标期刊和可视化需求, 你的 AI 智能体就能协助完成从数据处理、图表生成到布局优化和质量控制的全部工作. 这不是用生成式 AI 制作漂亮的图片, 而是直接根据真实科研数据生成科学严谨、可复现的可视化结果.<br>未来的科学研究, 可能不再那么依赖掌握某个单独的软件包, 而是更依赖有效地协调使用各类专业 AI 工具. |
| [](https://github.com/vtrivedy/skills/tree/main/skills/research-depth) | 让 AI Agent 像优秀博士生一样死磕一个点, 把知识边界往外顶出一个凸起, 而不是同时铺开五个方向、每个都停在半路. |

### 数学思考
-------

| 项目 | 描述 | 支持 | 推荐星级 | Star 数量 |
|:---:|:----:|:---:|:-------:|:--------:|
| [](https://github.com/sugarforever/math-coach) | [2026/09/16, VerySmallWoods @verysmallwoods, 为了提高 AI 辅导的效率和效果, 我写了一个 Skill - Math Coach](https://x.com/verysmallwoods/status/2100210142851543291) 核心思路是让 AI 辅导数学时, 主动把这些"本来要我一轮轮追问才问得出来"的工作提前做好: - 先摸一摸你的水平和已经掌握的知识, 而不是上来就假设; - 优先用最简单够用的方法, 避免一上来就搬高阶工具; - 用到的定理、符号、技巧都主动点名讲清楚; - 几何、坐标这类题目会直接画图; - 主动询问是否想来几道练习题 |



## 数字员工(蒸馏)
-------


| 项目 | 描述 | 支持 | 推荐星级 | Star 数量 |
|:---:|:----:|:---:|:-------:|:--------:|
| [awesome-human-distillation](https://github.com/mliu98/awesome-human-distillation) | 收集一切将真实的人蒸馏成 AI Skill 的项目, 支持从聊天记录、文字、声音等材料中提炼人格, 涵盖职场、学术、亲密关系、家庭关系和公众人物等多种场景 | 支持多种蒸馏工具和方法, 部分支持本地运行和隐私保护 | ⭐⭐ | 362 |
| [xixu-me/awesome-persona-distill-skills](https://github.com/xixu-me/awesome-persona-distill-skills) | 围绕人物、关系、纪念性场景与方法论视角的 Agent Skills 收录列表, 通过"人格蒸馏"从对话、作品、资料或数字痕迹中提炼表达风格、决策框架与交互方式, 包含自我蒸馏、职场关系、亲密关系、公众人物方法论等多个类别 | ⭐⭐ | 359 |

### PUA
-------

[微信公众号--刘聪NLP--PUA vs NoPUA: AI 到底该被骂着干活, 还是学会拒绝？](https://mp.weixin.qq.com/s/sLMbOALiKt779afx0Sy8lQ)

| 技能名称 | 开源地址 | 简要描述 | 安装方式 |
|:-------:|:------:|:-------:|:-------:|
| [`pua-debugging`](https://skills.sh/tanweai/pua/pua-debugging) | [`tanweai/pua/pua-debugging`](https://github.com/tanweai/pua/tree/main/skills/pua-debugging) | 以大厂 P8 级工程师要求为核心, 融合大厂 PUA 激励话术、标准化调试方法论和强制化主动执行规则, 倒逼 AI 以工程化 Owner 视角端到端解决调试问题, 彻底规避被动排查、浅尝辄止的问题, 同时配套压力升级、抗合理化、自检清单等机制保障调试效果. 由[探微安全实验室](https://github.com/tanweai)出品. 官网 [pua-skills](https://pua-skill.pages.dev). @passluo 受此启发, [给你的 AI 一套大厂 P8 的 Soul, 让它的 Coding 表现提高 30%](https://x.com/passluo/status/2030908109145903310) | `npx skills add https://github.com/tanweai/pua --skill pua-debugging` |
| [`nopua`](https://skills.sh/wuji-labs/nopua/nopua) | [`wuji-labs/nopua`](https://github.com/wuji-labs/nopua) | NoPUA - 用爱与信任释放AI的无限潜能, 反对PUA式方法, 通过信任和鼓励提升AI表现, 隐藏bug发现能力提升104% | `npx skills add https://github.com/wuji-labs/nopua --skill nopua` |
| 别骂了, 我记住了 | [](https://github.com/wwtlitee/dont-scold-me-remembered) | 把"AI 又犯蠢了"变成下一次真的能生效的项目规则. dont-scold-me-remembered 是一个面向 Codex / Agent 工作流的失败记忆 Skill. 它的作用不是"检测脏话然后卖萌", 而是识别用户对 AI 的愤怒、生气、烦躁、强烈不满, 把这类情绪视为一个高优先级失败信号. Skill 会先进入 pending_failure, 等真正的问题点明确后, 再把可复用教训写进项目规则文件. 这是一个通过感知用户情绪来触发规则蒸馏的 skill. 简单说就是你一生气肯定是AI犯蠢, 他就会自己找原因然后蒸馏成项目规则. | ⭐ | 7 |
| 升维 | [QianWenFlow/qwskill](https://github.com/QianWenFlow/qwskill) | 问题反复出现, 你却说不清它出在哪, 怎么改都不对, 甚至觉得自己被困住了, 这时候就可以用它找到出路. 不限领域. 这个 Skill 的英文名叫 Zoom Out, 意思是镜头拉远. 镜头贴得太近, 只能看到眼前困住你的那一处; 拉远以后, 才看得见问题真正出在哪里: 可能根本不是细节没改好, 而是方法错了, 甚至问题本身就问错了. 「升维 Skill」做的就是这件事: 帮你跳出当前的局部视角, 站到更高的维度, 看清问题到底是什么、出在哪, 再给出正确的解法 [2026/11/04, 千文Flow @QianWenFlow, qwskill 开源「升维 Skill」: 跳出当前局部视角, 从更高维度找到正确解法](https://x.com/QianWenFlow/status/2117930213787238500), [2026/09/19, 千文Flow @QianWenFlow, qwskill 开源: 一键解决创作者缺少可持续内容素材的问题](https://x.com/QianWenFlow/status/2101127221222183368) |


### 女娲 Skills
-------

[2026/04/06, 花叔 @AlchainHust, 蒸馏出「乔布斯」之后, 他说苹果AI完全是SHIT](https://x.com/AlchainHust/status/2041118529508798846)


| 技能名称 | 开源地址 | 简要描述 | 安装方式 |
|:-------:|:------:|:-------:|:-------:|
| [](https://github.com/alchaincyf/nuwa-skill)
| [](https://github.com/alchaincyf/x-mentor-skill)
| [](https://github.com/alchaincyf/steve-jobs-skill)
| [](https://github.com/Janlaywss/hu-chenfeng-skill)
| [](https://github.com/tukuaiai/cz-skill)
| [multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills) | 原来的 [forrestchang/andrej-karpathy-skills](https://github.com/forrestchang/andrej-karpathy-skills)) | 一位开发者基于 AI 大神 Andrej Karpathy 的编程经验总结, 开源了 andrej-karpathy-skills 这个 Claude Code 实用插件. 本质上是一个专门优化 Claude Code 行为的系统指南, 提炼了四大编程原则. 帮我们在动手前强制 AI 理清思路, 遇到不确定的地方主动提问, 而不是盲目猜测. 严格限制了 AI 的发散思维, 要求用最少的代码解决问题, 杜绝过度设计和无用的抽象封装. 同时约束了代码修改范围, 只允许像外科手术一样精准改动目标, 绝不碰无关的注释和格式. | NA |
| [](https://github.com/alchaincyf/darwin-skill)



### 同事 Skills
-------

[微信公众号--刘聪NLP--各种Skill向你袭来, 同事Skill、前任Skill、导师Skill、老板Skill、永生SKill等, 已经十多个了~](https://mp.weixin.qq.com/s/gWVkx07UPaliuWv6yUOPvg)


| 技能名称 | 开源地址 | 简要描述 | 安装方式 |
|:-------:|:------:|:-------:|:-------:|
| [同事 Skill](https://github.com/titanwings/colleague-skill) | [titanwings/colleague-skill](https://github.com/titanwings/colleague-skill) | 将同事的工作方式、说话风格、技术规范训练成 AI Skill, 实现数字分身 | `git clone https://github.com/titanwings/colleague-skill .claude/skills/create-colleague` |
| [老板Skill](https://github.com/vogtsw/boss-skills) | [vogtsw/boss-skills](https://github.com/vogtsw/boss-skills) | 模拟老板的管理风格和决策方式 | 待补充 |
| [前任Skill](https://github.com/perkfly/ex-skill) | [perkfly/ex-skill](https://github.com/perkfly/ex-skill) | 模拟前任的性格特点和互动方式 | 待补充 |
| [暗恋对象SKill](https://github.com/xiaoheizi8/crush-skills) | [xiaoheizi8/crush-skills](https://github.com/xiaoheizi8/crush-skills) | 模拟暗恋对象的性格和互动风格 | 待补充 |
| [自己Skill](https://github.com/notdog1998/yourself-skill) | [notdog1998/yourself-skill](https://github.com/notdog1998/yourself-skill) | 模拟自己的思维方式和行为习惯 | 待补充 |
| [父母SKill](https://github.com/xiaoheizi8/parents-skills) | [xiaoheizi8/parents-skills](https://github.com/xiaoheizi8/parents-skills) | 模拟父母的性格和沟通方式 | 待补充 |
| [导师Skill](https://github.com/ybq22/supervisor) | [ybq22/supervisor](https://github.com/ybq22/supervisor) | 模拟导师的指导风格和专业知识 | 待补充 |
| [师兄SKill](https://github.com/zhanghaichao520/senpai-skill) | [zhanghaichao520/senpai-skill](https://github.com/zhanghaichao520/senpai-skill) | 模拟师兄的经验分享和指导方式 | 待补充 |
| [永生SKill](https://github.com/agenmod/immortal-skill) | [agenmod/immortal-skill](https://github.com/agenmod/immortal-skill) | 实现个人数字永生, 保存个人特征和记忆 | 待补充 |
| [数字人生Skill](https://github.com/wildbyteai/digital-life) | [wildbyteai/digital-life](https://github.com/wildbyteai/digital-life) | 模拟数字世界中的人生体验 | 待补充 |
| [重逢SKill](https://github.com/yangdongchen66-boop/reunion-skill) | [yangdongchen66-boop/reunion-skill](https://github.com/yangdongchen66-boop/reunion-skill) | 模拟与旧识重逢的场景和互动 | 待补充 |
| 鲁班 | [鲁班 | Luban](https://github.com/LearnPrompt/luban-skill) | [2026/06/14, 卡尔的AI沃茨 @aiwarts, 开源「鲁班」Skill, Claude Fable 5下线前跑通的升级工作流！](https://x.com/aiwarts/status/2066146382327484484)
| [](https://github.com/happydog-intj/luban-skill) | 鲁班是中国古代最传奇的工匠, 木工、建筑、机械的祖师爷. 鲁班.skill 用同样的逻辑做代码: 提炼任何代码库的编码 DNA, 生成可运行的风格 Skill, 让 AI 在写新代码时自动对齐目标风格. |

### 反蒸馏
-------

| [](https://github.com/Trailblazer-Aha/vengeful-ghost-skill)


### 恋爱
-------

| 技能名称 | 项目 | 描述 | 支持 | 推荐星级 | Star 数量 |
|:-------:|:---:|:----:|:---:|:-------:|:--------:|
| [](https://github.com/shengjidaguai-china/goutoujunshi) | 项目名就叫「狗头军师」, 把聊天截图、聊天记录和感情经过丢给它, 它就会帮你分析对方态度、判断关系、想好回复话术, 再给下一步怎么推进. 暧昧、追人、邀约、吵架、分手、复合甚至婚姻选择都能聊, 还掺进了关系心理学、沟通、法律与安全这些知识. 以后再在半夜收到一句“在吗”, 就不用拉三个朋友开会了. |


## 知识的海洋
-------

### 书籍思想
-------

| 技能名称 | 项目 | 描述 | 支持 | 推荐星级 | Star 数量 |
|:-------:|:---:|:----:|:---:|:-------:|:--------:|
| [](https://github.com/kangarooking/cangjie-skill)
| [](https://github.com/virgiliojr94/book-to-skill)
| 书籍双语翻译 | [yihong0618/bilingual_book_maker](https://github.com/yihong0618/bilingual_book_maker) | 手动一本本做双语书, 纯属在浪费生命——这个道理, 是看完 bilingual_book_maker 的文档才反应过来的. 它把 epub、txt、srt 这类文件丢给大语言模型, 一键生成多语言版本, 省事得超出预期. ① 模型接得杂: OpenAI、Claude、Gemini、DeepL, 本地 Ollama 也能上<br>② 翻译套路借鉴了吴恩达的三步翻译法, 出来的稿子比直译靠谱<br>③ epub、txt、md、srt、pdf 都在支持范围, 日常够用.<br>④ 带测试模式,  先跑几段试试水, 再决定要不要花用量, 挺体贴.<br>⑤ Python 装好依赖即可运行, 急着处理外文资料的人可以直接上. | Claude Code | ⭐ | 9,800 |
| [`translate-book`](https://github.com/deusyu/translate-book) | [`deusyu/translate-book`](https://github.com/deusyu/translate-book) | 整本书全自动翻译工具, 专门解决 AI 翻译整本书的问题. 支持 PDF、DOCX、EPUB 等格式, 使用并行子代理处理长文本, 支持断点续译, 翻译完可一键导出带目录的 HTML、Word、EPUB、打印版 PDF. 以前把几百页的书直接扔给 AI, 不是上下文爆掉, 就是翻到后面前后不一致. 这个项目干脆把整本书拆开, 让多个子 Agent 并行翻译, 最后再整合成完整译本. PDF、DOCX、EPUB 都能处理, 直接配合 Claude Code 使用. 对于技术书、外文资料这种大部头, 比一章一章复制给 AI 省事太多. 以后啃外文书, 可能真的只剩一句话: 把这本书翻成中文. |
| [](https://github.com/dmoshehun-prog/learn-from-materials) | 将复杂材料转化为可追溯、可测验、可做笔记的学习网页 |
| [](https://github.com/Tyrion-hb/page-aligned-paper-translation) | 把英文论文翻成一份和原文逐页对应的中文 PDF. 这个 Claude 技能翻出来的第 n 页, 正好对应原文第 n 页, 跨页跨栏的句子也在原来断开的地方断开, 图表保持矢量. |
| [](https://github.com/wangyinbo-gif/book-translation-workflow) | 三本英文游戏研究/建筑学专著整本中译的工作流水线与方法档案(公开仓, 已脱敏).


### 翻译工程
-------



| 技能名称 | 项目 | 描述 | 支持 | 推荐星级 | Star 数量 |
|:-------:|:---:|:----:|:---:|:-------:|:--------:|
| [](https://github.com/funstory-ai/BabelDOC) | 看英文论文最烦的, 往往不是看不懂, 而是翻译后排版全乱. 最近发现 BabelDOC, 专门解决 PDF 翻译这件事. ① 整篇 PDF 直接生成中英双语版本; ② 支持左右对照、原译穿插等排版方式; ③ 公式、表格、图片和图注尽量保持原位置; ④ 扫描 PDF 也能处理; ⑤ 长文可以自动拆分翻译, 再合并回来; 不用一边看论文一边疯狂切翻译窗口, 读英文资料会轻松不少. | 9,467 |
| [Cuimao777/cuimao-translator](https://github.com/Cuimao777/cuimao-translator)


### 知识学习
-------

[2026/11/30, 龙海 @longhaiqwe123, 人人都用得上的 AI 读书指南: 从逐页伴读到 3D 立体书, 我的 5 种读法(附全套工具、Agent 提示词)](https://x.com/longhaiqwe123/status/2127233621270634937) 作者分享了 AI 时代的 5 种读书方式, 并给出对应工具与 Agent 提示词: ① **传统逐页读**可用微信读书和向阳乔木做的 Obsidian 插件 [Qiaomu Reader](https://github.com/joeseesun/qiaomu-reader) 等 AI 伴读; ② 专业难书用 AI 做小白化拆解, 以不超 10 条清单, 加金字塔双层写法降低门槛; ③ 核心概念配图可提升理解, 推荐结合 [Punk-Skill](https://github.com/adrianpunk/Punk-Skill) 等按题材出风格化图; ④ 解读视频用生成式 AI 做动画配音, 但信息压缩多、改稿成本高; ⑤ 3D 立体书则把书压成 5 页“全景＋模块”, 可点开精读, 适合既看全貌又钻细节, 关键是先拆书再进画布生成. 作者拿陈行甲 38 章的《你, 是孩子的前传》做了样本, 用运行在电脑本地的 [YouArt Desktop(@YouArt_AI)](https://x.com/@YouArt_AI) 搭配 Fable 5.2 零代码跑通了制作与网页分享. 体验入口: ① 网页直接上手体验[5 页 3D 互动立体书《你, 是孩子的前传》](https://youart.ai/zh/share/pages/xZo3VsSvy7NC1dXZK1qN2A), [查看完整创作画布](https://youart.ai/zh/canvas/9b4cb18c-5b94-46b0-8f36-0196dec739fb), 下载 [YouArt Desktop](https://youart.ai/download).


| 技能名称 | 项目 | 描述 | 支持 | 推荐星级 | Star 数量 |
|:-------:|:---:|:----:|:---:|:-------:|:--------:|
| | [](https://github.com/DrCatHicks/learning-opportunities) |
| | [](https://github.com/1786329860/deep-teach) |
| | [](https://github.com/WUBING2023/PaperSpine) | [2026/06/09, Musolsol.𝟎𝐱𝐔 @MMMusol, 期末周, 我靠一个免费Skill把72页PPT变成了能直接背的复习资料](https://x.com/MMMusol/status/2064237573481132445) |
| | [](https://github.com/ksimback/tech-debt-skill) |
| | [](https://github.com/kenkl1/dp-feynman)
| | [](https://github.com/HowieWang1121/Socratic-Education-System)
| | [](https://github.com/mattpocock/skills/tree/main/skills/productivity/teach)
| | [](https://github.com/wy51ai/edulab)
| | [](https://github.com/imcuttle/flipbook-app) | Flipbook Canvas, 能把每张 AI 生成的图变成一棵可以无限点击探索的知识树. 长按图片任意位置, 系统会自动识别你点的内容, 联网搜索相关资料, 然后生成一张全新的详细图解, 层层递进. 每张图都带有百科风格的文字标注和说明, 图上的文字还能直接框选复制. 生成过程实时可见, 甚至可以分享链接让别人同步观看画面逐步呈现. 还能导出成离线静态网站, 带语音朗读, 不依赖服务器就能浏览. 把静态的 AI 生图变成了动态的探索游戏, 适合喜欢用视觉化方式整理知识点或做演示的朋友. [2026/06/05, GitHubDaily @GitHub_Daily, 最近看到一个开源项目 Flipbook Canvas, 挺有意思, 能把每张 AI 生成的图变成一棵可以无限点击探索的知识树. ](https://x.com/GitHub_Daily/status/2062889733131526324) |
| | [](https://github.com/WUBING2023/ExamPass-Assistant) | 把零散的课堂讲义(PPT/Word/PDF)自动整理成结构化复习笔记和可交互的测试题. 跑在指定课程目录下, 把 PPTX、DOCX、PDF 课件扫一遍, 用 Claude 抽关键概念, 吐两类东西出来. |
| X Made Easy Skill | [baibanbao/x-made-easy-skill](https://github.com/baibanbao/x-made-easy-skill) | 把一切困难的知识做成一本浅显的书. 1910 年, 工程师汤普森(Silvanus P. Thompson)写了一本《微积分入门》(Calculus Made Easy). 开篇第一句话是: "本书旨在把你从预备的恐惧中解救出来", 他做的事情很简单: 先把那两个吓人微分和积分符号翻译成大白话: 微分就是"一点点", 积分就是"加起来". 然后说, 看, 就这么回事.  这个技巧就是把任何一门知识都用同样方法处理, 我已经用它制作了《奥数轻松学》、《Skill轻松学》、《概率轻松学》系列书籍. | NA | ⭐⭐⭐⭐ | 70 |
| | [](https://github.com/lilyzhng/chalkboarding) | [2026/09/08, lily zhang @lily_gpupoor, 开源 /黑板讲解技能 https://github.com/lilyzhng/chalkboarding, 黑板讲解图表获得了很多喜爱, 所以我们将其作为一项技能发布, 现在你可以为你的博客制作出精彩的图表了！](https://x.com/lily_gpupoor/status/2097182792014840146) | 8 |
| 机构级研究报告 Agent Skill | [alchaincyf/huashu-report](https://github.com/alchaincyf/huashu-report) | 规范从 2026 年顶级机构报告实物反向提炼, 42 份采集/41 份进量化基线(Stanford/McKinsey/BCG/OpenAI/PwC/World Bank 等), 六种报告原型 + 8 种图表模式 + 可复用生产流水线, 跨 agent 通用. [2026/09/15, 花叔 @AlchainHust, 正式开源！比橙皮书skill更强10倍的Huashu-Report来了！](https://x.com/AlchainHust/status/2099730914792079743) | Claude Code | ⭐ | 178 |
| | [](https://github.com/DozenTwelve/Papermorph) | 让 Claude Code 装上 Papermorph 这个 Skill 后, 给它一本课本 PDF, 就能做成带旁白的互动网页课, 故事能做成纸偶动画, 书还能做成纪录片和竖屏短片. 公式、图形会跟着讲解一步步变化, 章节里还有小测验和练习. 作者放出来的示例里, 线性代数做了 40 章, 方程组对应的平面能在 3D 里拖着看. 我最喜欢给小朋友做的绘本, 比如「小马过河」, 动画会停下来让孩子在画面里点出要找的东西, 点错了也不会被说错. 做出来的都是静态网页, 不用服务器和数据库, 每一章也能导出成带字幕的 1080p 视频. 旁白可以用免费语音, 想要角色配音才需要接付费服务.  | ALL | ⭐ | 178 |
| [](https://github.com/dmoshehun-prog/learn-from-materials) | 几百页的 PDF 甩给 AI, 它吐出来的那份总结, 你真敢原封不动收下？反正我心里犯嘀咕. 哪怕读着再顺溜, 也保不齐哪句是书上原话, 哪句是模型自个儿添的.
一个 Agent Skill, 唤作 learn-from-materials, 专治这号毛病: 1️⃣ 材料先整个捋一遍, PDF、EPUB、Word、PPT、网页统统能喂2️⃣ 搭个能追溯源头的知识库3️⃣ 吐出个能互动的学习网页, 顺带导出一份 Markdown |
| [](https://github.com/echohive42/AI-reads-books-page-by-page) | 家人们, 几百页的PDF直接丢给AI, 开头几页还算认真, 往后基本就开始糊弄, 最后总结全靠瞎编. AI-reads-books 这个开源项目, 干脆换了个“笨办法”: 让AI老老实实一页一页把书啃完. 每啃完一页就抽出知识点, 塞进本地知识库; 攒到一定页数再出一份阶段总结. 整本书啃完后, 再把前面的知识点和阶段总结串起来, 一份完整总结就有了. 不追求快, 就老老实实读完. 本地跑, 数据不出机器.  |
| [](https://github.com/sugarforever/math-coach) | 这个仓库是一个 AI 家教行为指令包, 作用就一句话: 让 AI 不甩答案, 而是像真人教练一样带你搞懂数学. 具体来说: 你贴一道题, 它先问你怎么想, 而不是直接给解.卡在哪就针对性讲那个概念, 用类比、画图帮你理解. 懂了之后再给更深的解法、关联知识. 自动出难度匹配的练习题巩固 |
| [](https://github.com/SSShooter/ebook-to-mindmap) | ebook-to-mindmap 是个挺实用的开源工具, 值得推荐一把, 电子书转思维导图、转文字总结都很快. 书籍核心内容靠它就能迅速抓住. EPUB、PDF 格式都支持, 前言之类无关内容会自动跳过, Google Gemini 和 OpenAI 的 AI 服务也接得上. |
| [](https://github.com/heartleo/zlib) | Z-Library 居然被人做成 AI Skill 了, 找书、下载、导入微信读书一条龙！🔥直接把 Z-Library 搬进终端, 支持按书名、作者、ISBN 搜索, 筛选语言、年份和 EPUB/PDF 格式. 最棒的是, 下载的电子书还能直接发送到 Kindle、导入微信读书！而且支持 Claude Code、Codex, 通过 MCP 和 Skill 让 AI 帮你找书、管理电子书. 支持 macOS、Windows、Linux, 需要 Z-Library 账号.  |
| [](https://github.com/DozenTwelve/Papermorph) | 只要给 Claude Code 安装 Papermorph 这个 Skill, 再喂进去一本课本 PDF, 它就能生成一套带旁白的互动网页课程, 故事部分可以做成纸偶风格的动画, 整本书还能转成纪录片或者竖屏短视频. 公式和图形会随着讲解进度逐步演变, 每个章节里都嵌入了随堂小测和练习题. 作者公布的样例当中, 线性代数被拆成了 40 章, 方程组所对应的平面支持在 3D 场景里拖拽查看. |
| 数模军械库 | [cjh-solver/MathModeling-Skills-Arsenal](https://github.com/cjh-solver/MathModeling-Skills-Arsenal) | 适合有题目、数据和人工判断, 希望把建模任务、证据和成果组织起来的个人或团队. 覆盖国赛、美赛、MathorCup 等竞赛; 格式与 AI 使用要求以本届官方规则为准. |


## 互联
-------

| 技能名称 | 开源地址 | 简要描述 | 安装方式 |
|:-------:|:------:|:-------:|:-------:|
| [op7418/Claude-to-IM-skill](https://github.com/op7418/Claude-to-IM-skill) | | | `npx skills add https://github.com/op7418/claude-to-im-skill --skill claude-to-im` |

## 金融
-------

[爱丽丝呀！ @BTCqzy1, 有人把最近爆火的白毛股神大 V Serenity(@aleabitoreddit )的投研思路蒸馏成  AI Agent Skill, 并且全开源了](https://x.com/BTCqzy1/status/2064180726040580435)

[2026/11/29, 陈小浩 @haoge6699, 股票投研方向的 Skill 与开源项目, 这次凑齐了六个: ](https://x.com/haoge6699/status/2126881837616390392) [a-stock-data](https://github.com/simonlin1212/a-stock-data) 管 A股行情、资金流、龙虎榜、研报这类数据, [global-stock-data](https://github.com/simonlin1212/global-stock-data) 负责美股、港股、SEC、财报、期权等数据, [finance-quant-skills](https://github.com/lzwme/finance-quant-skills) 把 AKShare、Tushare、Backtrader 等量化工具打包到一处, [easy-tdx](https://github.com/handsomejustin/easy_tdx) 做 A股、港股、美股、期货的行情和指标分析, [tickflow-stock-panel](https://github.com/shy3130/tick-stock-panel) 是个本地选股、盯盘、回测、复盘的工作台, [TradingAgents-Astock](https://github.com/simonlin1212/TradingAgents-astock) 让多个 Agent 联手分析 A 股, 不同“分析师”之间还会互相辩论


| 技能名称 | 项目 | 描述 | 支持 | 推荐星级 | Star 数量 |
|:-------:|:---:|:----:|:---:|:-------:|:--------:|
| Day1Global-Skills | [star23/Day1Global-Skills](https://github.com/star23/Day1Global-Skills) | 科技股财报深度分析与多视角投资备忘录系统, 覆盖16大分析模块、6大投资哲学视角、多方法估值矩阵、反偏见框架和可执行决策体系.  | `npx skills add https://github.com/star23/Day1Global-Skills --all` |
| sunx-skills-hub | [SunX-DEX/sunx-skills-hub](https://github.com/SunX-DEX/sunx-skills-hub) | SunX DEX 永续合约交易技能, 支持仓位管理、杠杆管理、订单操作和止盈止损策略.  | `npx skills add https://github.com/SunX-DEX/sunx-skills-hub` |
| MagicSkills | [Narwhal-Lab/MagicSkills](https://github.com/Narwhal-Lab/MagicSkills) | 本地优先的技能基础设施, 用于多代理项目, 将分散的SKILL.md目录转变为可重用、可组合、可同步、可调用的共享能力库.  | `pip install MagicSkills` |
| hyperskills | [hyperbrowserai/hyperbrowser-app-examples](https://github.com/hyperbrowserai/hyperbrowser-app-examples/tree/main/hyperskills) | 自动生成AI编码代理的SKILL.md文件, 使用实时网络数据, 通过搜索、抓取和生成综合技能文档.  | `git clone <repo-url> && cd skills-generator && npm install` |
| 巴菲特神谕分析师 | [BruceLanLan/buffett-oracle-analyzer](https://github.com/BruceLanLan/buffett-oracle-analyzer) | AI驱动上市公司深度分析Skill, 融合巴菲特投资智慧与12模块分析框架, 覆盖美股/港股/A股. 目标: 为投资者提供像巴菲特一样思考的深度投资分析报告. 技术: 12大分析模块(公司概览、管理层评估、商业模式、经济护城河、财务深度、电话会分析、多模型估值、竞争与行业、技术面分析、增长与催化剂、风险矩阵、投资决策)、8种估值模型、多市场适配、技术面分析、电话会深度解读、巴菲特计分卡. 使用场景: 对上市公司进行深度投资分析、快速批量对比多只股票、从巴菲特视角分析公司、评估股票是否值得投资 | 复制SKILL.md内容到Claude自定义指令, 还可以参考 [巴菲特致股东信知识库](https://buffett-letters-eir.pages.dev) | NA |
| [investment](https://github.com/cyfcyfff/investment) | [cyfcyfff/investment](https://github.com/cyfcyfff/investment) | 基于哈利·布朗永久组合(Permanent Portfolio)策略的投资组合管理工具, 支持实时行情监控、自动再平衡建议、绩效追踪、Telegram 通知提醒和数据备份恢复. 四大资产类别: 股票、长期国债、黄金、现金/短债. 多市场支持: 中国、香港、美国三个市场. 技术栈: React 19 + TypeScript + Ant Design 6, Zustand, Dexie (IndexedDB), Recharts, Vite, Vitest | `npm install && npm run dev` |
| [tradingview-mcp](https://github.com/tradesdontlie/tradingview-mcp) | [tradesdontlie/tradingview-mcp](https://github.com/tradesdontlie/tradingview-mcp) | 个人 AI 助手, 用于 TradingView 桌面图表, 通过 Chrome DevTools Protocol 连接 Claude Code 到本地运行的 TradingView 应用, 支持 AI 辅助图表分析、Pine Script 开发和工作流自动化.  | `git clone https://github.com/tradesdontlie/tradingview-mcp.git && cd tradingview-mcp && npm install`, 然后添加到 MCP 配置中 | NA |
| polymarket-toolkit | [runesleo/polymarket-toolkit](https://github.com/runesleo/polymarket-toolkit) | AI驱动的Polymarket预测市场分析工具, 为AI代理设计, 提供地址分析、策略检测、盈亏分解、类别映射和Brier Score预测准确性评估. 核心功能: 1) polymarket-profile: 完整交易分析(PnL概览、胜率、未平仓头寸、活动细分、类别分布、最佳/最差头寸、策略模式检测); 2) polymarket-brier: 预测准确性评分. 技术: 使用Polymarket公共API, 无需API密钥, 通过AI代理运行curl命令. 使用场景: 分析交易者表现和策略、评估预测准确性、市场情报分析、跟踪和警报.  | 复制skills目录下对应SKILL.md内容到AI代理对话中 | NA |
| digital-oracle | [komako-workshop/digital-oracl](https://github.com/komako-workshop/digital-oracle) | Digital Oracle 是一款让 AI Agent 基于从海量金融数据中, 挖掘出宏观事件发展趋势的开源 Skill. [2026/12/11, Komako @komako2026,
最近维护升级了一下我的另一个开源项目: Digital Oracle(数字先知). ](https://x.com/komako2026/status/2131057449524507003). 现成研报样例: [实测「AI 是否泡沫」](https://oracle.komako.me/report/823391c260) 做它的理念很简单: 不看新闻和专家嘴炮, 直接读真金白银押出来的市场价格. 不管是英伟达暴跌后 AI 泡沫破没破, 还是量子恐慌砸盘比特币、NSA 加密还能撑多久, 普通 AI 只会搜新闻写作文; 接上 Digital Oracle 后, AI 会并行拉取 24 路免 API Key 的实时金融市场——从 Polymarket、美债、期权、SEC 内部人交易, 到 H100 现货租金——交叉抓市场背离, 最后逼它给出隐含概率和明确的「证伪条件」. | NA |
| [](https://github.com/tradesdontlie/tradingview-mcp) |
| [](https://github.com/AlphaGBM/skills) |
| [](https://github.com/muxuuu/serenity-skill) | 让 AI 用 Serenity 式投研方法, 筛出上涨逻辑更清楚的股票和基金方向 |
| [](https://github.com/wbh604/UZI-Skill) | 冰冷的钱就这样流进我温暖的口袋-游资(UZI)Skills — 51位投资大佬帮你看盘 · 22维数据 × 180条量化规则 × 17种机构分析方法 |
| [lanfuli/aleabito-serenity-skills](https://github.com/lanfuli/aleabito-serenity-skills) | NA | 从 Serenity 全文章存档(6000+ 帖)提炼而成, 包含 follow、method、radar 等模块. 能实时追踪她的研究矩阵、主题轮动和注意力流向, 帮你观察下一个可能升温的方向, 双语友好. | NA |
| [](https://github.com/haskaomni/serenity) | 自动抓取她的全部文章, 沉淀到 SQLite, 生成可视化 Dashboard + 单票 Serenity 信号打分(0-100). 适合想长期积累自己的投研数据库. |
| [](https://github.com/W-Y-P/Serenity-aleabitoreddit-skill) | 结构非常清晰, 通用性强, 适合直接套用来做单票深度拆解、行业板块与 Thesis 逻辑推演. |
| [](https://github.com/yaojingang/yao-open-skills/tree/main/skills/yao-expert-skill) | 专家 Skill. 如何快速了解一个行业? 核心在于能否在短时间内建立一套可解释、可验证、可迁移的行业认知结构. 一个合格的行业专家, 需要同时具备五种能力: 界定行业边界, 理解行业结构, 识别关键变量, 判断变化方向, 能把复杂行业讲给外行听. |
| 东方财富 SKILL | [dfcfs/finskillshub](https://marketing.dfcfs.com/views/finskillshub/index) | 有粉丝在通达信 MCP 那篇文章下面跟我说东方财富有 SKILL, 我搜一下了, 确实有, 还有每天 API KEY 领取, 大家赶紧薅个羊毛. |
| 通达信 | [通达信 Skill](https://vip.tdx.com.cn/site/app/pc-mall/main.html#/page_product_mcp) | 发现还是有很多人找不到实时的A股数据, 有的要么数据很贵, 要么数据延迟, 通达信很有格局, 直接将自家的数据打包成MCP, 可以直接通过AI调用, 后期我可以让AI帮我盯板块, 很多我忽视的概念板块也可以用到了 |
| 基金经理 · 郑希观点库 Skill | [lyra81604/zhengxi-views](https://github.com/lyra81604/zhengxi-views) | 很多关于"某基金经理怎么看 X"的回答, 听起来头头是道, 其实是模型凭印象编的——查无此言. 这个 skill 解决的就是这个问题: 它的根基是郑希(易方达权益投资管理部副总经理、基金经理)本人留下的原始文本, 任何结论都能追溯到"哪一年、哪一篇、原话是什么". | NA | ⭐ | 1,129 |
| AI 时代的伯克希尔 | [xbtlin/ai-berkshire](https://github.com/xbtlin/ai-berkshire) | AI 时代的伯克希尔: 基于 Claude Code / Codex 的价值投资研究框架. 巴菲特·芒格·段永平·李录四大师方法论 + 多Agent并行研究.  | NA | ⭐ | 12,392 |
| [](https://github.com/brokermr810/QuantDinger) | 9,556 | [2026/06/13, Smartpig @Smartpigai, 美股投资者用 Codex, 别只拿来写代码. 这 10 个 Skills 更适合美股研究、交易复盘、财经内容创作者: ](https://x.com/Smartpigai/status/2065796990408245709). 美股研究链路就是: 宏观 → 行业 → 个股 → 财报 → 估值 → 技术面 → 组合 → 复盘;  不要一次全装. 重点不是让 AI 替你荐股, 而是把重复的投研动作变成标准流程; 长期投资者先装: fundamental-analysis、dcf-valuation、earnings-analysis、edgar-change-interpreter;  交易型选手先装: technical-analysis、sector-rotation、canslim-vcp-screener、position-sizer;  财经内容创作者先装: stock-eval、earnings-analysis、portfolio-review、fact-check. |


| 技能名称 | 项目 | 描述 | 支持 | 推荐星级 | Star 数量 |
|:-------:|:---:|:----:|:---:|:-------:|:--------:|
| [](https://github.com/yennanliu/InvestSkill) | 1. stock-eval 快速评估一只美股: 质量、ROIC、Piotroski、估值、买/看/放弃信号, 2. fundamental-analysis, 拆 10-K / 10-Q: 收入、利润率、现金流、资产负债表、会计质量. 3、dcf-valuation, DCF 估值: WACC、终值、熊/基/牛三种情景、敏感性分析. 9、institutional-flow-13f, 看机构持仓: 13F 变化、聪明钱流向、增持/减持、集中度变化. | 84 |
| [](https://github.com/HHFinAi/claude-equity-research-skills) | 4、earnings-analysis财报季必备: 业绩 beat/miss、guidance 变化、管理层口径、Q&A 风险点. |
| [](https://github.com/cmdrvl/edgar-change-interpreter) | 5、edgar-change-interpreter, 读 SEC 文件别只看总结, 要看“变了什么”和“少说了什么”: 10-K、10-Q、8-K 风险变化、披露陷阱.
| [](https://github.com/tradermonty/claude-trading-skills) | 6、technical-analysis, 技术面辅助: MA、RSI、MACD、支撑阻力、周线结构、趋势确认. 7、sector-rotation, 看板块轮动: 科技、金融、医疗、能源、消费谁在走强, 市场处在什么阶段. 8、canslim-vcp-screener, 成长股筛选: CANSLIM、VCP、突破形态、成交量确认. 10、portfolio-review, 组合复盘: 仓位集中度、行业暴露、风险指标、再平衡建议、持仓 thesis 是否失效 |


## 🔗 自媒体
-------

### 🔗 热点
-------

| 技能名称 | 开源地址 | 简要描述 | 安装方式 |
|:-------:|:------:|:-------:|:-------:|
| [last30days](https://skills.sh/mvanhorn/last30days-skill/last30days) | [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | 实时研究工具, 扫描Reddit、X、Bluesky、YouTube、TikTok、Instagram、Hacker News、Polymarket等平台近30天的内容, 分析社区讨论并生成结构化报告 | `npx skills add mvanhorn/last30days-skill --skill last30days` |
| [last30days-cn](https://skills.sh/jesseovo/last30days-skill-cn/last30days-cn) | [`Jesseovo/last30days-skill-cn`](https://github.com/Jesseovo/last30days-skill-cn) | 能够自动搜索中国互联网 8 大主流平台最近 30 天的内容, 综合分析后生成有据可查的研究报告. 本项目基于 mvanhorn/last30days-skill 进行深度本土化改造, 完全面向中国用户和中文互联网平台. | `npx skills add https://github.com/jesseovo/last30days-skill-cn --skill last30days-cn`
| [markdown-proxy](https://skills.sh/joeseesun/markdown-proxy/markdown-proxy) | [joeseesun/markdown-proxy](https://github.com/joeseesun/markdown-proxy) | Markdown代理工具 | `npx skills add joeseesun/markdown-proxy --skill markdown-proxy` |
| [follow-builders](https://github.com/zarazhangrui/follow-builders) | [zarazhangrui/follow-builders](https://github.com/zarazhangrui/follow-builders) | AI驱动的摘要工具, 跟踪AI领域的顶级构建者(研究人员、创始人、产品经理和工程师), 并提供他们所说内容的精选摘要, 支持多语言和多种交付方式 | `git clone https://github.com/zarazhangrui/follow-builders.git ~/.claude/skills/follow-builders && cd ~/.claude/skills/follow-builders/scripts && npm install` |
| [`erduo-skills/daily-news-report`](https://skills.sh/rookie-ricardo/erduo-skills/daily-news-report) | [`rookie-ricardo/erduo-skills`](https://github.com/rookie-ricardo/erduo-skills/tree/main/skills/daily-news-report) | 基于 sources.json 预设 URL 列表抓取内容, 筛选高质量技术信息并生成每日 Markdown 报告. 对应 skills 的英文版在 [antigravity-awesome-skills/](https://github.com/sickn33/antigravity-awesome-skills/tree/main/skills/daily-news-report) | `npx skills add https://github.com/rookie-ricardo/erduo-skills --skill daily-news-report` |
| [`claude-meta-skill/daily-ai-news`](https://skills.sh/yyh211/claude-meta-skill/daily-ai-news) | 每日 AI 新闻简报: 汇总来自多个来源的最新 AI 新闻, 提供带有直接链接的简明摘要. | `npx skills add https://github.com/yyh211/claude-meta-skill --skill daily-ai-news` |
| [opencli](https://github.com/jackwener/opencli) | [jackwener/opencli](https://github.com/jackwener/opencli) | 一个将任何网站、Electron 应用或本地工具转变为命令行界面的工具, 支持 50+ 站点(包括 B 站、知乎、小红书、Twitter/X、Reddit 等), 提供 66+ 适配器, 内置反检测措施, 支持 AI 代理自动发现和调用工具, 还可以作为 CLI 中心管理外部工具 | `npm install -g @jackwener/opencli` |
| [Horizon](https://github.com/Thysrael/Horizon) | [Thysrael/Horizon](https://github.com/Thysrael/Horizon) | 多源信息聚合与 AI 评分工具, 收集 Hacker News、RSS、Reddit、Telegram、GitHub 等平台的内容, 使用 AI 评分过滤噪音, 生成双语摘要报告, 支持静态网站部署和邮件订阅 | `git clone https://github.com/Thysrael/Horizon.git && cd horizon && uv sync` 或 `docker-compose run --rm horizon` |
| [autocli](https://skills.sh/nashsu/autocli-skill/autocli) | [nashsu/AutoCLI-skill](https://github.com/nashsu/AutoCLI-skill) | 将 [AutoCLI](https://github.com/nashsu/AutoCLI) 封装成 Claude Code 的能 Skills, AutoCLI(原名 opencli-rs) 是参考 opencli 用 Rust 重写的极速 CLI 工具, 把 55+ 个主流平台变成命令行接口, 直接复用你 Chrome 浏览器里已有的登录态. 零配置, 零 API Key, 零运行时依赖. | `npx skills add https://github.com/nashsu/autocli-skill --skill autocli` |
| [opencli](https://skills.sh/joeseesun/opencli-skill/opencli) | [joeseesun/opencli-skill](https://github.com/joeseesun/opencli-skill) | [opencli](https://github.com/jackwener/opencli) 的 Claude Code Skills. | `npx skills add https://github.com/joeseesun/opencli-skill --skill opencli` |
| TrendRadar | [sansan0/TrendRadar](https://github.com/sansan0/TrendRadar) | 告别信息过载, 你的 AI 舆情监控助手与热点筛选工具！聚合多平台热点 + RSS 订阅, 支持关键词精准筛选. AI 智能筛选新闻 + AI 翻译 + AI 分析简报直推手机, 也支持接入 MCP 架构, 赋能 AI 自然语言对话分析、情感洞察与趋势预测等. 支持 Docker , 数据本地/云端自持. 集成微信/飞书/钉钉/Telegram/邮件/ntfy/bark/slack 等渠道智能推送.  | NA |
| [](https://github.com/cclank/news-aggregator-skill) |
| [](https://eliteai.tools/agent-skills/daily-news-digest) |
| 24小时AI更新雷达｜伯乐Skill | [](https://github.com/LearnPrompt/ai-news-radar) |  伯乐Skill(Scout Skill)帮你从一堆信源里选出千里马, 并把分散消息合并成可追踪的AI故事线.  在线示例网站 [AI News Radar](https://learnprompt.github.io/ai-news-radar), [2026/06/30, 卡尔的AI沃茨 @aiwarts, 大更新我的 AI 热点 Skill, 这次把国内外自媒体大神都包圆了](https://x.com/aiwarts/status/2071949054570099072) | ⭐ | 1,514 |


### 公众号
-------

[2026/09/14, 生于Ai @LaurentJehanno, GitHub 上, 这 5 个神级写作 Skill, 能解决公众号写作 90% 的问题](https://x.com/LaurentJehanno/status/2099424963312926983)

[2026/11/27, 马佳彬 @majiabin, WechatBuddy: 微信公众号历史文章采集和流量监控](https://x.com/majiabin/status/2126133333507924377) WechatBuddy 是一款免费开源的微信公众号历史文章采集与流量监控工具, 采用 HTTP 代理方案, 无需 RPA 或 Hook, 仅需在电脑微信打开一篇公众号文章获取会话凭证即可运行. 配置需安装本地代理根证书、开启采集代理并关闭其他代理软件, 通过刷新文章完成凭证获取. 工具支持设置采集数量、间隔与抖动等防风控参数, 串行采集历史文章并存储为 HTML 与 Markdown 格式, 同时保留图片与精选评论, 支持数据导出. 流量监控功能可跟踪指定文章的数据变化并导出. 因微信凭证仅有效 30–60 分钟, 工具内置后台自动保活续期机制. 作者明确免责声明, 强调合规使用, 并持续维护更新.

| 技能名称 | 开源地址 | 简要描述 | 安装方式 |
|:-------:|:------:|:-------:|:-------:|
| NA | [joeseesun/qiaomu-anything-to-notebooklm](https://github.com/joeseesun/qiaomu-anything-to-notebooklm) | 多源内容智能处理器用自然语言把任何内容变成任何格式: 任何内容 → 播客/PPT/思维导图/Quiz. | NA |
| [](https://github.com/tw93/kami)
| [](https://github.com/AgriciDaniel/claude-blog)
| [](https://github.com/Kappaemme-git/codex-startup-pressure-test-skill)
| [](https://github.com/geekjourneyx/md2wechat-skill) |
| [](https://github.com/study8677/Readme.skill) | 63 |
| [](https://github.com/JCodesMore/ai-website-cloner-template) | 14,669 |
| [](https://github.com/JimLiu/baoyu-skills/tree/main/skills/baoyu-wechat-summary) |
| [](https://github.com/alchaincyf/huashu-design) |
| [](https://github.com/SlowGrowth1314/opencli-weixin-album) |
| [](https://github.com/ninehills/public-skills/tree/main/weread) | 优化 [微信读书 Skills](https://weread.qq.com/r/weread-skills), 将其转换为 python cli 格式. 参见 [2026/05/17, 九原客 @9hills, 一句话改造: /Goal 优化weread skill, 改成python cli 格式, 注意输出采用分页方法控制篇幅. ](https://x.com/9hills/status/2055815836271776251) |
| [](https://github.com/yaojingang/yao-open-skills/tree/main/skills/yao-weread-skill) | yao-weread-skill 用来把微信读书账户数据生成一份完整的个人阅读可视化报告. 它不是简单导出阅读时长, 而是把阅读节律、书架资产、分类偏好、作者与出版社偏好、笔记密度、划线长度和高频笔记短语汇总到一份中文 HTML 报告中, 便于做年度复盘、知识管理回顾和阅读画像展示. |
| [](https://github.com/haidang1810/md2html) |
| [](https://github.com/punk2898/wechat-group-stats) | NA | [2026/06/04, Punk(2898 🙌💎)@punk2898, 开源一个 Skill, 100% 不会被封禁的微信群聊分析工具 🔥](https://x.com/punk2898/status/2062354507754029175) | NA |
| wechat-article-search 搜索微信公众号文章 | [wuchubuzai2018/expert-skills-hub/wechat-article-search](https://github.com/wuchubuzai2018/expert-skills-hub/blob/main/skills/wechat-article-search/SKILL.md) | 作者拆解 WorkBuddy 自带的 Deep Research 功能的时候, 发现在执行的过程中配备了一个可以搜索公众号文章的 skill, 叫做 WeChat Article Search. 底层原理就是公众号文章给搜狗搜索开了一个口子, 然后这个 skill 实际上就是通过调用搜狗的接口去爬文章. 当然这里面的反爬和解析做了很多优雅的设计, 技术大佬可以去学习一下 |
| Moore 微信公众号文章下载器 | [](https://github.com/Moore-developers/moore-wechat-article-downloader) | 164 |
| 下载微信公众号文昭为 MD |  [](https://github.com/Noisepoint/mp-weixin-to-md) | 2 |
| 将 Markdown 转换为微信公众号排版 | [plugins/wechat-converter](https://community.obsidian.md/plugins/wechat-converter) | 将 Markdown 转换为微信公众号排版, 并支持一键发送到微信公众号(支持自定义 CSS和公众号贴图)、飞书、小红书、知乎、微博、CSDN 等 20+ 平台. |
| 微信读书(WeRead)增强工具包 | [teng-lin/weread-omni](https://github.com/teng-lin/weread-omni) | 集成 Agent、API、SDK、CLI 与插件, 内置 40 项操作; 支持阅读微信公众号、书架与笔记读写、书籍导入及 AI 权限. |
| NA | [zhouwei713/luobo-gzh-design](https://github.com/zhouwei713/luobo-gzh-design) | [2026/11/18, zhouluobo @zhouluobo, 我自己的公众号排版工具, 开源了. ](https://x.com/zhouluobo/status/2123018626127327708), [在线使用地址](https://gzh.chatgptdaily.com.cn/) |


### 内容创作
-------

[2026/11/25, 大卫｜AI抄作业 @AI_DVD6, 我把 18 个自媒体 Skill 跑了一遍, 真正能留下的只有 3 个！](https://x.com/AI_DVD6/status/2123980071287349717)

[2026/11/27, 龙海 @longhaiqwe123, 人人都用得上的 AI 写作指南: 怎么和 AI 做好分工, 以及我的 7 步创作全流程(附 20+ 工具推荐](https://x.com/longhaiqwe123/status/2126234083684704454) 作者提出“人做判断, AI做执行”的分工原则: 选题、文风、结构由人把控, 素材抓取、格式转换、批量配图等重复劳动交由AI. 流程基于本地Markdown, 分七步推进: ① 创意和选题: 自主确定选题与切入角度; ② 找素材: 提供链接、书名等源头, 让AI统一抓取并转为本地文本; ③ 定行文细节: 人定行文细节与降维要求, AI列清单、调结构并批量重写; ④ 补充真实材料: AI先整理旧笔记并留实测占位, 人补真机截图与数据; ⑤ 配图和图床: AI批量生成手绘风信息图并上传图床, 人只审核样稿; ⑥ 审核与去 AI 味: 人通读去AI味, 将禁用词与文风规则沉淀为跨端遵循的规范; ⑦ 发布与多平台同步: 终稿同步至X、公众号、墨问. 核心观点: 输出只是结果, 持续阅读、实践与思考积累的一手经验才是内容质量的来源, AI仅放大执行效率, 无法替代人的品味与判断. |

[2026/12/04, govin.eth | G哥 @goan999999, 抖音这次有点狠！AI 运营时代的来了！抖音直接把 AI 工坊和 CLI 两套工具打通了. 一个负责创造内容, 一个让 AI Agent 直接连接你的抖音账号](https://x.com/goan999999/status/2128798405418008725) 第一件神器: 抖音 AI 工坊, 第二件神器: 抖音 Open CLI.

[2026/12/02, 超级峰 @Mileson07, 一句话让 AI 全自动写 X 长文, 2 天近 40 万浏览, 3 个月 70 篇、阅读 120 万, 加个/goal, 新手保姆级 5 步](https://x.com/Mileson07/status/2128037768039379238) 这篇文章是超级峰分享的一套用 AI 全自动创作 X 长文的新手指南. 作者通过给 AI 发送一条包含 `/goal` 指令的话, 配合预设的写作规则, 就能让 AI 自动完成从调研、写作、配图到自查的全流程, 全程无需人工干预. 他曾用此方法一次性生成近 9 千字的长文, 发布 2 天获得近 40 万浏览. 文章详细拆解了 5 步操作: 确认工具支持 /goal、准备写作规则文件、编写包含五要素的指令、设置停手条件与手动刹车、收工后验看成品. 作者强调“全自动”仅指内容生产环节, 选题与发布仍由人把控. 此外, 他还推出了买断制 ¥49.90 的写作 Skill 「超级峰 X 爆款文章全自动创作」, 将复杂流程封装成一键工具, 适合不想自己搭建规则的新手, 但核心的心法与步骤可直接复用.

| 技能名称 | 开源地址 | 简要描述 | 安装方式 |
|:-------:|:------:|:-------:|:-------:|
| [](https://github.com/haskaomni/serenity-skill) | Serenity 式 Alpha 翻译 Skill. 核心一句话: 不要问"这个新闻厉不厉害", 要问"这个已经发生的需求变化, 会不会把某些小公司的财报改写".<br>1. 先识别: 这是"谈资新闻"还是"需求拐点"?<br>2. 翻译: 从"现象"翻译成"收入项"<br>3. 找"卖铲子", 但重点是"小铲子".<br>4. 判断它是不是"被错误归类"<br>5. 建立一条"财报验证链"<br>6. 做"市值弹性"筛选<br>7. 仓位原则: 小仓位买"可验证的非共识".<br>8. 反向排雷: 哪些新闻没有 alpha? |
| [](https://github.com/jerlinn/jerlin-weread) |
| [](https://github.com/ComposioHQ/awesome-codex-skills/tree/master/content-research-writer)
| [](https://github.com/PleasePrompto/notebooklm-skill) |
| [](https://github.com/KKKKhazix/khazix-skills) |
| [](https://github.com/seochecks-ai/slopless) |
| [](https://github.com/joeseesun/qiaomu-novel-generator) |
| 内容调研与写作 | [ComposioHQ/awesome-claude-skills/content-research-writer](https://github.com/ComposioHQ/awesome-claude-skills/tree/master/content-research-writer) | 可以帮你查资料、补引用、搭提纲、优化开头, 还能逐段给修改意见. 写公众号深度文章、行业分析、案例拆解时很有用. |
| 营销文案技能库 | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | 主要解决标题、卖点、价值表达和行动引导. 做公众号标题、课程介绍、服务推广和文章结尾 CTA, 都可以参考它的写法. |
| [](https://github.com/heise3/academic-deai) | 论文初稿丢给 AI 润色一遍, 回来满篇「提供了新的视角」「具有重要意义」, 数字倒是没少, 读着就是一股模板味. academic-deai 这个开源 Skill, 专门做中英文学术编辑, 删掉空泛开头、重复收尾和机械的段落. 它更在意的是别把结论改走样, 数字、引文、术语和证据强度都盯着, 不许替作者加码. |
| [Doubao Case Finder｜一句话帮你找到能直接用的豆包工作案例](https://bytedance.larkoffice.com/docx/VkLPdkg1lolQxIxqrxTcSgTunOh) | [2026/11/18, PamelaAI·H @pamelaaaaa1218, 感觉豆包在 AI 办公这块儿真是越来越猛了！](https://x.com/pamelaaaaa1218/status/2123065406290325673)
| [native-subtitle-quote-image](https://x.com/ChengYi3629/status/2125475772471337095) | [2026/11/25, 程意 @ChengYi3629, 室友用我开源的 skill 做小红书, 一个半月一个新号从 0涨到 1000 粉, 已经开通了蒲公英！](), [2026/11/25, 我根据程意老师 @ChengYi3629   的Skill 沉淀了这个全自动流量Agent](https://x.com/MMMusol/status/2125479287914664102), [自动化流量Agent, 框框出名人金句图, 时间成本几乎为零](https://agent.creao.ai/install/7b56baaa-8bc5-4d5a-9bb8-2cba5eae13cf?version=d9d38d5f-3bea-45ad-abf0-8db61b37150b)
| [](https://github.com/SpaceZephyr/creator-buddy) |
| [](https://github.com/joeseesun/qiaomu-anything-to-notebooklm) | "内容核弹", 微信公众号、YouTube、播客、PDF、Word、Excel、电子书……各式内容丢进去, 它先替你归置妥当, 再送进 NotebookLM, 播客、PPT、思维导图之类跟着就出来了. 最绝的是它给一大票网站都做了内容提取适配, 好多原本死活塞不进 NotebookLM 的网页, 现在一句话就能摆平. 过去是人到处找资料、复制粘贴喂 AI; 现在把入口交给它, 让 AI 自己搬、自己理、自己产出.  |


### 封面制作
-------

| 技能名称 | 开源地址 | 简要描述 | 安装方式 |
|:-------:|:------:|:-------:|:-------:|
| [](https://github.com/op7418/guizang-social-card-skill) |
| [](https://github.com/geekjourneyx/claude-design-card) | 400 |
| [](https://github.com/helloianneo/ian-xiaohei-scenes)  | 183 |
| [](https://github.com/helloianneo/ian-xiaohei-illustrations) |
| [](https://github.com/tmchow/illo-skill) | 143 |
| [](https://github.com/baileyh8/hermes-feishu-streaming-card) | 340 |
| [](https://github.com/yangchuansheng/visual-ip-illustrations) | 119 |
| [](https://github.com/op7418/guizang-material-illustration) | [2026/07/08, 歸藏(guizang.ai) @op7418, 开源一个非常漂亮的文章配图 Skill](https://x.com/op7418/status/2074728162018152817) | 741 |
| [](https://github.com/oil-oil/oil-showcase) | [oil-oil @I_am_oil_oil, 上次为了展示 Oil UI 里面的新 SKill Oil Art Landing, 我做了几张演示图片, 那篇帖子的数据还不错, 我觉得一定程度是我做的那个演示图既有设计感, 也能够讲清楚功能. ](https://x.com/I_am_oil_oil/status/2125229778961850480)
| [](https://github.com/joeseesun/qiaomu-mac-software) | 把正在用的 Mac 应用、它们的原生图标和你的桌面背景, 变成一张可分享的海报. 助手根据本机可见的使用日期提议候选, 你挑选自己愿意推荐的软件.  |
| [](https://github.com/VaneAi888/vane-gpt-image-skills) | [2026/12/03, 炼金金 @Timojoy713, 用 AI 做新年微信红包封面, 一个卖 7.8 元, 按介绍有人卖了 1 万多单, 营收近 8 万. ](https://x.com/Timojoy713/status/2128283701515534365) |
| newspaper-typst-skill | []() | [2026/12/03, 马佳彬 @majiabin, 教你用WorkBuddy一键生成报刊杂志排版, 直接导出矢量印刷文件](https://x.com/majiabin/status/2128303482482692548) 老马分享了用 WorkBuddy 搭配 newspaper-typst-skill 解决大模型排版歪七扭八的方案: 因为 LLM 不懂字体度量与视觉渲染闭环, 他放弃 HTML, 改用 Typst 出版引擎做像素级精度排版. 该 Skill 作为基础母版, 负责精准框位, 版式设计与内容策划则交给大模型. 用户上传素材或一句话即可生成预览 PNG 与矢量 PDF, 还能用红框截图多轮微调. 反复迭代后, Skill 会沉淀成个人专属排版引擎. |



### 视频制作
-------

| 技能名称 | 开源地址 | 简要描述 | 安装方式 |
|:-------:|:------:|:-------:|:-------:|
| [](https://github.com/liangdabiao/ecom-details-image) |
| [](https://github.com/moluyao/ai-talking-head-edit) |
| [](https://github.com/academa-labs/manimgx) |
| [](https://github.com/Aaryan1524/Visualize) | 一句话生成可离线的交互网页. 通过3D动画讲解发动机、电池、手表等原理, 可拖动旋转, 气流火焰都看得见; 也可以2D动画讲解算法、网络协议、机器学习等抽象概念, 配数据包流动动画. |
| [](https://github.com/eternityspring/shuohao-skills) | 小说要改成剧, 最烧钱的一环往往卡在前头拆解: 人物、场景、道具、短镜、分镜, 哪样都得捋一遍. 开源 AI 技能 shuohao-skills 就来接这个活儿, Claude Code、Codex 都能使. 小说丢进去, 角色设定、故事大纲、场景道具、场景、分镜就自动生成了. |


### 发布
-------

[2026/06/29, Jacky无限生长 @Jackywxsz, 用Skill 排版, 就好比大炮打蚊子](https://x.com/Jackywxsz/status/2071553723822927928)

| 技能名称 | 开源地址 | 简要描述 | 安装方式 |
|:-------:|:------:|:-------:|:-------:|
| [](https://github.com/koffuxu/md-publisher)

## 设计
-------

| 技能名称 | 开源地址 | 简要描述 | 安装方式 |
|:-------:|:------:|:-------:|:-------:|
| [Chinese Tech Doc Style](https://github.com/Fenng/tech-doc-style-chinese) |
| [awesome-claude-design](https://github.com/rohitg00/awesome-claude-design) |
| [](https://github.com/ZeroZ-lab/cc-design) | [2026/04/19, 关木 @ZeroZ_JQ, 把 Claude Design 泄露的 prompt 改造成了 skills](https://x.com/ZeroZ_JQ/status/2045684164238983511), [鱼巨匠🔨 @SunNeverSetsX, Claude Design 系统提示词泄露了, 有哪些值得学习的点？](https://x.com/SunNeverSetsX/status/2045766943232413964), 参见 [ANTHROPIC/Claude-Design-Sys-Prompt.txt](https://github.com/elder-plinius/CL4R1T4S/blob/main/ANTHROPIC/Claude-Design-Sys-Prompt.txt)
| [](https://github.com/dominikmartn/hue)
| [](https://github.com/VoltAgent/awesome-claude-design)
| [](https://github.com/alchaincyf/huashu-design)
| [](https://github.com/wilwaldon/Claude-Code-Frontend-Design-Toolkit) |
| [](https://github.com/magicpathai/agent-skills) |
| [](https://github.com/Leonxlnx/taste-skill) |
| [](https://github.com/KyrieCheungYep/ky-design-to-html-skill) |
| [](https://github.com/CloudAI-X/threejs-skills)
| [](https://www.ui-skills.com) |
| [](https://github.com/pbakaus/impeccable) |
| [](https://github.com/nexu-io/html-anything)
| [](https://github.com/oil-oil/oil-ui) |
| 萝卜设计 | [zhouwei713/luobo-design](https://github.com/zhouwei713/luobo-design) | [2026/10/31, zhouluobo @zhouluobo, 我又花了上亿Token攒了一个设计skill, 开源了. ](https://x.com/zhouluobo/status/2116484499915915393)
| [](https://github.com/google-labs-code/stitch-skills) | 让 Agent 写页面, 功能能跑起来, 界面却总是那几个样子, 圆角卡片配紫色渐变, 一眼就知道是 AI 做的. Google Labs 团队把 AI 设计工具 Stitch 配套的一套 Skill 开源了, Claude Code、Codex、Cursor、Gemini CLI 装上就能直接调 Stitch 出设计稿. 一句话描述就能生成新界面, 也能改现有页面, 或者一次出几个版本. 比如说一句「首页做三个深色模式的版本」, 它就交给 Stitch 去画. 反过来也行, 扫一遍现有的前端代码, 整理出一份 DESIGN.md 设计规范, 或者把整个前端导进 Stitch 接着改. 设计定了能转成 React、React Native 代码, 还能按设计稿生成一段带转场和缩放的演示视频. 三个插件一共 15 个 Skill, 全装或者挑着装都行. 里面有个 taste-design 专门用来避开千篇一律的 AI 界面, 我觉得这个最对路. 用之前要先按文档把 Stitch 的 MCP 服务接好.  |
| [](https://github.com/openartifactsai/open-artifacts) | 前身是 baoyu-design.  本项目由 baoyu-design(旧地址会自动跳转到这里) 演变而来. baoyu-design 把 claude.ai 风格的 Artifact 类型带到了本地编码 Agent 上, 每种类型一个 skill. Open Artifact 把它们重做成一套开放、不绑定任何 Agent 的格式: 一个本地守护进程(daemon)、一个页面框架、一个 `/open-artifact skill`, 再为每个 Agent 应用各配一个插件. |


## 旅行
-------

| 技能名称 | 开源地址 | 简要描述 | 安装方式 |
|:-------:|:------:|:-------:|:-------:|
| [alibaba-flyai/flyai-skill](https://github.com/alibaba-flyai/flyai-skill)
| 出行路书工作流 skill | [awangwang123/jianhao-travel-planner](https://github.com/awangwang123/jianhao-travel-planner) | 联网实查 + 多源交叉验证, 产出可核验、能执行的旅行攻略. 覆盖吃住行游拍避全维度, 附美食情报卡、基准骨架与校验工具, 支持一键部署在线版. |


## 购物
-------

https://github.com/Usagi-org/ai-goofish-monitor

## 知识产权
-------

| 技能名称 | 开源地址 | 简要描述 | 安装方式 |
|:-------:|:------:|:-------:|:-------:|
| [](https://github.com/Fokkyp/SoftwareCopyright-Skill) |
| [](https://github.com/handsomestWei/patent-disclosure-skill) |

## 招聘求职
-------

| 技能名称 | 开源地址 | 简要描述 | 安装方式 |
|:-------:|:------:|:-------:|:-------:|
|  | [](https://github.com/Ssupercoder/Salary-Negotiation-Skill) | 524 、

## 商业诊断
-------

| 技能名称 | 项目 | 描述 | 支持 | 推荐星级 | Star 数量 |
|:-------:|:---:|:----:|:---:|:-------:|:--------:|
| vibe-check | [TexasBedouin/vibe-check](https://github.com/TexasBedouin/vibe-check) | 让AI帮你做产品发现再写代码, 原来还能这样. vibe-check是一个指导零基础的人从模糊想法到可构建蓝图的skill, 用JTBD和ODI方法让Claude Code像产品教练, 而不是只会写代码. 产出结构化计划+HTML原型, 包含用户流程、技术决策、增长环等, 特别适合vibe coding. | ALL | ⭐ | 266 |
| [](https://github.com/Jakeschincariol/founder-skill) | 开公司最贵的坑是先花几千美元做产品, 再发现没人买, 这套 skills 想把这个顺序倒过来.
Jakeschincariol/founder-skill 是 Jakeschincariol 的 11 个 Claude skills 合集, 它把董事会、营销总监、CFO、消费者小组、定价、竞品、品牌、运营、发布计划各拆成一个可调用的技能. |

## Compute Use
-------

| 技能名称 | 项目 | 描述 | 支持 | 推荐星级 | Star 数量 |
|:-------:|:---:|:----:|:---:|:-------:|:--------:|
| [](https://github.com/wechat-miniprogram/ai-mode-demo) | 218 |
| [](https://github.com/vercel-labs/agent-desktop) |


# Skills 集合
-------


## Skills 市场
-------


| 市场 | 描述 |
|:---:|:----:|
| [skill.sh](https://skills.sh) | 由 Vercel 推出的开源 AI 智能体开放技能生态系统, 被称作「AI 智能体界的 npm」, 核心定位是为各类 AI Agent(智能体)提供可复用、标准化的技能能力库, 通过分离智能体的「推理」与「执行」环节, 解决 AI 智能体执行任务时不可靠、能力分散的痛点, 让开发者和使用者能通过简单命令为 AI 智能体快速扩展专业能力, 推动 AI 智能体从通用对话工具向专业执行伙伴升级. |
| [SkillsMP](https://skillsmp.com) | 全球最大的 AI Agent 技能聚合与分发平台(Agent Skills Marketplace), 定位为 AI 编码助手的「应用商店」, 是独立于 Anthropic、OpenAI 的社区型开源项目. 该平台爬取并聚合 GitHub 上符合 SKILL.md 开放标准的 Agent 技能资源, 通过智能搜索、精细化分类、质量筛选, 解决了 AI 技能资源分散、查找困难、使用繁琐的痛点, 为 Claude Code、OpenAI Codex CLI、ChatGPT 等主流 AI 编码助手提供一站式的技能发现、获取与使用服务, 覆盖开发、AI、商业、运维等全场景需求. |
| [SkillStore](https://skillstore.io/zh-hans) | 面向中文用户的 AI Agent 技能商店, 主打安全审计、质量验证、一键安装, 是适配 Claude、Codex、Claude Code 等主流 AI 编码助手的技能分发平台. 该平台区别于其他技能聚合站的核心特点是人工审核 + 中文友好, 所有技能均经过安全检测和质量验证, 同时提供全中文化的使用体验, 适配团队协作、企业合规等对技能安全性和稳定性要求较高的场景, 也适合中文开发者/普通用户快速获取可直接使用的 AI 模块化能力. |
| [agent-skills.md](https://agent-skills.md) | agent-skills.md 是一款轻量型 AI Agent 技能市集, 核心定位为 AI 智能体模块化能力的发现与检索平台, 所有技能均遵循 SKILL.md 开放标准, 适配 Claude、OpenClaw、Codex 等主流 AI 智能体/编码助手, 主打技能场景化标注、快速检索、轻量化使用, 聚焦开发调试、终端工具调用、办公自动化、本地软硬件控制等实操性场景, 是偏向开发者和技术型用户的 AI 技能实用工具库. |
| [SkillsDirectory](https://skillsdirectory.com) | Reddit 社区推荐的 SKILLs 集合, 由社区驱动的大型 AI Agent 技能目录平台, 核心定位为一站式的技能发现、安装与交流平台, 覆盖编码、研究、写作等全场景, 主打 Reddit 社区真实推荐、用户验证、终端一键安装, 区别于其他平台的算法推荐或官方审核, 该平台的技能价值由真实用户使用体验背书, 更贴合实际使用需求. |
| [agentskills](https://agentskills.me) | 开源 AI 智能体技能平台, 核心定位是为 Claude Code、Cursor、OpenCode、Codex CLI、Gemini CLI 等主流 AI 开发工具提供精选技能库, 帮助 AI 智能体快速掌握特定任务能力, 覆盖开发、设计、营销、办公等多场景需求. |
| [AgentSkillsHub](https://agentskillshub.top) | [@zhuyansen](https://github.com/zhuyansen) 搭建的 [AgentSkillsHub](https://github.com/ZhuYansen/agent-skills-hub). 设计了一套评价指标, 参考了 skillsbench, github 活跃度等对 skills 进行总和评价. 此外提供 [AI Skill Arena](https://agentskillshub.top/arena). |
| [SkillsFast](https://skills.fast/zh) | 面向中文用户的 AI Agent 技能快速分发与社区协作平台, 核心定位为 "AI 技能的高效流通枢纽" —— 以 "秒速发现、一键集成、社区共建" 为核心优势, 聚焦数据分析、内容创作、自动化等高频场景, 为 AI 开发者、爱好者及办公人群提供高质量 Agent 技能的查找、分享与复用服务, 完美适配 Claude Code、Cursor、Gemini CLI 等主流 AI 工具, 是连接技能创作者与使用者的轻量化桥梁. |
| [skills.homes](https://skills.homes/zh-CN) | 多语言 AI Agent 技能平台, 提供生产力工具、LLM & AI、自动化工具、调试、架构和测试等分类, 拥有大量技能资源. |
| [SkillHub](https://skillhub.club) | 统一的 AI Agent 技能包管理系统, 提供中央仓库概念, 支持 18+ 个 AI Agents(Claude Code、Codex、Cursor、Windsurf、Gemini 等), 实现技能的统一安装、管理和同步. 核心功能包括交互式搜索、跨项目技能管理、批量同步等, 提供类似 pip 的技能管理体验, 解决多 Agent 技能重复安装和版本不一致的问题.  |
| [AITmpl Skills](https://www.aitmpl.com/skills) | AI 技能模板平台, 提供各类 AI Agent 技能模板和资源.  |
| [SkillsGate](https://skillsgate.ai) | 一站式 AI Agent 技能管理平台, 核心定位为「AI 技能的统一管理枢纽」, 支持 18+ 个 AI 编码代理(Claude Code、Cursor、Windsurf、GitHub Copilot、Codex CLI 等), 提供桌面应用、终端 UI 和 CLI 三种接口. 平台索引了 80,000+ 技能, 支持 AI 驱动的语义搜索, 实现跨代理技能管理、远程服务器连接、设置同步等核心功能. 安全方面提供技能扫描功能, 可检测提示注入、数据泄露等 8 类威胁, 并支持社区共享扫描结果, 是一个集发现、安装、管理、安全于一体的综合性 AI 技能平台. |
| [Claude Marketplaces](https://claudemarketplaces.com/) | 为 Claude Code 提供精选的插件、技能和 MCP 服务器的手工挑选目录, 通过安装次数、GitHub 星标和社区投票来维护质量, 确保只列出活跃使用的扩展. 核心功能包括: 提供可重用的 Claude Code 技能指令集(可通过单命令安装), 以及通过工具、API 和外部服务集成扩展代理的 MCP 服务器. 完全免费和开放, 即将支持社区投票和评论功能. |
| [YangSir Skills - Persona](https://skills.yangsir.net/domains/persona) | 专注于人格蒸馏与角色扮演的 AI Agent 技能平台, 核心定位为「人物认知操作系统的数字蒸馏器」. 该平台收录了 50+ 个人格相关技能, 涵盖决策制定、专家协作、创新思维、数字永生等多个维度, 支持将名人、导师、亲人、同事等各类人物的思维模式、决策框架、表达风格蒸馏成可运行的 AI 技能. 核心技术包括: 多源数据蒸馏(聊天记录、社交媒体、著作访谈等)、心智模型提取、人格特征建模、持续学习进化等. 典型使用场景包括: 模拟名人思维方式分析问题(如巴菲特投资视角、乔布斯产品思维)、数字永生与亲情陪伴、向上管理与职场沟通、个人决策质量提升、学术导师指导等. 平台技能普遍采用评分机制, 部分热门技能如「求是 Skill」(17.2K 使用)、「童锦程 Skill」(12.3K 使用)等已获得广泛用户认可. |
| [agent-skill.co](https://agent-skill.co) | 由 Hailey Cheng (Cheng Hei Lam) 维护的社区驱动型 AI Agent 技能索引仓库, 是 SKILL.md 开放标准的重要贡献者, 核心定位为「AI 智能体技能百科全书」. 该仓库收集了全球工程团队实际创建和使用的真实 Agent Skills, 区别于批量生成的技能库, 所有技能均经过社区验证和质量把控. 技术上采用纯文本 SKILL.md 格式, 无需安装配置即可使用, 兼容 Claude Code、Codex、Antigravity、Gemini CLI、Cursor、GitHub Copilot、Windsurf 等 10+ 主流 AI 工具. 内容覆盖 AI 平台模型、云基础设施、开发者工具、Google 生态、商业生产力、安全网络智能等 6 大领域, 收录了 Anthropic、OpenAI、Google、Cloudflare、Vercel、Microsoft 等 50+ 官方技能库及数百个社区技能, 是 AI 开发者发现、使用和分享高质量 Agent Skills 的核心枢纽. 参见 [heilcheng/awesome-agent-skills](https://github.com/heilcheng/awesome-agent-skills). |
| [lobehub](https://lobehub.com/zh/skills) | 面向每个 Agent 的 Skills 市场 |
| [skillhot](https://skillhot.savs-ai.com) | [savanna0425/skillhot](https://github.com/savanna0425/skillhot) 每天更新的开源 Agent Skills 中文发现站、分类索引与 GitHub 榜单发现适合你的 Agent Skills. 持续整理可安装的 Skills 与配套 Agent 工具, 用准确中文简介帮你更快选对.  |
| [](https://github.com/qufei1993/skills-hub) |
| [](https://linkly.ai/zh/skills) | Agent Skills 榜单. 每日更新的 Skills 排行榜, 根据安装量、增长趋势和社交热度排名, 排名靠前的都很实用 |

## Skills 集合仓库
-------

[2026/11/26, Daiyu @DAIYU_Ultra, 全球前 20 Skills 必装榜(图文版)](https://x.com/DAIYU_Ultra/status/2125938314805145995)

[2026/11/28, 程序员小灰 @XiaohuiAI666, Codex 最推荐的15个skill, 每一个都值得收藏！(11月最新版)](https://x.com/XiaohuiAI666/status/2126693611307974847) 这篇11月版“程序员小灰”文章介绍了15个实用的 Codex 全新 skill, 按“先找、再想、再做、最后交付”的顺序展开. find-skills 帮你检索并推荐要装的技能; brainstorming 和 writing-plans 用来在动手前理清需求、拆分任务. 做东西类的技能包括做网游的 phaser-2d-game、可交互图表 data-visualization、可复现分析笔记的 jupyter-notebook、生成艺术的 algorithmic-art、做 A3 海报的 canvas-design、动图 slack-gif-creator 和桌面宠物 hatch-pet. 干活与交付技能有教程生成 teach、会话交接 handoff、技能体检 plugin-eval、主题换肤 theme-factory 和安全审查 security-best-practices. 作者还提醒两个安装目录要同步、常用技能控制在二十个以内, 并给出三条心得: 优先选能直接出成果的、装完一定要验证、技能会过时但自己写下的规则能长期复用.


| 仓库 | 描述 |
|:---:|:----:|
| [anthropics/skills](https://github.com/anthropics/skills) | Anthropic 官方推出的 AI Agent 技能核心仓库, 是 SKILL.md 开放标准的源头, 收录了 PPTX 处理、代码调试、文档解析等标准化技能模板, 所有技能均经过官方验证, 适配 Claude 系列 AI 工具, 是构建合规、稳定 AI 技能的基础参考库. |
| [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) | Vercel 实验室主导的 AI Agent 技能库, 聚焦前端开发、云部署、自动化运维等场景, 技能与 Vercel 生态深度融合, 支持 Next.js、Vercel Deploy 等工具的自动化流程, 同时兼容主流 AI 编码助手, 主打开发效率提升. |
| [JackyST0/awesome-agent-skills](https://github.com/JackyST0/awesome-agent-skills) | 社区驱动的 AI Agent 技能精选清单, 汇总了全球优质的开源 Agent 技能, 按开发、办公、创意、科研等场景分类整理, 附带技能使用示例和适配工具说明, 是快速发现小众优质技能的一站式导航库. |
| [antfu/skills](https://github.com/antfu/skills) | 由 Vue/Vite 核心贡献者 Anthony Fu 打造的 前端生态专属 AI Agent 技能集合, 核心定位是为 AI 编程助手提供标准化的前端技术知识与最佳实践, 解决 AI 因训练数据滞后、不懂生态 "行规" 导致的代码不规范问题, 适配 Cursor、Claude Code 等主流 AI 工具, 是前端开发者提升 AI 辅助编程效率的核心工具库. |
| [ZhanlinCui/Agent-Skills-Hunter](https://github.com/ZhanlinCui/Agent-Skills-Hunter) | 聚焦 AI Agent 技能的检索与管理工具库, 提供技能自动爬取、分类、安全审计功能, 支持批量导入/导出技能, 可快速筛选符合 SKILL.md 标准的优质技能, 适配多平台 AI 工具的技能管理需求. |
| [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) | 一份精选的 Claude 技能、资源和工具列表, 用于定制 Claude AI 工作流程. |
| [Jeffallan/claude-skills](https://github.com/Jeffallan/claude-skills) | 涵盖语言、后端/前端框架、基础设施、API、测试、DevOps、安全、数据/机器学习和平台专家的 12 个类别共 66 项专业技能. |
| [muratcankoylan/Agent-Skills-for-Context-Engineering](https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering) | 一套全面且开放的智能体技能集合, 专注于构建生产级人工智能智能体系统的上下文工程原理. 这些技能传授了策划上下文的艺术与科学, 以在任何智能体平台上最大限度地提高智能体的效率. |
| [andysingal/llm-course](https://github.com/andysingal/llm-course/blob/main/claude/skills.md) | NA |
| [phuryn/pm-skills](https://github.com/phuryn/pm-skills) | PM 技能市场: AI 操作系统, 助力产品决策更佳. 65 项项目管理技能和 36 个链式工作流程, 分布在 8 个插件中. Claude Code、Cowork 等. 从发现到战略、执行、启动和增长. |
| [VoltAgent/awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills) | 一个精心策划的代理技能集合, 专注于实际工程团队创建和使用的真实世界代理技能. 包含来自 Anthropic、Google Labs、Vercel、Stripe、Cloudflare、Netlify、Trail of Bits、Sentry、Expo、Hugging Face 等领先开发团队的官方技能, 以及社区构建的技能. 兼容 Claude Code、Codex、Antigravity、Gemini CLI、Cursor、GitHub Copilot、OpenCode、Windsurf 等多个平台. 是贡献最多的代理技能仓库, 由社区共同构建和维护.  |
| [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) | 一个精选的 Claude Code 相关资源列表, 包含技能、代理、插件、钩子和其他增强 Claude Code 工作流程的工具. 涵盖了代理技能、工作流与知识指南、工具、状态栏、钩子、斜杠命令、CLAUDE.md 文件、替代客户端和官方文档等多个类别. 包含来自 Trail of Bits、Anthropic 等知名团队的专业技能, 以及社区贡献的各种工具和资源.  |
| [libukai/awesome-agent-skills](https://github.com/libukai/awesome-agent-skills) | 一个遵循少而精原则的优质 Skills 资源集合, 致力于收集和分享最优质的 Skills 教程、案例和实践, 帮助更多人轻松迈出搭建 Agent 的第一步. 包含技能标准介绍、安装方法、创建指南、优质教程和精选技能等内容, 涵盖编程辅助、技术开发、内容创作、产品使用等多个领域. 提供了增强插件 Agent Skills Toolkit, 帮助快速创建和改进 Agent Skills.  |
| [MicrosoftDocs/Agent-Skills](https://github.com/MicrosoftDocs/Agent-Skills) | 一个专为 Azure 云开发设计的高质量代理技能集合, 基于 Microsoft Learn 文档编译而成. 包含 193 个技能, 涵盖计算、集成、数据与分析、AI 与机器学习、安全与身份、网络、基础设施、管理和专业领域等 19 个类别. 兼容 Claude Code、Gemini CLI、Codex CLI、Antigravity IDE、GitHub Copilot、Cursor、OpenCode 和 AdaL CLI 等多个平台. 提供了基于角色的技能包, 帮助开发者快速上手.  |
| [travisvn/awesome-claude-skills](https://github.com/travisvn/awesome-claude-skills) | 一个精心策划的 Claude Skills 精选列表, 包含官方技能、社区技能、工具、教程和资源, 用于自定义 Claude AI 工作流程. 涵盖文档处理(docx、pdf、pptx、xlsx)、设计创意(算法艺术、画布设计、Slack GIF 创建器)、开发(前端设计、Web 构件构建、MCP 构建器)、通信(品牌指南、内部通信)等多个领域的官方技能, 以及社区贡献的各种技能如 iOS 模拟器、ffuf 网络模糊测试、Playwright 自动化等. 提供了详细的技能创建指南、最佳实践、安全建议和故障排除方法, 是 Claude Skills 生态系统的综合参考资源. |
| [zai-org/GLM-skills](https://github.com/zai-org/GLM-skills) | GLM 系列模型的官方技能集合, 设计用于包括 Claude Code、OpenCode、OpenClaw、AutoClaw 等代理架构. 整合了原本分布在各个模型仓库中的技能到一个统一的集合, 包含 GLM-V(多模态)、GLM-OCR、GLM-Image 等技能类别. 大多数技能需要 ZHIPU_API_KEY 环境变量. |
| [sickn33/antigravity-awesome-skills](https://github.com/sickn33/antigravity-awesome-skills) | 一个可安装的 GitHub 库, 包含 1,400+ 个代理技能, 适用于 Claude Code、Cursor、Codex CLI、Gemini CLI、Antigravity 等多个平台. 包含安装器 CLI、技能包、工作流和官方/社区技能集合, 提供了丰富的技能资源. |
| [Nanford/Nanford-skills](https://github.com/Nanford/Nanford-skills) | 个人技能工程集合, 持续沉淀个人高频工作流与实战方法论的 Skill 资产仓库. 通过 Git Submodule 引入了 Anthropic Official Skills 的核心规范与模板, 包含公众号爆款文章分析、PPT 生成、架构图生成、AI 信息差日报生成、原型设计等多种原创技能. |
| [helloianneo/awesome-claude-code-skills](https://github.com/helloianneo/awesome-claude-code-skills) | Claude Code 最实用的 Skills/Agents/Plugins 精选合集, 按场景分类, 带安装命令. 50+ 精选 Skills, 按场景分类, 带推荐等级, 持续更新. |
| [rohitg00/skillkit](https://github.com/rohitg00/skillkit) | SkillKit 是 AI Agent 技能的包管理器, 目标是解决不同 AI Agent(46+ 个)技能格式不兼容的问题. 技术特点: 1) 支持 31+ 个技能源, 可访问 400K+ 技能; 2) 自动在不同 Agent 格式间翻译转换; 3) 提供 REST API、MCP 服务器、Python 客户端等多种接口; 4) 支持技能会话记忆、AI 技能生成、团队协作等高级功能. 使用场景: 为 Claude Code、Cursor、Copilot 等多个 Agent 统一安装管理技能、跨平台技能分享、项目栈自动推荐技能、技能安全扫描与质量检测. |
| [am-will/codex-skills](https://github.com/am-will/codex-skills) | CodexSkills 是为 Codex/Agent 设计的技能集合, 目标是提供规划、文档访问、前端开发和浏览器自动化等核心能力. 技术特点: 1) Agent 编排技能(planner、plan-harder、parallel-task、llm-council)实现多 Agent 协同规划; 2) 文档访问技能支持 Context7、OpenAI Docs、GitHub 仓库等; 3) 包含 51 个 Codex Hook 捆绑包, 覆盖自动化、开发工具、Git 工作流、安全等; 4) 提供浏览器自动化(gemini-computer-use、agent-browser). 使用场景: 复杂项目规划与并行执行、多 Agent 协作决策、文档智能访问、前端开发最佳实践指导、浏览器自动化测试. |
| [ComposioHQ/awesome-codex-skills](https://github.com/ComposioHQ/awesome-codex-skills) | 一个精心策划的 Codex 实用技能集合, 目标是为 Codex CLI 和 API 提供自动化工作流的技能, 让 Codex 不仅生成文本, 还能发送邮件、创建 issue、发布 Slack 消息并在 1000+ 应用中执行操作. 技术特点: 1) 模块化技能设计, 每个技能包含 SKILL.md (带 YAML frontmatter)、scripts/、references/、assets/; 2) 提供技能安装器, 支持从 GitHub 一键安装; 3) 集成 Composio CLI 连接 1000+ 应用; 4) 渐进式披露设计, 保持上下文精简. 包含 6 大类别: 开发与代码工具(代码审查、代码库迁移、CI 修复、PR 审查等)、生产力与协作(会议记录、Notion 集成、工单分诊、发票整理等)、通信与写作(邮件润色、简历生成、变更日志等)、数据与分析(电子表格公式、竞争广告提取、Datadog 日志等)、Meta 与实用工具(品牌指南、画布设计、图片增强等)、以及 Bernstein 多 Agent 编排器. 使用场景: 多 Agent 协同开发、代码库迁移与重构、会议智能分析与行动追踪、Notion 知识管理与规范实现、跨 1000+ 应用的工作流自动化、CI/CD 问题自动修复、支持与工单智能处理、以及各种开发与办公场景的自动化任务.  |
| [waybarrios/opencode-power-pack](https://github.com/waybarrios/opencode-power-pack) | OpenCode Power Pack 是将 Anthropic 官方 Claude Code 技能完整移植到 OpenCode 平台的技能包, 核心目标是解决 OpenCode 原生支持 SKILL.md 格式但 Claude Code 官方插件多依赖 commands/agents 机制导致的兼容性问题. 技术特点: 1) 完整翻译 Claude Code 多 Agent 工作流为 OpenCode 兼容格式; 2) 包含 11 个精选技能, 覆盖代码审查(code-review)、安全审计(security-review)、功能开发(feature-dev)、前端设计(frontend-design)、技能创作(skill-creator)等核心场景; 3) 提供一键安装和自动更新机制, 支持从 GitHub 或本地克隆两种安装方式; 4) 与 obra/superpowers 完美配合, 前者提供元工作流技能, 后者补充领域专业能力. 使用场景: 高质量代码审查与安全审计、七阶段功能开发工作流、非 AI 审美化的前端设计、MCP 服务器构建、SKILL.md 文件创作、AGENTS.md/CLAUDE.md 文档审计与更新.  |
| [](https://github.com/sanjay3290/ai-skills) | 255 |
| [](https://github.com/openai/skills) | 18,507 |
| [](https://github.com/KKKKhazix/khazix-skills) | 数字生命卡兹克开源的 AI Skills 合集 | 8,287 |
| [](https://github.com/easychen/opc-methodology) | 15,660 |
| [](https://github.com/335812350/cyber-skills) | 2 |
| [](https://github.com/warpdotdev/oz-skills) | 785 |
| [](https://github.com/Xilinx/ross-ai-assistant) |
| [](https://github.com/AlanChen4/skills) | [better-clear-language](https://github.com/AlanChen4/skills/blob/main/skills/better-clear-language/SKILL.md), 用 [ASD-STE100(航空英语简化规范)](https://en.wikipedia.org/wiki/Simplified_Technical_English) 风格写英文, 消除含糊措辞和冗余填充词, 让 Agent 的说明文字短句、主动语态、含义清晰;<br>[better-codex-superfan](https://github.com/AlanChen4/skills/blob/main/skills/better-codex-superfan/SKILL.md) 把任务拆成 recurring(周期性)任务用 codex goals 跑, 并在两轮之间休眠, 作为某些场景的变通方案<br>[better-minimal-ship](https://github.com/AlanChen4/skills/blob/main/skills/better-minimal-ship/SKILL.md): 以最小改动交付代码, 开工前先和人对齐 scope, 禁止顺手扩面;<br>[better-one-by-one](https://github.com/AlanChen4/skills/blob/main/skills/better-one-by-one/SKILL.md) 把多条 issue / 任务逐条处理, 带进度追踪器, 不一次糊成一团;<br>[better-walkthrough](https://github.com/AlanChen4/skills/blob/main/skills/better-walkthrough/SKILL.md) 用 D2 图一步步讲清楚代码逻辑, 适合做代码走读和讲解. |
| [](https://github.com/julianromli/ai-skills) |

## 专用场景 Skills 合集
-------

| 项目 | 描述 | 支持 | 推荐星级 | Star 数量 |
|:---:|:----:|:---:|:-------:|:--------:|
| [anthropics/financial-services-plugins](https://github.com/anthropics/financial-services-plugins) | Anthropics 官方开源的 Claude 金融服务专属插件库, 基于 Claude for Enterprise 打造, 核心目标是将通用大模型 Claude 转化为精通投行、行研、私募、财富管理等领域的专业金融分析师. | ⭐⭐⭐⭐ |
| [mattpocock/skills](https://github.com/mattpocock/skills) | 代理技能集合, 扩展规划、开发和工具能力. 主要包括: 规划与设计(write-a-prd、prd-to-plan、prd-to-issues、grill-me、design-an-interface、request-refactor-plan)、开发(tdd、triage-issue、improve-codebase-architecture、migrate-to-shoehorn、scaffold-exercises)、工具与设置(setup-pre-commit、git-guardrails-claude-code)、写作与知识(write-a-skill、edit-article、ubiquitous-language、obsidian-vault) 等技能. | ⭐⭐⭐ |
| [dontbesilent2025/dbskill](https://github.com/dontbesilent2025/dbskill) | 基于 12,307 条推文提炼的商业诊断工具箱. [@dontbesilent](https://x.com/dontbesilent) 把自己发过的一万多条(12307)商业思考推文, 提炼成了一套 Claude Code Skills, 专门帮创业者和个体户做商业诊断. 核心工具包括: 商业模式诊断(dbs-diagnosis)、对标分析(dbs-benchmark)、内容创作诊断(dbs-content)、执行力诊断(dbs-unblock)、概念拆解(dbs-deconstruct). 提供完整的工作流: diagnosis → benchmark → content → unblock, deconstruct 可随时使用. 每个 SKILL.md 包含完整的方法论框架、诊断流程和说话风格定义, 开箱即用. 同时提供了进行 [dbs](https://github.com/dontbesilent2025/dbskill/tree/main/skills/dbs) 路由. 提供了类似 [garrytan/gstack](https://github.com/garrytan/gstack) 的功能, 但是更严苛. |
| [badlogic/pi-skills](https://github.com/badlogic/pi-skills) | 为 pi-coding-agent 提供的技能集合, 兼容 Claude Code、Codex CLI、Amp 和 Droid. 包含多个技能: Brave 搜索、浏览器工具、Google 日历/ Drive/ Gmail CLI、语音转文本、VS Code 集成、YouTube 转录等.  | 支持多种平台安装 | ⭐⭐⭐ |
| [MiniMax-AI/skills](https://github.com/MiniMax-AI/skills) | MiniMax 官方推出的 AI Agent 技能集合, 涵盖全栈开发、移动应用、视觉效果和办公文档处理等多个领域. 核心技能包括: 前端开发(React/Next.js、Tailwind CSS、动画效果)、全栈开发(API 设计、认证流程、实时功能)、Android/iOS 原生开发、GLSL 着色器开发、GIF 贴纸制作、PDF/PPTX/XLSX/DOCX 文档处理等. 技术栈集成了 MiniMax API 用于 AI 生成媒体资产, 支持多平台开发需求, 适用于从前端设计到后端架构的全流程开发场景.  | ⭐⭐⭐⭐ |
| [foryourhealth111-pixel/Vibe-Skills](https://github.com/foryourhealth111-pixel/Vibe-Skills) | 一个拥有 340+ 全栈能力矩阵的技能集合, 由 VCO 运行时统一治理. 核心目标是通过领域矩阵分类, 在正确的上下文节点自动唤起正确的工具, 无需手动遍历调用. 涵盖多个领域: 需求规划与产品管理、软件工程与架构设计、调试测试与质量保证、数据分析与统计建模、机器学习与 AI 工程、生命科学与生信计算、科学计算与数学逻辑、科研文献与学术写作、多媒体可视化与文档、外部集成与自动化部署. 技术上通过用户命令触发, AI 辅助治理发掘用户意图关键词, 再由关键词触发技能路由. 适用于从需求分析、代码开发到部署运维的全流程场景, 特别适合需要跨领域协作的复杂项目.  | ⭐⭐⭐ |
| [staruhub/ClaudeSkills](https://github.com/staruhub/ClaudeSkills) | 基于 Claude Code Skills 2.0 格式构建的高质量技能集合, 提升日常工作效率. 涵盖多个领域: 开发与架构(pair-programming 结对编程、security-audit 代码安全审计、solution-architect 系统设计、threejs-performance Three.js 性能优化)、产品与内容(product-manager PRD 写作、wechat-article-writer 微信文章创作、ppt-designer PPT 设计)、工具(a-share-analyst A 股分析等 | ⭐ |
| [NTCoding/claude-skillz](https://github.com/NTCoding/claude-skillz) | 为Claude Code提供可重用的技能和可组合的系统提示, 包含Claude Launcher和OpenCode Launcher. 核心功能: Claude Launcher(交互式系统提示和模型选择器, 支持两步选择和直接快捷方式)、OpenCode Launcher(从相同角色生成OpenCode代理)、12个预构建角色、可通过@引用加载的可重用技能(如独立研究、简洁输出、TDD流程等). 技术上支持基于前端matter的快捷方式、自动技能加载、冲突检测等. 适用于快速启动不同角色的Claude会话, 生成OpenCode代理, 应用各种专业技能到不同场景.  | ⭐⭐⭐⭐ |
| [zubair-trabzada/ai-marketing-claude](https://github.com/zubair-trabzada/ai-marketing-claude) | 为Claude Code提供全面的营销分析和自动化技能系统, 可审计网站营销、生成文案、构建电子邮件序列、创建内容日历、分析竞争对手并生成客户端就绪的PDF报告. 核心功能: 6维度营销审计(内容与消息传递、转化优化、SEO与可发现性、竞争定位、品牌与信任、增长与战略)、5个并行代理分析、14个子技能、PDF报告支持等. 技术上通过Python脚本辅助页面分析、竞争对手扫描、PDF生成等. 适用于营销机构、个体创业者和内容创作者, 可用于销售前分析、客户提案、优化自有网站等场景.  | ⭐⭐⭐⭐ |
| [huxiang1126/amass-roundtable](https://github.com/huxiang1126/amass-roundtable) | 一个基于 Claude Code 的圆桌会议工具, 三位集团高管(HR总监、总顾问、COO)围绕问题展开多视角讨论、博弈与决策. v1.1 新特性: Agent Teams 驱动 — 每位高管运行在独立上下文中, 真正的多角色独立思考, 不共享记忆, 避免观点趋同. 核心功能: 支持跨会话记忆、会议纪要自动归档、行动项追踪、可视化图表输出、动态角色扩展. 技术上通过安装脚本自动配置 Agent Teams 功能, 创建角色库和数据目录. 使用场景: 企业管理决策、问题分析、战略规划等需要多视角思考的复杂场景, 可用于讨论绩效考核、组织架构调整、业绩下滑原因分析、预算分配等议题.  | ⭐⭐⭐⭐ |
| [199-biotechnologies/claude-deep-research-skill](https://github.com/199-biotechnologies/claude-deep-research-skill) | 企业级研究引擎, 为Claude Code生成有引用支持的报告, 具有来源可信度评分、多提供商搜索和自动验证功能. 核心功能: 4种研究模式(Quick/Standard/Deep/UltraDeep)、8阶段研究流程、并行检索(5-10个并发搜索+2-3个专注子代理)、多提供商搜索集成(Brave/Serper/Exa/Jina/Firecrawl)、自动验证和引用检查、多格式输出(Markdown/HTML/PDF). 技术架构: 模块化设计, 包含SKILL.md入口点、参考文档、模板和脚本目录. 适用于需要深度研究和引用支持的场景, 如学术研究、市场分析、技术评估等.  | ⭐⭐⭐⭐⭐ |
| [himself65/finance-skills](https://github.com/himself65/finance-skills) | 一个为金融分析和交易提供的代理技能集合, 包含多种金融相关功能. 核心功能: 期权收益曲线图表生成(支持多种期权策略)、股票相关性分析(发现相关公司和配对交易 candidate)、金融数据获取(通过yfinance获取股票价格、财务报表等)、霍尔木兹海峡实时监控(航运、油价影响等)、社交媒体金融信息读取(Discord、Telegram、Twitter). 技术上遵循Agent Skills开放标准, 支持多种平台(Claude.ai、Claude Code等), 模块化设计, 支持交互式UI. 适用于金融分析、交易策略制定、市场情绪分析、地缘政治风险监控、投资决策支持等场景. [作者整理的 skills 集合](https://skills.himself65.com)  | ⭐⭐⭐ |
| [RKiding/Awesome-finance-skills](https://github.com/RKiding/Awesome-finance-skills) | 一个为AI代理提供金融分析能力的即插即用技能集合, 包含实时新闻、股票数据、情感分析、逻辑可视化和市场预测功能. 核心功能: 实时财经新闻聚合(10+信源)、逻辑链路可视化(传导链路图)、AI智能预测([shiyu-coder/Kronos](https://github.com/shiyu-coder/Kronos))、股票数据查询(A股/港股/美股)、情感分析(FinBERT/LLM)、投资信号追踪、专业研报生成、全网搜索与本地RAG. 技术上支持多种Agent框架(Antigravity、OpenCode、OpenClaw、Claude Code等), 模块化设计, 每个技能包含SKILL.md文件. 适用于金融市场分析、投资决策支持、市场趋势预测、财经新闻监控等场景.  | ⭐⭐⭐⭐ |
| [titanwings/colleague-skill](https://github.com/titanwings/colleague-skill) | 一个为Claude Code提供的同事技能生成工具, 可将同事的原材料(飞书消息、钉钉文档、邮件、截图等)转化为能替他工作的AI Skill. 核心功能: 支持多种数据来源(飞书、钉钉、PDF、图片、邮件、Markdown等)、生成包含Work Skill(工作能力)和Persona(性格)的完整Skill、支持多种个性标签和企业文化、具有进化机制(增量分析、对话纠正、版本管理). 技术上遵循AgentSkills开放标准, 包含飞书/钉钉自动采集工具、邮件解析、Skill文件管理和版本管理等功能. 适用于同事离职后知识传承、项目交接、经验积累等场景, 可生成具有同事技术规范和语气的AI Skill.  | ⭐⭐ |
| [ericosiu/ai-marketing-skills](https://github.com/ericosiu/ai-marketing-skills) | 为营销和销售团队提供开源的Claude Code技能, 包括完整的工作流程、脚本、评分算法、专家面板和自动化管道 | ericosiu | 营销实验、销售线索转化、内容质量评分、自动化外呼、SEO优化、财务分析 | ⭐⭐ |
| [phuryn/pm-skills](https://github.com/phuryn/pm-skills) | PM Skills Marketplace: 为产品经理提供AI操作系统, 用于做出更好的产品决策. 包含65个PM技能和36个链式工作流, 分布在8个插件中, 涵盖从发现、策略、执行、发布到增长的完整产品管理流程. 基于Teresa Torres、Marty Cagan、Alberto Savoia等的proven PM框架, 为Claude Code和Cowork设计, 同时技能兼容其他AI助手.  | ⭐⭐ |
| [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | 专注于营销任务的AI代理技能集合, 包含40+技能, 覆盖CRO(转化率优化)、文案写作、SEO、付费广告、增长工程、邮件营销、社区营销等营销全流程, 适配Claude Code、OpenAI Codex、Cursor、Windsurf等12种AI编码工具. 技术上以product-marketing-context为核心基础, 所有技能先读取产品营销上下文再执行任务, 技能间相互引用形成完整工作流(如copywriting ↔ page-cro ↔ ab-test-setup). 适用于技术营销人员、创始人、营销机构, 可用于销售前分析、客户提案、网站优化等场景.  | ⭐⭐⭐⭐ |
| [alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills) | 最全面的开源Claude Code技能库, 包含235个生产级技能和305个Python工具, 覆盖工程、产品、营销、合规、C级顾问等9大领域, 支持Claude Code、OpenAI Codex、Cursor、Aider等12种AI编码工具, 是最大的开源技能生态之一(5,200+ Stars). 技术特色: 所有Python工具纯stdlib(零依赖pip安装)、多工具自动转换脚本、技能安全审计、自我改进循环、Persona角色系统、轻量级编排协议. 适用于从 solo founder 到企业级的全场景AI代理赋能.  | ⭐⭐⭐⭐⭐ |
| [tradermonty/claude-trading-skills](https://github.com/tradermonty/claude-trading-skills) | 为股票投资者和交易者精心设计的Claude技能集合, 包含40+专业技能, 覆盖市场分析、技术分析、基本面分析、策略回测、投资组合管理等全交易流程. 技术上集成FMP(Financial Modeling Prep)、FINVIZ、Alpaca API, 支持Claude Web App和Claude Code双工作流, 包含自动技能改进流水线和自动技能生成流水线. 核心技能包括: Sector Analyst(板块轮动分析)、Technical Analyst(纯技术分析)、US Stock Analysis(美股深度研究)、Backtest Expert(专业回测框架)、CANSLIM Screener(成长股筛选)、Options Strategy Advisor(期权策略)等. 适用于系统化交易、市场研究、投资组合管理等场景.  | ⭐⭐⭐⭐ |
| [`RefoundAI/lenny-skills`](https://github.com/RefoundAI/lenny-skills) | 86个从 Lenny's Podcast 中提炼的产品管理技能, 由世界顶级产品领导者(包括 Shreyas Doshi、Marty Cagan、Elena Verna 等 90+位嘉宾)的智慧结晶, 专为产品经理、创始人和产品团队打造, 让 Claude 能协助完成真实产品工作. 目标: 将 100+ 期播客中的产品管理精华转化为 AI 代理可用的技能. 技术: 86 个 Markdown 格式的技能文件, 覆盖招聘与团队建设、用户研究与发现、战略与规划、交付与执行、领导力与协作、增长与变现、销售与上市、职业发展、AI 与技术等 9 大分类, 包括 writing-prds(写PRD)、evaluating-candidates(评估候选人)、stakeholder-alignment(利益相关者对齐)、prioritizing-roadmap(路线图优先级)等实用技能, 支持 CLI 一键安装. 使用场景: 撰写 PRD、评估候选人、设计产品策略、制定产品愿景、管理技术债务、运行有效会议、进行用户访谈、分析用户反馈、优化增长循环、设计定价策略、提升留存率、处理利益相关者关系等产品管理全流程.  | ⭐⭐⭐⭐ |
| [iamzifei/show-me-the-money](https://github.com/iamzifei/show-me-the-money) | 381 |

### 必装 Skills 集合
-------

[2026/11/06, zhouluobo @zhouluobo, WorkBuddy二十大神级skill, 装机必备. ](https://x.com/zhouluobo/status/2118653626017260015)

# 安装 Skills
-------

## 方式一: 使用 npx skills(推荐)
-------

```bash
# 安装公开的 skill
npx skills add <owner/repo>@skill

# 示例
npx skills add DayuanJiang/next-ai-draw-io@excalidraw-diagram-generator
npx skills add imxv/Pretty-mermaid-skills@pretty-mermaid
npx skills add axtonliu/smart-illustrator@smart-illustrator
npx skills add op7418/Humanizer-zh@humanizer-zh
npx skills add includewudi/oh-my-opencode-config@oh-my-opencode-config
npx skills add blader/claudeception@claudeception
```

## 方式二: 使用 Git 克隆

```bash
# 克隆到 Claude Code 的 skills 目录
git clone <repository-url> ~/.claude/skills/<skill-name>

# 示例
git clone https://github.com/DayuanJiang/next-ai-draw-io.git ~/.claude/skills/excalidraw-diagram-generator
git clone https://github.com/imxv/Pretty-mermaid-skills.git ~/.claude/skills/pretty-mermaid
git clone https://github.com/axtonliu/smart-illustrator.git ~/.claude/skills/smart-illustrator
git clone https://github.com/op7418/Humanizer-zh.git ~/.claude/skills/humanizer-zh
git clone https://github.com/includewudi/oh-my-opencode-config.git ~/.claude/skills/oh-my-opencode-config
git clone https://github.com/blader/claudeception.git ~/.claude/skills/claudeception
```

## 方式三: 手动复制

将 skill 目录复制到 Claude Code 的 skills 目录:

```bash
# macOS/Linux
cp -r skill-name ~/.claude/skills/

# Windows
xcopy skill-name %USERPROFILE%\.claude\skills\
```

# 使用 Skills

安装后, 重启 Claude Code 或重新加载 skills. Skills 会根据以下条件自动触发:

1. **语义匹配** - 根据用户请求的上下文自动加载相关技能
2. **触发词** - 在 SKILL.md 的 description 中定义的关键词
3. **命令触发** - 使用 `/skill-name` 命令手动触发

# 技能开发

如果你想创建自己的 Skill, 可以参考以下资源:

- **skill-creator** - 创建有效 Skills 的完整指南
- **claudeception** - 从工作会话中提取可重用知识的示例
- [Claude Code Skills 文档](https://docs.anthropic.com/en/docs/claude-code/skills)

# 贡献

欢迎提交 PR 添加新的 Skills 或改进现有 Skills.

# 许可

各 Skill 的许可请参考其各自的 LICENSE 文件.


# 参考
-------



| 集合 | 简要描述 |
|:---:|:-------:|
| [baoyu-skills](https://github.com/JimLiu/baoyu-skills) | 宝玉分享的 Claude Code 技能集, 提升日常工作效率. | `npx skills add jimliu/baoyu-skills` |
| [Top 50 Claude Skills & GitHub  Repos for AI — The Only List You  Need.](https://x.com/zodchiii/status/2034924354337714642) | Claude AI 技能与 GitHub 仓库 50 大——你唯一需要的清单. |
| [图解 Skill — 配套资源仓库](https://github.com/JimLiu/Illustrated-Agent-Skills) | 宝玉出品的《AI 提效实战指南--图解 Skill》 |
| [极客杰尼开源工具一览](https://jieni.ai/skills) | 公众号内容自动化. 公众号内容自动化是作者现在最重要的 Agent 工作流:  从 Markdown 写作到 AI 去痕、排版、配图、兼容性检查和草稿箱推送, md2wechat 让 Agent 可以接手整条发布链路. |


[2026/06/14, 阿良 @RealYDT, 昨天那条"把 Codex 技能列表中文化”的内容, 浏览量还不错. 这个需求其实挺真实: 很多人不是不会用 AI 工具, 而是被一堆英文技能名、插件名、说明挡住了. ](https://x.com/RealYDT/status/2065979256526733585)
