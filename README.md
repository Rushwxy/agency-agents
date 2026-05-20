# Agency Agents 精简中文版

> 基于 [msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents) 的定制化精简版本
> 原项目：144 个 skill / 14 个部门
> 本版本：14 个精选 skill，全部翻译为中文，适配 WorkBuddy 格式

---

## 包含的 Skill（按优先级排序）

| # | Skill | 领域 | 说明 |
|---|-------|------|------|
| 001 | 🧭 产品经理 | 产品 | 完整 PRD 模板、RICE 评分、Now/Next/Later 路线图、GTM 上市简报 |
| 002 | 🔗 飞书集成开发 | 工程 | 飞书 Bot/卡片/审批/Bitable/SSO/小程序，含完整代码示例 |
| 003 | 🔭 趋势研究员 | 产品 | 市场情报、竞争分析、趋势识别、技术侦察 |
| 004 | 📄 文档生成器 | 专项 | PDF/PPTX/DOCX/XLSX 代码化生成 |
| 005 | 🔌 MCP 构建器 | 专项 | Model Context Protocol 服务器开发，TypeScript/Python 双栈 |
| 006 | 🗃️ ZK 管家 | 专项 | Zettelkasten 原子笔记管理、Luhmann 四原则验证 |
| 007 | 🔍 投资研究员 | 财务 | 机构级投资研究、DCF/可比估值、多空双向论证 |
| 008 | 🗺️ 工作流架构师 | 专项 | 工作流发现与映射、四视图注册表、构建就绪规格 |
| 009 | 🎛️ Agent 编排器 | 专项 | 多 Agent 自主编排、Dev-QA 循环、质量门禁 |
| 010 | 🎮 游戏设计师 | 游戏 | GDD 撰写、核心循环、经济平衡、玩家心理学 |
| 011 | 📊 财务分析师 | 财务 | 三表模型、情景分析、敏感性分析、估值 |
| 012 | 📝 技术文档工程师 | 工程 | API 文档、教程、发布说明、开发者文档 |
| 013 | 🤖 AI 工程师 | 工程 | ML 模型、LLM 集成、RAG、Agent 架构、MLOps |
| 014 | 🏛️ 软件架构师 | 工程 | 系统设计、DDD、架构模式、ADR、质量属性 |

---

## 与原项目的区别

1. **语言**：全部翻译为中文，保留技术术语和代码示例的英文原文
2. **格式**：适配 WorkBuddy 的 `SKILL.md` 格式（frontmatter + Markdown 主体）
3. **精简**：从 144 个 skill 缩减到 14 个，聚焦日常工作和核心爱好
4. **INSTALL.md**：为需要安装依赖的 skill（002、004、005）提供安装指南
5. **编号**：按优先级和依赖关系编号，方便按顺序使用

---

## 使用方法

### 在 WorkBuddy 中使用

```bash
# 将整个目录复制到 WorkBuddy skills 目录
cp -r agency-agents-lite/* ~/.workbuddy/skills/

# 或只复制你需要的 skill
cp -r "001-产品经理" ~/.workbuddy/skills/product-manager/
```

### 直接阅读

每个 skill 目录包含：
- `SKILL.md`：完整 skill 定义（中文）
- `INSTALL.md`：（如有）安装和使用指南

---

## 推荐组合

| 场景 | 推荐 Skill 组合 |
|------|----------------|
| 产品调研 → 报告 → PPT | 003 趋势研究员 + 001 产品经理 + 004 文档生成器 |
| 飞书 Bot 开发 | 002 飞书集成开发 + 005 MCP 构建器 |
| 投资分析 | 007 投资研究员 + 011 财务分析师 |
| 知识库建设 | 006 ZK 管家 + 012 技术文档工程师 |
| 游戏设计 | 010 游戏设计师 + 001 产品经理 |
| 系统架构设计 | 014 软件架构师 + 008 工作流架构师 + 013 AI 工程师 |
| 多 Agent 项目 | 009 Agent 编排器 + 005 MCP 构建器 |

---

## 贡献与更新

- 原项目更新时，可从 upstream 同步后重新筛选
- 欢迎根据自身需求增删 skill
- 建议定期回顾并更新 skill 内容以保持时效性

---

*由 Rush 的数字分身基于 agency-agents 项目定制翻译整理*
