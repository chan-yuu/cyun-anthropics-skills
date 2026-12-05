# cyun-anthropics-skills

整理自 Anthropic Skills 及相关前端设计、内容创作、浏览器/桌面操控与工程工作流技能体系的个人归档仓库，共收录 63 个技能目录，涵盖文档处理、前端与视觉设计、文章配图/排版/翻译、文本去 AI 腔、Claude API / MCP 开发、浏览器与桌面交互、Google Workspace、Orca 编排、自动化测试、研发工作流、持久化文件规划与 Skill 制作等常用能力，兼容 Antigravity、Claude Code、Codex、Cursor 及 `npx skills`。

---

## 包含的 Skill 列表（共 63 个）

| Skill 名称 | 路径 | 核心功能简介 |
| :--- | :--- | :--- |
| `academy-guide` | `skills/academy-guide` | 匹配并推荐 Claude Academy 官方学习课程、教程与案例 |
| `algorithmic-art` | `skills/algorithmic-art` | 基于 p5.js 创建带随机种子和交互参数探索的算法艺术作品 |
| `audit` | `skills/audit` | 用户自定义的审查（audit）技能占位 |
| `baoyu-article-illustrator` | `skills/baoyu-article-illustrator` | 分析文章结构并按 Type × Style × Palette 三维策略生成文章配图 |
| `baoyu-cover-image` | `skills/baoyu-cover-image` | 按 5 个维度（类型/配色/渲染/文字/氛围）生成文章封面图 |
| `baoyu-diagram` | `skills/baoyu-diagram` | 基于 CSS 自定义属性构建支持深浅色主题切换的专业技术图表 |
| `baoyu-format-markdown` | `skills/baoyu-format-markdown` | 为纯文本或 Markdown 规范排版（Frontmatter、标题、摘要、加粗、列表与代码块） |
| `baoyu-image-gen` | `skills/baoyu-image-gen` | 聚合多模型提供商（OpenAI / Google / DashScope / Replicate 等）的 AI 生图工具 |
| `baoyu-infographic` | `skills/baoyu-infographic` | 21 种版式 × 22 种视觉风格的专业信息图（Infographic）生成 |
| `baoyu-markdown-to-html` | `skills/baoyu-markdown-to-html` | 将 Markdown 转为适配公众号等场景的样式化 HTML（含代码高亮、公式与 Mermaid 渲染） |
| `baoyu-podcast-summary` | `skills/baoyu-podcast-summary` | 将播客、访谈与圆桌对话逐字稿提炼为客观、面向读者的结构化摘要 |
| `baoyu-translate` | `skills/baoyu-translate` | 文章精翻与高质量多语言翻译工作流 |
| `baoyu-url-to-markdown` | `skills/baoyu-url-to-markdown` | 通过 `baoyu-fetch`（Chrome CDP + 站点适配器）抓取网页、X/Twitter、YouTube 等并转为 Markdown |
| `baoyu-xhs-images` | `skills/baoyu-xhs-images` | 面向小红书等平台的多图信息卡片系列生成（12 种画风、8 种版式、3 套配色） |
| `baoyu-youtube-transcript` | `skills/baoyu-youtube-transcript` | 按 URL / Video ID 下载 YouTube 字幕逐字稿与封面图，支持多语言、章节与说话人识别 |
| `brainstorming` | `skills/brainstorming` | 创意与功能设计前的头脑风暴与方案收敛工作流 |
| `brand-guidelines` | `skills/brand-guidelines` | 应用 Anthropic 品牌配色与字体排版规范 |
| `build-mcp-server` | `skills/build-mcp-server` | 构建 MCP Server 并将外部 API / 工具封装暴露给 Claude 的开发指南 |
| `built-in-browser` | `skills/built-in-browser` | Claude 桌面端内置浏览器面板（in-app browser）交互与操作规范 |
| `canvas-design` | `skills/canvas-design` | 基于视觉设计原则生成精美的 PNG / PDF 平面视觉作品 |
| `chrome-browser` | `skills/chrome-browser` | Claude in Chrome 扩展（`mcp__claude-in-chrome__*`）网页操作指南 |
| `claude-api` | `skills/claude-api` | Claude API / Anthropic SDK 开发参考（模型 ID、定价、流式、Tool Use、缓存、MCP、Agents 等） |
| `claude-md-improver` | `skills/claude-md-improver` | 扫描、审查并持续优化代码仓库中的 `CLAUDE.md` 指令文档 |
| `computer-use` | `skills/computer-use` | 控制本地桌面应用（Notes、Finder、系统设置等）的交互行为规范 |
| `deep-research` | `skills/deep-research` | 跨多信息源深度调研、方案对比分析与结构化报告撰写工作流 |
| `discernment-nudge` | `skills/discernment-nudge` | 在实质性建议、方案或分析结尾补充关键追问，辅助核查事实与假设 |
| `dispatching-parallel-agents` | `skills/dispatching-parallel-agents` | 针对多个无共享状态的独立任务进行并行 Agent 调度 |
| `doc-coauthoring` | `skills/doc-coauthoring` | 结构化文档协作共创工作流（方案、规范、提案等） |
| `docs` | `skills/docs` | Claude 可协作共享文档连接器（Docs）的创建与编辑路由规范 |
| `docx` | `skills/docx` | Word 文档（`.docx`）的创建、读取、编辑、批注与模板处理 |
| `executing-plans` | `skills/executing-plans` | 在当前会话中按步骤执行实施计划的工作流 |
| `frontend-design` | `skills/frontend-design` | 高质感、非模板化的前端界面与视觉美学设计指导 |
| `google-workspace` | `skills/google-workspace` | Google Drive、Docs、Sheets、Slides 连接器文件创建编辑规范与辅助脚本 |
| `hallmark` | `skills/hallmark` | 高质感网站与新页面视觉设计、Token 约束与去模板化审查工具套件（v2.0.0） |
| `humanizer` | `skills/humanizer` | 去除文本中的 AI 写作腔调与套路表达，在不改原意的前提下润色为自然人声（v4.0.0） |
| `impeccable` | `skills/impeccable` | 前端与移动端（Web/iOS/Android）界面设计、评审、打磨、动效、可访问性与设计系统工具套件（v4.12.0） |
| `import-memory` | `skills/import-memory` | 将其他 AI 助手导出的记忆以对话式、增量方式导入 Claude 记忆 |
| `internal-comms` | `skills/internal-comms` | 公司内部沟通材料编写（周报、更新、FAQ、公告等） |
| `mcp-builder` | `skills/mcp-builder` | 高质量 MCP（Model Context Protocol）服务端设计与构建指南 |
| `morning` | `skills/morning` | 将每日晨报渲染为样式化 HTML Artifact，或配置工作日定时晨报任务 |
| `orca-cli` | `skills/orca-cli` | 通过 `orca` CLI 管理 Orca worktree、终端、仓库、自动化及内置浏览器 |
| `orca-computer-use` | `skills/orca-computer-use` | 通过 `orca computer` 在后台驱动本地原生应用与外部浏览器 GUI |
| `orca-linear` | `skills/orca-linear` | 通过 Orca CLI 处理 Linear 工单状态流转、检索、PR 关联与评论 |
| `orchestration` | `skills/orchestration` | 在独立 Orca worker Agent 中分派、并行编排与回收多任务开发结果 |
| `pdf` | `skills/pdf` | PDF 文件读取、文本/表格提取、合并拆分、表单填写与生成 |
| `planning-with-files` | `skills/planning-with-files` | 基于磁盘 Markdown 文件（`task_plan.md` / `findings.md` / `progress.md`）的多步骤任务持久化规划系统（英文原版） |
| `planning-with-files-zh` | `skills/planning-with-files-zh` | `planning-with-files` 简体中文版 |
| `playground` | `skills/playground` | 生成自包含单文件交互式 HTML Playground，支持可视化控件配置与实时预览 |
| `pptx` | `skills/pptx` | PowerPoint 演示文稿（`.pptx` / `.potx`）的创建、解析、修改与排版 |
| `receiving-code-review` | `skills/receiving-code-review` | 严谨评估并落实代码评审意见，避免盲从与形式化认同 |
| `requesting-code-review` | `skills/requesting-code-review` | 完成任务或合并前发起结构化代码评审以核验需求达成度 |
| `skill-creator` | `skills/skill-creator` | 创建、修改、优化并评测 Agent Skill 的完整方法与工具 |
| `slack-gif-creator` | `skills/slack-gif-creator` | 面向 Slack 优化的动图（GIF）设计与校验工具集 |
| `subagent-driven-development` | `skills/subagent-driven-development` | 在当前会话中通过子 Agent 驱动执行含独立任务的实施计划 |
| `systematic-debugging` | `skills/systematic-debugging` | 遇到缺陷、测试失败或异常行为时的系统化根因定位与调试流程 |
| `template` | `skills/template` | 新建 Skill 的最小起步模板 |
| `theme-factory` | `skills/theme-factory` | 为幻灯片、文档、报告和网页应用统一视觉主题的工具箱 |
| `verification-before-completion` | `skills/verification-before-completion` | 宣称完成、修复或通过前强制执行验证命令并核对输出（证据优先） |
| `web-artifacts-builder` | `skills/web-artifacts-builder` | 使用现代前端技术栈构建复杂多组件 HTML Artifact |
| `webapp-testing` | `skills/webapp-testing` | 基于 Playwright 对本地 Web 应用进行交互验证与自动化测试 |
| `writing-plans` | `skills/writing-plans` | 动代码前将多步需求或规格拆解为可执行实施计划 |
| `writing-skills` | `skills/writing-skills` | 新建、编辑并在部署前验证 Agent Skill 的方法论与规范 |
| `xlsx` | `skills/xlsx` | 电子表格（`.xlsx`）的创建、数据分析、公式维护与格式化 |

---

## 快速安装与使用

### 1. 使用 `npx skills` 安装
```bash
npx skills add chan-yuu/cyun-anthropics-skills
```

### 2. 作为项目 Workspace 技能使用
```bash
mkdir -p /path/to/your/project/.agents/skills
cp -r skills/<skill-name> /path/to/your/project/.agents/skills/
```

### 3. 全局挂载至 Antigravity
```bash
mkdir -p ~/.gemini/config/skills
for s in skills/*; do
  ln -s "$(pwd)/$s" ~/.gemini/config/skills/$(basename "$s")
done
```

---

## 许可说明

各 Skill 子目录中均保留其原始许可文件（如 `LICENSE.txt`），具体条款请以对应目录内的说明为准。
