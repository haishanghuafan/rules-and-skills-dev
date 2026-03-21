# AI IDE 技能仓库完整指南

> 适用于在 AI IDE（如 Trae、Claude Code、Cursor 等）中开发项目时安装和使用技能

## 目录

- [仓库概览](#仓库概览)
- [核心技能仓库详解](#核心技能仓库详解)
- [规则与配置仓库](#规则与配置仓库)
- [参考项目](#参考项目)
- [快速安装指南](#快速安装指南)
- [按场景推荐](#按场景推荐)
- [在 Trae IDE 中使用](#在-trae-ide中使用)

---

## 仓库概览

| 仓库 | 类型 | 主要功能 | 推荐指数 | Trae 兼容性 |
|------|------|----------|----------|-------------|
| [antigravity-awesome-skills](#1-antigravity-awesome-skills) | 技能库 | 1273+ 可安装技能 | ⭐⭐⭐⭐⭐ | ✅ 支持 |
| [anthropics/skills](#2-anthropicsskills) | 官方技能 | Anthropic 官方文档处理技能 | ⭐⭐⭐⭐⭐ | ✅ 支持 |
| [openai/skills](#3-openaiskills) | 官方技能 | OpenAI Codex 技能目录 | ⭐⭐⭐⭐ | ✅ 支持 |
| [ui-ux-pro-max-skill](#4-ui-ux-pro-max-skill) | 设计系统 | 专业 UI/UX 设计系统生成 | ⭐⭐⭐⭐⭐ | ✅ 支持 |
| [vercel-labs/agent-skills](#5-vercel-labsagent-skills) | 前端技能 | React/Next.js/Vercel 最佳实践 | ⭐⭐⭐⭐⭐ | ✅ 支持 |
| [everything-claude-code](#6-everything-claude-code) | 综合系统 | 28 代理 + 116 技能 + 59 命令 | ⭐⭐⭐⭐⭐ | ⚠️ Claude 专用 |
| [awesome-claude-skills](#7-awesome-claude-skills) | 技能集合 | 精选 Claude 技能 | ⭐⭐⭐⭐ | ✅ 支持 |
| [awesome-cursorrules](#8-awesome-cursorrules) | 规则集合 | 250+ Cursor IDE 规则 | ⭐⭐⭐⭐ | ⚠️ Cursor 专用 |
| [awesome-openclaw-skills](#9-awesome-openclaw-skills) | 技能市场 | 5490+ OpenClaw 技能 | ⭐⭐⭐⭐⭐ | ✅ 支持 |
| [obra/superpowers](#10-obrasuperpowers) | 开发工作流 | 完整 TDD 开发流程 | ⭐⭐⭐⭐⭐ | ✅ 支持 |
| [vuejs-ai/skills](#11-vuejs-aiskills) | Vue 技能 | Vue 3 + Composition API | ⭐⭐⭐⭐⭐ | ✅ 支持 |
| [marketingskills](#12-marketingskills) | 营销技能 | 营销/SEO/CRO 技能 | ⭐⭐⭐ | ✅ 支持 |
| [obsidian-skills](#13-obsidian-skills) | Obsidian | Obsidian 笔记集成 | ⭐⭐⭐ | ✅ 支持 |
| [openclaw/skills](#14-openclawskills) | 官方技能 | OpenClaw 官方技能备份 | ⭐⭐⭐ | ✅ 支持 |
| [gin-vue-admin](#15-gin-vue-admin) | 全栈框架 | Go + Vue3 管理后台 | ⭐⭐⭐⭐ | 参考学习 |

---

## 核心技能仓库详解

### 1. antigravity-awesome-skills

**仓库**: https://github.com/sickn33/antigravity-awesome-skills

**功能**: 超大型可安装技能库，包含 1273+ 技能

**特点**:
- 支持 Claude Code、Cursor、Codex CLI、Gemini CLI、Antigravity、Kiro、OpenCode 等
- 涵盖：架构、开发、测试、安全、基础设施、数据与 AI、业务、营销
- 包含精选 bundles（角色技能包）和 workflows（工作流程）
- CLI 安装工具

**安装方式**:
```bash
# 默认安装到 ~/.gemini/antigravity/skills
npx antigravity-awesome-skills

# 指定路径安装
npx antigravity-awesome-skills --path ~/.openclaw/skills

# 针对特定工具安装
npx antigravity-awesome-skills --claude     # Claude Code
npx antigravity-awesome-skills --cursor     # Cursor
npx antigravity-awesome-skills --gemini     # Gemini CLI
npx antigravity-awesome-skills --codex      # Codex CLI
npx antigravity-awesome-skills --antigravity # Antigravity
```

**在 Trae 中使用**:
```bash
npx antigravity-awesome-skills --path ~/.openclaw/skills
```

**使用示例**:
```
"Use @brainstorming to plan a SaaS MVP"
"Use @test-driven-development to implement this feature"
```

**推荐技能**:
- `@brainstorming` - 计划前的头脑风暴
- `@architecture` - 系统和组件设计
- `@test-driven-development` - TDD 开发
- `@security-auditor` - 安全审查
- `@api-design-principles` - API 设计

---

### 2. anthropics/skills

**仓库**: https://github.com/anthropics/skills

**功能**: Anthropic 官方技能仓库

**特点**:
- 官方维护，质量有保证
- 包含文档处理技能（DOCX、PDF、PPTX、XLSX）
- 品牌指南、内部沟通等企业技能
- 遵循 Agent Skills 规范

**安装方式**:
```bash
# Claude Code
/plugin marketplace add anthropics/skills
/plugin install document-skills@anthropic-agent-skills
/plugin install example-skills@anthropic-agent-skills
```

**在 Trae 中使用**:
```bash
# 手动复制到技能目录
git clone https://github.com/anthropics/skills.git
cp -r skills/skills/* ~/.openclaw/skills/
```

**使用示例**:
```
"Use the PDF skill to extract form fields from document.pdf"
"Use the DOCX skill to create a report with our brand guidelines"
```

---

### 3. openai/skills

**仓库**: https://github.com/openai/skills

**功能**: OpenAI Codex 官方技能目录

**特点**:
- 遵循 Agent Skills 开放标准 (agentskills.io)
- 技能自动安装到最新版本 Codex
- 支持 curated（精选）和 experimental（实验）技能

**安装方式**:
```bash
# 在 Codex CLI 中
$skill-installer gh-address-comments

# 安装实验性技能
$skill-installer install https://github.com/openai/skills/tree/main/skills/.experimental/create-plan
```

**在 Trae 中使用**:
```bash
git clone https://github.com/openai/skills.git
cp -r skills/.curated/* ~/.openclaw/skills/
```

---

### 4. ui-ux-pro-max-skill

**仓库**: https://github.com/nextlevelbuilder/ui-ux-pro-max-skill

**功能**: 专业 UI/UX 设计系统生成器

**特点**:
- v2.0 新增智能设计系统生成器
- 161 个行业特定推理规则
- 67 种 UI 风格
- 161 种配色方案
- 57 种字体搭配
- 支持 React、Vue、SwiftUI、Flutter 等

**安装方式**:
```bash
# CLI 安装（推荐）
npm install -g uipro-cli
uipro init --ai claude      # Claude Code
uipro init --ai cursor      # Cursor
uipro init --ai antigravity # Antigravity
uipro init --ai copilot     # GitHub Copilot
uipro init --ai trae        # Trae ⭐
uipro init --ai opencode    # OpenCode
uipro init --ai all         # 所有助手

# Claude Code 插件市场
/plugin marketplace add nextlevelbuilder/ui-ux-pro-max-skill
/plugin install ui-ux-pro-max@ui-ux-pro-max-skill
```

**在 Trae 中使用**:
```bash
# 安装 CLI
npm install -g uipro-cli

# 为 Trae 安装
uipro init --ai trae

# 或者手动安装
mkdir -p ~/.openclaw/skills
git clone https://github.com/nextlevelbuilder/ui-ux-pro-max-skill.git
cp -r ui-ux-pro-max-skill/.trae/* ~/.openclaw/skills/
```

**使用示例**:
```
"Build a landing page for my SaaS product"
"Create a dashboard for healthcare analytics"
"Design a portfolio website with dark mode"
```

**高级用法 - 生成设计系统**:
```bash
# 生成 ASCII 格式设计系统
python3 .openclaw/skills/ui-ux-pro-max/scripts/search.py \
  "beauty spa wellness" --design-system -p "Serenity Spa"

# 生成 Markdown 格式并持久化
python3 .openclaw/skills/ui-ux-pro-max/scripts/search.py \
  "SaaS dashboard" --design-system --persist -p "MyApp"
```

---

### 5. vercel-labs/agent-skills

**仓库**: https://github.com/vercel-labs/agent-skills

**功能**: Vercel 官方前端技能

**包含技能**:
- `react-best-practices` - React + Next.js 性能优化（40+ 规则）
- `web-design-guidelines` - 100+ Web 界面最佳实践
- `react-native-guidelines` - React Native 最佳实践
- `composition-patterns` - React 组合模式
- `vercel-deploy-claimable` - Vercel 快速部署

**安装方式**:
```bash
npx skills add vercel-labs/agent-skills
```

**在 Trae 中使用**:
```bash
# 方式一：使用 skills CLI
npx skills add vercel-labs/agent-skills

# 方式二：手动安装
git clone https://github.com/vercel-labs/agent-skills.git
mkdir -p ~/.openclaw/skills
cp -r agent-skills/skills/* ~/.openclaw/skills/
```

**使用示例**:
```
"Deploy my app to Vercel"
"Review this React component for performance issues"
"Help me optimize this Next.js page"
```

---

### 6. everything-claude-code

**仓库**: https://github.com/affaan-m/everything-claude-code

**功能**: Claude Code 性能优化系统（Anthropic Hackathon 获胜者）

**特点**:
- 28 个专业代理
- 116 个技能
- 59 个命令
- 跨平台支持（Claude Code、Cursor、OpenCode、Codex）
- 包含 hooks、instincts、memory 优化

**⚠️ 注意**: 主要为 Claude Code 设计，但可通过组件复制在其他工具中使用

**安装方式**:
```bash
# Claude Code 插件市场
/plugin marketplace add affaan-m/everything-claude-code
/plugin install everything-claude-code@everything-claude-code

# 规则需要单独安装
git clone https://github.com/affaan-m/everything-claude-code.git
cd everything-claude-code
npm install
./install.sh typescript    # macOS/Linux
# 或
.\install.ps1 typescript   # Windows
```

**在 Trae 中使用**（部分功能）:
```bash
# 仅安装技能（不含 Claude 专用代理）
git clone https://github.com/affaan-m/everything-claude-code.git
cp -r everything-claude-code/skills/* ~/.openclaw/skills/
cp -r everything-claude-code/commands/* ~/.openclaw/commands/
```

**推荐组件**:
- `frontend-patterns/` - React + Next.js 模式
- `backend-patterns/` - API + 数据库模式
- `tdd-workflow/` - TDD 方法论
- `security-review/` - 安全检查清单

---

### 7. awesome-claude-skills

**仓库**: https://github.com/ComposioHQ/awesome-claude-skills

**功能**: Claude 技能精选集合

**包含类别**:
- 文档处理（DOCX、PDF、PPTX、XLSX）
- 开发与代码工具
- 数据与分析
- 商业与营销
- 安全与系统
- 创意与媒体
- Composio 集成的 78+ SaaS 应用自动化

**安装方式**:
```bash
# 安装到 Claude Code
mkdir -p ~/.config/claude-code/skills/
git clone https://github.com/ComposioHQ/awesome-claude-skills.git
cp -r awesome-claude-skills/skills/* ~/.config/claude-code/skills/
```

**在 Trae 中使用**:
```bash
git clone https://github.com/ComposioHQ/awesome-claude-skills.git
mkdir -p ~/.openclaw/skills
cp -r awesome-claude-skills/skills/* ~/.openclaw/skills/
```

**推荐技能**:
- `prompt-engineering` - 提示工程
- `Skill Creator` - 创建自定义技能
- `software-architecture` - 软件架构
- `test-driven-development` - TDD

---

### 8. awesome-cursorrules

**仓库**: https://github.com/PatrickJS/awesome-cursorrules

**功能**: Cursor IDE 规则文件集合

**⚠️ 注意**: 主要是 Cursor IDE 专用规则，但规则可提取用于其他 IDE

**包含规则**:
- 前端框架（React、Vue、Angular、Next.js、Qwik、SvelteKit）
- 后端（Node.js、Python/FastAPI、Django、Go、Rails、Laravel）
- 移动开发（React Native、SwiftUI、Flutter、UIKit）
- 数据库与 API
- 测试（Cypress、Playwright、Jest）
- CSS 样式（Tailwind、Chakra UI、Styled Components）

**使用方式**:
```bash
# 克隆仓库
git clone https://github.com/PatrickJS/awesome-cursorrules.git

# 查找适合的规则
ls awesome-cursorrules/rules/

# 复制到项目根目录
cp awesome-cursorrules/rules/react-typescript-cursorrules-prompt-file/.cursorrules ./project/
```

**适用 Django + Vue3 的规则**:
```bash
# Vue 3
cp awesome-cursorrules/rules/vue3-*-cursorrules-prompt-file/.cursorrules ./

# Django/Python
cp awesome-cursorrules/rules/python-*-cursorrules-prompt-file/.cursorrules ./

# Next.js (如果前端用 Next.js)
cp awesome-cursorrules/rules/nextjs-*-cursorrules-prompt-file/.cursorrules ./
```

---

### 9. awesome-openclaw-skills

**仓库**: https://github.com/VoltAgent/awesome-openclaw-skills

**功能**: OpenClaw 官方技能市场精选（5490+ 技能）

**特点**:
- 最大的 AI 技能集合之一
- 按类别组织（Git、DevOps、Web 前端、安全等）
- 经过安全筛选
- 可通过 ClawHub 安装

**安装方式**:
```bash
# 使用 ClawHub CLI
clawhub install <skill-slug>

# 查看可用技能
clawhub search <keyword>

# 手动安装
git clone https://github.com/VoltAgent/awesome-openclaw-skills.git
cp -r skills/<skill-name> ~/.openclaw/skills/
```

**推荐技能分类**:

| 类别 | 数量 | 推荐技能 |
|------|------|----------|
| Web & Frontend | 938 | `actionbook`, `agent-analytics` |
| DevOps & Cloud | 409 | `agentic-devops`, `docker-patterns` |
| Git & GitHub | 170 | `agent-commons`, `auto-pr-merger` |
| Browser & Automation | 335 | `agent-browser`, `playwright` |
| Security | 54 | `agentic-security-audit`, `threat-hunting` |

---

### 10. obra/superpowers

**仓库**: https://github.com/obra/superpowers

**功能**: 完整软件开发工作流

**特点**:
- TDD 开发方法论
- Socratic 设计精化
- 子代理驱动开发
- Git worktree 支持
- 自动触发技能，无需手动调用

**安装方式**:
```bash
# Claude Code 插件市场
/plugin marketplace add obra/superpowers-marketplace
/plugin install superpowers@superpowers-marketplace

# Claude Code 官方市场
/plugin install superpowers@claude-plugins-official

# Codex
# 告诉 Codex:
Fetch and follow instructions from https://raw.githubusercontent.com/obra/superpowers/refs/heads/main/.codex/INSTALL.md

# Gemini CLI
gemini extensions install https://github.com/obra/superpowers
```

**在 Trae 中使用**:
```bash
git clone https://github.com/obra/superpowers.git
mkdir -p ~/.openclaw/skills
cp -r superpowers/skills/* ~/.openclaw/skills/
```

**核心工作流**:
1. `brainstorming` - 编写代码前的设计讨论
2. `writing-plans` - 详细实施计划
3. `subagent-driven-development` - 子代理驱动开发
4. `test-driven-development` - 红/绿/重构 TDD
5. `finishing-a-development-branch` - 完成开发分支

**使用示例**:
```
"Help me plan this feature"
"Let's debug this issue"
"Start a new development branch"
```

---

### 11. vuejs-ai/skills

**仓库**: https://github.com/vuejs-ai/skills

**功能**: Vue 3 官方 AI 技能

**包含技能**:
| 技能 | 描述 |
|------|------|
| `vue-best-practices` | Vue 3 + Composition API + TypeScript 最佳实践 |
| `vue-options-api-best-practices` | Options API 最佳实践 |
| `vue-router-best-practices` | Vue Router 4 |
| `vue-pinia-best-practices` | Pinia 状态管理 |
| `vue-testing-best-practices` | Vitest + Vue Test Utils |
| `vue-jsx-best-practices` | Vue JSX |
| `vue-debug-guides` | Vue 调试指南 |
| `create-adaptable-composable` | 可复用组合式函数 |

**安装方式**:
```bash
npx skills add vuejs-ai/skills

# Claude Code
/plugin marketplace add vuejs-ai/skills
/plugin install vue-best-practices@vue-skills
```

**在 Trae 中使用**:
```bash
npx skills add vuejs-ai/skills
# 或手动
git clone https://github.com/vuejs-ai/skills.git
cp -r skills/* ~/.openclaw/skills/
```

**使用示例**:
```
Use vue skill: 创建一个待办事项应用
Use vue skill: 设计一个可复用的表单验证 composable
```

**⚠️ 注意**: 为获得最佳效果，在提示词前加 `Use vue skill:` 以确保技能被触发

---

### 12. marketingskills

**仓库**: https://github.com/coreyhaines31/marketingskills

**功能**: 营销 AI 技能集合

**包含技能**:
- **转化优化**: page-cro, signup-flow-cro, form-cro, popup-cro
- **内容与文案**: copywriting, copy-editing, cold-email, email-sequence
- **SEO**: seo-audit, ai-seo, programmatic-seo, schema-markup
- **分析**: analytics-tracking, ab-test-setup
- **战略**: pricing-strategy, launch-strategy, competitor-alternatives

**安装方式**:
```bash
npx skills add coreyhaines31/marketingskills

# Claude Code 插件
/plugin marketplace add coreyhaines31/marketingskills
/plugin install marketing-skills
```

**在 Trae 中使用**:
```bash
git clone https://github.com/coreyhaines31/marketingskills.git
cp -r marketingskills/skills/* ~/.openclaw/skills/
```

**使用示例**:
```
"Help me optimize this landing page for conversions"
"Write homepage copy for my SaaS"
"Create a 5-email welcome sequence"
```

---

### 13. obsidian-skills

**仓库**: https://github.com/kepano/obsidian-skills

**功能**: Obsidian 笔记集成技能

**包含技能**:
| 技能 | 描述 |
|------|------|
| `obsidian-markdown` | Obsidian Markdown 语法（wikilinks、embeds、callouts） |
| `obsidian-bases` | Obsidian Bases 数据库 |
| `json-canvas` | JSON Canvas 文件 |
| `obsidian-cli` | Obsidian CLI 操作 |
| `defuddle` | 从网页提取干净 Markdown |

**安装方式**:
```bash
# Claude Code
/plugin marketplace add kepano/obsidian-skills
/plugin install obsidian@obsidian-skills

# OpenCode
git clone https://github.com/kepano/obsidian-skills.git ~/.openclaw/skills/obsidian-skills
```

**在 Trae 中使用**:
```bash
git clone https://github.com/kepano/obsidian-skills.git
cp -r obsidian-skills/skills/* ~/.openclaw/skills/
```

**使用示例**:
```
"Use obsidian-markdown to create a note with wikilinks and embeds"
"Extract clean markdown from this webpage"
```

---

### 14. openclaw/skills

**仓库**: https://github.com/openclaw/skills

**功能**: OpenClaw 官方技能备份

**特点**:
- OpenClaw 技能官方存档
- 可通过 ClawHub (clawdhub.com) 浏览和安装
- 包含 13000+ 社区技能

**⚠️ 注意**: 主要是存档，建议通过 ClawHub 安装最新版本

**安装方式**:
```bash
# 通过 ClawHub 安装
clawhub install <skill-name>

# 或克隆存档
git clone https://github.com/openclaw/skills.git
```

---

### 15. gin-vue-admin

**仓库**: https://github.com/flipped-aurora/gin-vue-admin

**功能**: Go + Vue3 全栈管理后台框架

**特点**:
- Gin (Go) + Vue3 + Element Plus
- JWT 鉴权 + Casbin 权限管理
- 代码生成器
- 表单生成器
- 内置 AI 辅助开发 (GvaClaw)
- Swagger API 文档

**⚠️ 注意**: 这是参考项目，不是技能仓库

**技术栈**:
- 后端: Go + Gin + GORM + Redis
- 前端: Vue3 + Element Plus + Pinia + Vue Router
- 数据库: MySQL
- 部署: Docker

**参考价值**:
- 前端架构（Vue3 + Element Plus）
- 权限管理设计
- 代码生成器理念
- AI 辅助开发集成

---

## 快速安装指南

### 对于 Trae IDE

```bash
# 1. 创建技能目录
mkdir -p ~/.openclaw/skills

# 2. 安装核心技能
# Vue 3 技能
git clone https://github.com/vuejs-ai/skills.git
cp -r vuejs-ai/skills/* ~/.openclaw/skills/

# UI/UX 设计技能
npm install -g uipro-cli
uipro init --ai opencode
cp -r uipro-cli-output/* ~/.openclaw/skills/

# Antigravity 技能库
npx antigravity-awesome-skills --path ~/.openclaw/skills

# Vercel 前端技能
npx skills add vercel-labs/agent-skills

# OpenClaw 技能市场
git clone https://github.com/VoltAgent/awesome-openclaw-skills.git
# 通过 clawhub install <skill> 安装所需技能

# 3. 验证安装
ls ~/.openclaw/skills/
```

### 对于 Claude Code

```bash
# 1. 添加插件市场
/plugin marketplace add nextlevelbuilder/ui-ux-pro-max-skill
/plugin marketplace add vuejs-ai/skills
/plugin marketplace add obra/superpowers-marketplace
/plugin marketplace add kepano/obsidian-skills

# 2. 安装技能
/plugin install ui-ux-pro-max@ui-ux-pro-max-skill
/plugin install vue-best-practices@vue-skills
/plugin install superpowers@superpowers-marketplace

# 3. Antigravity 技能库
npx antigravity-awesome-skills --claude
```

### 对于 Cursor

```bash
# 1. 克隆规则
git clone https://github.com/PatrickJS/awesome-cursorrules.git

# 2. 复制需要的规则到项目
cp rules/react-typescript-cursorrules-prompt-file/.cursorrules ./
cp rules/vue3-*-cursorrules-prompt-file/.cursorrules ./

# 3. 安装技能
npx skills add vuejs-ai/skills --cursor
npx skills add vercel-labs/agent-skills
```

---

## 按场景推荐

### 场景 1: Vue 3 前端开发

**推荐安装**:
```bash
# Vue 官方技能
npx skills add vuejs-ai/skills

# Vue/Vite/Nuxt 专家技能
npx skills add antfu/skills

# UI/UX 设计
npm install -g uipro-cli
uipro init --ai trae

# Vercel 前端技能
npx skills add vercel-labs/agent-skills

# Antigravity 技能库
npx antigravity-awesome-skills --path ~/.openclaw/skills
```

**使用技能**:
```
"Use vue skill: 创建一个响应式导航栏组件"
"Use ui-ux-pro-max: 为我的 Vue3 应用生成设计系统"
```

### 场景 2: Django 后端开发

**推荐安装**:
```bash
# 从 awesome-cursorrules 获取 Django 规则
git clone https://github.com/PatrickJS/awesome-cursorrules.git
cp awesome-cursorrules/rules/python-django-*/.cursorrules ./

# Antigravity 技能库
npx antigravity-awesome-skills --path ~/.openclaw/skills
```

**使用技能**:
```
"Use @api-design-principles to design my REST API"
"Use @brainstorming to plan the authentication system"
```

### 场景 3: 全栈前后端分离项目

**推荐安装**:
```bash
# 前端
npx skills add vuejs-ai/skills
npx skills add antfu/skills

# 后端规则
git clone https://github.com/PatrickJS/awesome-cursorrules.git
cp awesome-cursorrules/rules/python-django-*/.cursorrules backend/
cp awesome-cursorrules/rules/typescript-*-cursorrules-prompt-file/.cursorrules frontend/

# UI/UX
npm install -g uipro-cli
uipro init --ai trae

# Antigravity
npx antigravity-awesome-skills --path ~/.openclaw/skills
```

**使用工作流**:
```
"Use @brainstorming to design a user management module"
"Use vue skill: Implement the frontend with Vue 3"
"Follow Django best practices for the API"
```

### 场景 4: AI 产品开发

**推荐安装**:
```bash
# UI/UX 设计系统
npm install -g uipro-cli
uipro init --ai trae

# Antigravity 技能库（包含 AI 相关技能）
npx antigravity-awesome-skills --path ~/.openclaw/skills

# Vercel 部署
npx skills add vercel-labs/agent-skills
```

**使用技能**:
```
"Use ui-ux-pro-max: Generate an AI-native design system"
"Deploy my app to Vercel"
"Use @prompt-engineering to improve my AI prompts"
```

---

## 在 Trae IDE 中使用

### 安装步骤

1. **安装技能 CLI**（如果支持）:
```bash
npm install -g uipro-cli
npm install -g antigravity-awesome-skills
```

2. **创建技能目录**:
```bash
mkdir -p ~/.openclaw/skills
```

3. **安装技能**:
```bash
# Vue 技能
npx skills add vuejs-ai/skills

# Antigravity（支持 Trae）
npx antigravity-awesome-skills --path ~/.openclaw/skills

# UI/UX Pro Max
uipro init --ai opencode
```

4. **验证安装**:
```bash
ls ~/.openclaw/skills/
```

### 使用方式

在 Trae IDE 中，直接用自然语言调用技能：

```
# Vue 开发
"Use vue skill: 创建用户列表组件"
"Use vue-pinia skill: 设计一个认证状态管理"

# UI/UX
"Use ui-ux-pro-max: 为这个页面生成配色方案"

# 部署
"Deploy this to Vercel"
```

### Superpowers 在 Trae 中

```bash
git clone https://github.com/obra/superpowers.git
cp -r superpowers/skills/* ~/.openclaw/skills/
```

Superpowers 会自动触发，无需手动调用。

---

## 安全注意事项

1. **审查来源**: 优先使用官方或知名维护者的技能
2. **检查权限**: 安装前查看技能请求的权限
3. **隔离测试**: 在非生产环境测试新技能
4. **定期更新**: 保持技能版本最新
5. **VirusTotal**: 使用 ClawHub 的安全扫描功能检查技能

---

## 资源链接

- [Agent Skills 规范](https://agentskills.io)
- [ClawHub - OpenClaw 技能市场](https://clawdhub.com)
- [Anthropic Claude 文档](https://docs.anthropic.com)
- [OpenAI Codex 文档](https://docs.codex.com)

---

*最后更新: 2026-03-21*
