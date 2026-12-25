# quanttide-profile-of-hermes-agent

量潮 Hermes 智能体档案——Hermes 智能体适配的资产档案。

## 概述

本仓存放 Hermes 的 profile 分发件（worker lane）。一个目录对应一个 Hermes profile，可安装到本机：

```bash
hermes profile install ./<目录>
```

每个分发件含四件套：`distribution.yaml`、`config.yaml`、`SOUL.md`、`README.md`。

## 结构

profile 的层级与仓库结构一致，自上而下：

```
quanttide/                       # 根仓：量潮第二大脑（四轴体系）
└── defaults/
    └── quanttide-founder/       # 主体轴：量潮创始人第二大脑伞仓
        └── apps/
            └── qtfounder/       # 下级平台：量潮创始人平台
```

| profile | 对应仓库 | 仓库路径 | 层级 |
|:--|:--|:--|:--|
| [quanttide/](quanttide/README.md) | `quanttide` | 第二大脑根仓 | 根 |
| [quanttide-founder/](quanttide-founder/README.md) | `quanttide-founder` | 根仓 `defaults/quanttide-founder` | 主体轴伞仓 |
| [qtfounder/](qtfounder/README.md) | `qtfounder` | 伞仓 `apps/qtfounder` | 下级平台 |

另有一个不挂仓库层级的：

| profile | 说明 |
|:--|:--|
| [default/](default/README.md) | 本机 default profile 的脱敏快照——通用基线，不对应具体仓库 |

## 许可

[CC BY 4.0](LICENSE)
