---
name: hermes-native-feishu-setup
description: 使用 Hermes 原生 Feishu/Lark gateway 接入飞书，优先走 websocket 模式；包含后台点击清单、最小配置、常见白页/无法发消息排障，以及 DM 授权选项解释。
author: Hermes Agent
created: 2026-04-20
---

# Hermes Native Feishu Setup

## 适用场景
- 用户想在飞书里直接和 Hermes 对话
- 不想自己写 webhook / 中转服务 / bot 代码
- 想优先使用 Hermes 自带的 Feishu/Lark gateway

## 核心结论
优先使用 Hermes 原生 Feishu/Lark 接入，不要默认走“自写飞书机器人代码”。

官方支持两种连接模式：
- `websocket`：推荐。Hermes 主动发起连接，不需要公网 webhook。
- `webhook`：只有在用户明确要 HTTP 回调或已有公网入口时才使用。

当用户只是问“怎么把 Hermes 接到飞书聊天”时，默认路径应是：
1. `hermes gateway setup`
2. 选择 Feishu / Lark
3. 配置飞书应用凭证
4. `hermes gateway run`

## 最小可用配置
先查环境文件路径：
```bash
hermes config env-path
```

最小配置项：
```bash
FEISHU_APP_ID=cli_xxx
FEISHU_APP_SECRET=secret_xxx
FEISHU_DOMAIN=feishu
FEISHU_CONNECTION_MODE=websocket
```

可选但推荐：
```bash
FEISHU_ALLOWED_USERS=ou_xxx,ou_yyy
FEISHU_HOME_CHANNEL=oc_xxx
```

说明：
- `FEISHU_DOMAIN=feishu`：中国大陆飞书
- `FEISHU_DOMAIN=lark`：国际版 Lark
- `FEISHU_CONNECTION_MODE=websocket`：默认推荐

启动：
```bash
hermes gateway run
```

如需后台常驻，再考虑：
```bash
hermes gateway install
hermes gateway start
```

## 飞书后台点击清单（原生接入）
进入：`https://open.feishu.cn/`

按顺序做：
1. 创建应用
2. 选择“自建应用”
3. 填应用名称
4. 进入“Credentials & Basic Info / 凭证与基础信息”
5. 复制：
   - App ID
   - App Secret
6. 开启 Bot 能力
7. 如权限页要求手动授权，优先开消息相关权限：
   - `im:message`
   - `im:message.read`
   - `im:message.send`
8. 创建版本 / 发布版本（很容易漏）
9. 检查可用范围 / 测试人员 / 组织可见范围，把用户自己加入
10. 把机器人加入群或在飞书中搜索机器人进行私聊测试

## 如何测试
- 私聊：直接发消息，Hermes 应对每条消息回复
- 群聊：必须 `@机器人` 才会回复

## 白页 / 无法发消息 排障
如果用户说“添加了机器人，但打开是白页，没有输入框”，优先按以下顺序判断：

### 1. 用户打开的是应用主页，不是机器人会话
白页常常只是应用首页未配置，不等于机器人不可用。
应指导用户：
- 在飞书里搜索机器人名称
- 进入消息会话，而不是仅打开应用页
- 或把机器人拉进群后 `@机器人`

### 2. 应用未发布版本
这是高频原因。
现象：能看到应用，但没有完整聊天能力。
处理：进入“版本管理 / 发布”，发布当前版本。

### 3. 未开启 Bot 能力
现象：应用存在，但没有聊天入口或输入框。
处理：确认已启用 Bot。

### 4. 用户不在可用范围 / 测试范围
现象：能看到入口但不能正常使用。
处理：将用户加入测试人员或可用范围。

### 5. Hermes gateway 未启动
现象：通常不是“白页”，而是“能发消息但机器人不回复”。
处理：检查配置后运行：
```bash
hermes gateway run
```

## DM 授权选项解释
当 setup 向导问：`How should direct messages be authorized?` 时：

### Use DM pairing approval (recommended)
- 默认不让所有人直接私聊
- 首次私聊的用户需要审批/配对授权
- 授权后才能继续使用
- 最适合个人使用或小范围开放

### Allow all direct messages
- 所有可见用户都能直接私聊机器人
- 最省事，但安全性最低

### Only allow listed user IDs
- 只有白名单中的用户 ID 才能私聊
- 最严格，但需要维护用户 ID 列表

推荐默认选择：
`Use DM pairing approval (recommended)`

原因：
- 比“全部开放”安全
- 比“仅白名单”省事
- 适合先跑通，再逐步放权

## 什么时候才建议 webhook / 自写代码
只有这些情况才建议不用原生 websocket：
- 用户明确要求 HTTP webhook 模式
- 已有公网入口 / 反向代理 / 自己的网关
- 需要自定义消息路由、审计、数据库、复杂业务逻辑
- 想把飞书消息接入自有后端而不是 Hermes 原生 gateway

否则，默认优先：
Hermes 原生 Feishu gateway + websocket

## 回答策略
当用户问“是不是只要配置飞书凭证就行”时，应明确：
- 不需要自写 bot 代码（若使用原生 gateway）
- 但不只是写配置，还需要：
  1. 飞书后台先创建应用
  2. 开启 Bot
  3. 发布版本
  4. 启动 `hermes gateway run`

当用户问“飞书后台该点哪些”时，应给出后台点击清单，而不是泛泛解释概念。

当用户问“白页怎么处理”时，应优先从“应用主页 vs 会话页、发布版本、Bot 能力、可用范围”排查，不要先怀疑 Hermes 本身。