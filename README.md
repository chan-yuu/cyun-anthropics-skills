# cyun-anthropics-skills

整理自 Anthropic Skills 及相关前端设计技能体系的个人归档仓库，共收录 22 个技能目录，涵盖文档处理、前端与视觉设计、Claude API / MCP 开发、自动化测试与 Skill 制作等常用能力，兼容 Antigravity、Claude Code、Codex、Cursor 及 `npx skills`。

---

## 包含的 Skill 列表（共 22 个）

| Skill 名称 | 路径 | 核心功能简介 |
| :--- | :--- | :--- |
| `academy-guide` | `skills/academy-guide` | 匹配并推荐 Claude Academy 官方学习课程、教程与案例 |
| `algorithmic-art` | `skills/algorithmic-art` | 基于 p5.js 创建带随机种子和交互参数探索的算法艺术作品 |
| `audit` | `skills/audit` | 用户自定义的审查（audit）技能占位 |
| `brand-guidelines` | `skills/brand-guidelines` | 应用 Anthropic 品牌配色与字体排版规范 |
| `canvas-design` | `skills/canvas-design` | 基于视觉设计原则生成精美的 PNG / PDF 平面视觉作品 |
| `claude-api` | `skills/claude-api` | Claude API / Anthropic SDK 开发参考（模型 ID、定价、流式、Tool Use、缓存、MCP、Agents 等） |
| `discernment-nudge` | `skills/discernment-nudge` | 在实质性建议、方案或分析结尾补充关键追问，辅助核查事实与假设 |
| `doc-coauthoring` | `skills/doc-coauthoring` | 结构化文档协作共创工作流（方案、规范、提案等） |
| `docx` | `skills/docx` | Word 文档（`.docx`）的创建、读取、编辑、批注与模板处理 |
| `frontend-design` | `skills/frontend-design` | 高质感、非模板化的前端界面与视觉美学设计指导 |
| `impeccable` | `skills/impeccable` | 前端与移动端（Web/iOS/Android）界面设计、评审、打磨、动效、可访问性与设计系统工具套件（v4.12.0） |
| `internal-comms` | `skills/internal-comms` | 公司内部沟通材料编写（周报、更新、FAQ、公告等） |
| `mcp-builder` | `skills/mcp-builder` | 高质量 MCP（Model Context Protocol）服务端设计与构建指南 |
| `pdf` | `skills/pdf` | PDF 文件读取、文本/表格提取、合并拆分、表单填写与生成 |
| `pptx` | `skills/pptx` | PowerPoint 演示文稿（`.pptx` / `.potx`）的创建、解析、修改与排版 |
| `skill-creator` | `skills/skill-creator` | 创建、修改、优化并评测 Agent Skill 的完整方法与工具 |
| `slack-gif-creator` | `skills/slack-gif-creator` | 面向 Slack 优化的动图（GIF）设计与校验工具集 |
| `template` | `skills/template` | 新建 Skill 的最小起步模板 |
| `theme-factory` | `skills/theme-factory` | 为幻灯片、文档、报告和网页应用统一视觉主题的工具箱 |
| `web-artifacts-builder` | `skills/web-artifacts-builder` | 使用现代前端技术栈构建复杂多组件 HTML Artifact |
| `webapp-testing` | `skills/webapp-testing` | 基于 Playwright 对本地 Web 应用进行交互验证与自动化测试 |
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

各 Skill 子目录中均保留原始 `LICENSE.txt`（Apache License 2.0），具体条款请以对应目录内的许可文件为准。
