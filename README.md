# Hermes Feishu Native Setup | Hermes 原生飞书接入

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## 简介 | Introduction

使用 Hermes 原生 Feishu/Lark gateway 接入飞书，优先走 websocket 模式。包含最小配置、白页排障和 DM 授权说明。

Use Hermes native Feishu/Lark gateway to connect to Feishu, preferring websocket mode. Includes minimal config, white-page troubleshooting, and DM authorization guide.

## 功能 | Features

- **Websocket 优先**：Hermes 主动发起连接，无需公网 webhook
- **最小配置**：只需 3 个环境变量即可启动
- **白页排障**：常见"机器人无法发消息"问题的系统化排查步骤
- **DM 授权**：解释飞书 DM 授权机制与常见报错

## 安装 | Install

```bash
git clone https://github.com/kylinzhao/hermes-feishu-native-setup.git
cd hermes-feishu-native-setup
cp SKILL.md ~/.hermes/skills/integrations/hermes-native-feishu-setup/SKILL.md
```

配置环境变量：

```bash
FEISHU_APP_ID=cli_YOUR_APP_ID
FEISHU_APP_SECRET=YOUR_SECRET
FEISHU_DOMAIN=feishu          # 中国大陆飞书用 feishu，国际版用 lark
FEISHU_CONNECTION_MODE=websocket
```

启动：

```bash
hermes gateway run
```

## 环境变量说明 | Environment Variables

| 变量 | 说明 | 示例 |
|------|------|------|
| `FEISHU_APP_ID` | 飞书应用 App ID | `cli_xxxxxxxx` |
| `FEISHU_APP_SECRET` | 飞书应用 App Secret | `********` |
| `FEISHU_DOMAIN` | 飞书域名 | `feishu` 或 `lark` |
| `FEISHU_CONNECTION_MODE` | 连接模式 | `websocket`（推荐）或 `webhook` |

## 常见问题 | FAQ

**Q: 机器人发消息报 230002 怎么办？**  
A: 机器人未加入目标群或用户未对机器人授权 DM。请检查 `FEISHU_HOME_CHANNEL` 是否正确，或让用户先在飞书中向机器人发一条消息完成 DM 授权。

**Q: Websocket 模式需要公网吗？**  
A: 不需要。Websocket 模式下 Hermes 主动连接飞书服务器，不暴露公网端口。

## 目录结构 | Structure

```
.
├── SKILL.md    # Skill 定义文件（Hermes Agent 标准格式）
└── README.md   # 本文件
```

## 相关链接 | Links

- [Hermes Agent](https://github.com/kylinzhao/hermes)
- [我的其他 Skills](https://github.com/kylinzhao?tab=repositories&q=hermes-)

---

*Powered by Hermes Agent · MIT License*
