**简洁准确讲清楚 `.cursorrules`、`.cursor/skills/*.md`、`.trae/skills/*.md`、`.trae/rules/*.md`、`AGENTS.md` 和 自行编写规则、技能文档，利用 `npx skills add xxx` 安装技能，又或者先安装 skillhub ` curl -fsSL https://skillhub-1388575217.cos.ap-guangzhou.myqcloud.com/install/install.sh | bash` 安装腾讯skillhub，再使用 `skillhub install agent-browser` 技能，的完整指南** 告诉你在 Cursor / OpenClaw / Trae 这类 AI IDE 里**到底怎么用、什么时候用哪种方式**。

---

# 一、先记住这张总图（最重要）

```text
【行为控制层】
.cursorrules / .trae/rules/*.md / AGENTS.md

【能力描述层】
.skills/*.md（Cursor / Trae / OpenClaw）

【能力实现层】
MCP / 脚本 / 外部工具

【分发与安装层】
npx skills add / skillhub install
```

👉 一句话总结：

```text
Rules = 约束AI怎么思考
Skills = 告诉AI能做什么
MCP/工具 = 真正干活
SkillHub/npx = 下载这些能力
```

---

# 二、规则类文件（Rules）

## 1️⃣ `.cursorrules`（Cursor 专用）

Cursor 的全局规则文件

### 作用

* 约束 AI 行为（最强优先级之一）
* 长期生效

### 示例

```md
- 使用 TypeScript
- 所有函数必须有类型
- 修改代码必须附带解释
```

👉 特点：

* 自动加载
* 不需要手动引用

---

## 2️⃣ `.trae/rules/*.md`（Trae 规则）

Trae 的规则目录

### 结构

```text
.trae/
  rules/
    backend.md
    frontend.md
```

### 特点

* 模块化规则（比 `.cursorrules` 更细）
* 可按场景拆分

---

## 3️⃣ `AGENTS.md`（通用规范）

👉 多工具通用（Cursor / OpenClaw / Trae 都可能支持）

### 作用

* 定义 AI Agent 行为
* 比 rules 更“任务导向”

### 示例

```md
# Agent: Code Reviewer

## Goals
- 检查代码质量
- 提供改进建议
```

---

## ✔ Rules 总结

| 文件             | 定位          |
| -------------- | ----------- |
| `.cursorrules` | Cursor 全局规则 |
| `.trae/rules`  | Trae 模块化规则  |
| `AGENTS.md`    | Agent 行为定义  |

---

# 三、技能类文件（Skills）

## 1️⃣ `.cursor/skills/*.md`

Cursor 的技能目录

```text
.cursor/
  skills/
    refactor.md
    test.md
```

---

## 2️⃣ `.trae/skills/*.md`

Trae 的技能目录

```text
.trae/
  skills/
    api-call.md
```

---

## 3️⃣ OpenClaw skills（通用结构）

OpenClaw 更偏标准化：

```text
skills/
  my-skill/
    skill.md
    manifest.json
    tool.js
```

---

## 一个标准 skill（md版）

```md
# api-caller

## description
调用 API 并返回结果

## steps
1. 构造请求
2. 调用 MCP http.get
3. 返回 JSON
```

---

## ✔ Skills 本质

```text
告诉 AI：什么时候用什么工具做什么事
```

---

# 四、MCP（关键桥梁）

Model Context Protocol

👉 作用：

* 连接 AI 和工具
* skills 最终调用它

---

## 关系图

```text
md skill → AI理解 → 调用 MCP → 执行工具
```

---

# 五、三种“获取技能”的方式（重点）

---

## 方式 1：手写（最推荐）

```bash
.cursor/skills/*.md
```

### 优点

* 完全可控
* 最轻量
* 不依赖平台

👉 ✔ 适合你（有技术基础）

---

## 方式 2：`npx skills add`

```bash
npx skills add xxx
```

### 本质

* 从 GitHub / npm 下载 skill
* 放到本地

👉 ✔ 适合：

* 快速复用
* CLI 工具类 skill

---

## 方式 3：SkillHub（腾讯）

安装：

```bash
curl -fsSL https://skillhub-1388575217.cos.ap-guangzhou.myqcloud.com/install/install.sh | bash
```

使用：

```bash
skillhub install agent-browser
```

---

### SkillHub 本质

👉 **技能市场 + 运行时 + 管理系统**

---

# 六、三种方式对比（非常关键）

| 方式         | 本质     | 适合            |
| ---------- | ------ | ------------- |
| 手写 md      | prompt | 日常开发 ✅        |
| npx skills | 下载工具   | 轻量复用 ✅        |
| skillhub   | 平台生态   | agent系统 / 自动化 |

---

# 七、完整工程实践（推荐方案）

## ✔ 通用目录结构（强烈推荐）

```text
.ai/
  rules/
    coding.md
  skills/
    web-reader.md
  agents/
    AGENTS.md

.cursor/
  skills/ → 可软链到 .ai/skills

.trae/
  rules/
  skills/
```

---

## ✔ 工作流

### 1️⃣ 写规则

```text
控制AI行为
```

---

### 2️⃣ 写 skills（md）

```text
定义能力
```

---

### 3️⃣ 配 MCP

```text
提供工具
```

---

### 4️⃣ 必要时引入：

* `npx skills add`
* `skillhub install`

---

# 八、什么时候用哪种？

## ✔ 90% 场景（推荐）

```text
rules + md skills + MCP
```

👉 已经非常强

---

## ✔ 需要复用

```bash
npx skills add
```

---

## ✔ 需要 agent / 自动化系统

```bash
skillhub install
```

---

# 九、一句话记住全部

```text
.cursorrules / rules → 管AI
skills/*.md          → 告诉AI做什么
MCP                  → 真正执行
npx / skillhub       → 下载能力
```

---

# 十、你现在最优实践（直接照做）

👉 如果你现在开始搭环境：

### Step 1

```bash
mkdir -p .ai/{rules,skills}
```

---

### Step 2

* 写 `.cursorrules`
* 写 `.ai/skills/*.md`

---

### Step 3

接入 MCP（http / browser / fs）

---

### Step 4（可选）

```bash
npx skills add xxx
```

---

### Step 5（进阶）

```bash
skillhub install agent-browser
```

---

# 终极总结

👉 **你完全可以不用 SkillHub，靠：**

```text
.cursorrules + skills.md + MCP
```

👉 已经能实现一个“轻量 AI IDE 技能系统”

---