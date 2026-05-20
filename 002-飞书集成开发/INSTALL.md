# 安装指南

## 环境要求

- Node.js 18+ 或 Python 3.9+
- 飞书开放平台企业自建应用或 ISV 应用

## 快速开始

### Node.js 项目

```bash
npm install @larksuiteoapi/node-sdk
# 或
yarn add @larksuiteoapi/node-sdk
```

### Python 项目

```bash
pip install larksuite-oapi
```

## 配置环境变量

```bash
FEISHU_APP_ID=your_app_id
FEISHU_APP_SECRET=your_app_secret
FEISHU_ENCRYPT_KEY=your_encrypt_key
FEISHU_VERIFICATION_TOKEN=your_verification_token
```

## 在 WorkBuddy 中使用

1. 将本目录的 `SKILL.md` 复制到 `~/.workbuddy/skills/feishu-integration/SKILL.md`
2. 重启 WorkBuddy 或重新加载技能
3. 在对话中直接描述飞书集成需求，Agent 将自动调用本 skill 的能力
