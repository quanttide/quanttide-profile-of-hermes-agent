# default

本机 default profile 的脱敏快照——主力通用 worker 的身份、运行时配置与记忆。

- 对应 profile：`default`。本机主 home 即 `~/.hermes/`，**不是** `~/.hermes/profiles/default/`
- 模型：`wylon` / `deepseek-ai/DeepSeek-V4.1-Flash`（fallback `volcengine-platform` / `deepseek-v4-1-flash-economy-261214`）
- 来源：`SOUL.md` 与 `config.yaml` 拉自本机 default profile，密钥与个人信息已脱敏

## 结构

| 文件 | 说明 |
|:--|:--|
| `distribution.yaml` | profile 分发清单：名称、版本、密钥要求 |
| `config.yaml` | 脱敏后的运行时配置 |
| `SOUL.md` | 脱敏后的身份与回答纪律 |
| `memories/USER.md` | 脱敏后的用户画像（参考快照） |
| `memories/MEMORY.md` | 脱敏后的长期记忆（参考快照） |
| `README.md` | 本文件 |

## 脱敏对照

| 原始内容 | 脱敏为 |
|:--|:--|
| 三处 `api_key` 明文（volcengine custom providers） | `<VOLCENGINE_API_KEY>` |
| 绝对路径（node 可执行文件） | `<NODE_BIN>` |
| 绝对路径（context-mode 入口脚本） | `<CONTEXT_MODE_CLI>` |
| 私有大脑仓名 | `<PRIVATE_BRAIN>` |
| 用户名与 GitHub handle | `<USER>` / `<GITHUB>` |

## 用法

`default` 是主 profile，本机 home 即 `~/.hermes`，不走 `hermes profile install` 部署。本目录作基线参考：
新 profile 要复用时，可直接复制 `SOUL.md` 与 `config.yaml` 并替换占位符。

`memories/` 下两份只是参考快照，不随 `install` 安装。
