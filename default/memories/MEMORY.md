锚：私有大脑仓根 ~/repos/<PRIVATE_BRAIN>（仓内相对路径由它解析；~/repos/quanttide/defaults/ 下同名目录是普通文件夹，勿往那写）；云上产物走 `qtcloud-work artifact create <report|journal>/<名>.md <文件> --workspace <工作空间>`（Hermes 用 hermes）。
事实层在 data/profile/hermes/ 四份：environment（世界）·conventions（不问也照做）·writing（文风）·product（判断）——动量潮的判断、写作、动手前先读，约 18KB。记忆只留每会话必须成立的。
§
中文交流、指令极简；yes/同意答"要我动手吗"=执行令；设计讨论中=继续推进；"需不需要修改"=要方案；疑问句先查证；结构变更先方案后拍板；回答平铺、避免嵌套表格
§
判据全在AI侧：低风险自己定、静默做完只报结果行；用词含义拿不准先问一句
§
founder-private 落点：给 agent 的口径 data/profile/hermes/、意义 data/brochure/、案例 docs/gallery/、业务事实 docs/handbook/、概念与不变式 docs/specification/<域>/；data/context 是手机端编辑草稿区。报告与流水写云上 hermes 工作空间（report／journal，命令见锚条），其他工作空间只在用户明示时写；本地两处只作历史、不再新写。写东西前先定目录。
§
记忆治理：先手工跑两遍判据一致再谈定时，别拿未定型动作做 cron；后台会自行加条，数字以磁盘实测为准。
§
工作副本一律是私有大脑仓的子模块（apps/、examples/），勿在 ~/repos 另建 clone；qfh=会话归档 CLI
§
长期记忆＝私有仓（data/archive/hermes/sessions 原文 + data/journal 日志）：查法 qfh find <关键词>（日志+原文、回 3=没有）/ qfh sessions / qfh show <id> [--raw]；问到以前·上次·当初先查再答，勿凭印象编；正文不进 memory，只放指针。自动注入的插件已卸下，须手查
§
pi 落点：口径与契约在 data/profile/pi/，报告与流水写云上 pi 工作空间 report／journal 类别：README 写界、runtime.md 运行时事实、pitfalls.md 坑汇总；写入闸门 ~/.pi/agent/hermes-memory-config.json 留复盘关 flush；提示词策略 apps/qtfounder-pi/scripts/apply-memory-policy.py（插件升级后重跑）；坑库正本 quanttide-devops/docs/gallery 只读；条目上百后改主题级核。
§
自由编辑范围只有 <PRIVATE_BRAIN>；~/repos/quanttide 下其他仓与其子模块未经许可一律不动
§
qtfounder-report 插件已挂回启用（正本 apps/qtfounder-hermes/plugins/），把回复细节抽成流水写云上（读回→追加→传回，不 git 提交）；qtprofile-context 仍卸下；重挂=ln -s 回仓库再 enable，改代码要 disable→enable 热载；~/.hermes/config.yaml 我改不了，走 hermes plugins enable；钩子取参按运行时键名（post_llm_call=assistant_response）。本地技能判据别写进 stock 技能（升级会覆盖），正本放 local 的 skill-library-maintenance；stock 超线只记不动手。
§
quanttide 公开主仓工作副本在 ~/repos/quanttide/defaults/quanttide-founder；data/context 是手机日志唯一入口，隔天 `qtfounder asset maintain` 搬入 data/journal 等资产仓，落位 `<域>/YYYY-MM/`；契约未登记的新域（如 infra）报「无法归位」须手动搬；迁移=两侧各自提交+主仓推指针
§
代码任务默认派给 herdr 的 pi 格子、自己不先动手写；派法、规格要素与不派的例外见 herdr 技能。
§
汇报纪律：除约定日志（云上 journal 流水，插件自动写）外，若另写了任何文件（报告、草稿、roadmap、临时件、或搬到别的工作空间的东西），在同一次回复里一并汇报落点，不闷声写；云上产物按四段报（平台·工作空间·类别·文件名），多份逐份列，不许只给「细节在流水」；建/改/删都算。
§
接入新云顺序：先建那个云的 skill，再动实际内容；众包云 qtcloud-crowd 已定为只做用户/管理方（不发版、不查桶、不排 provider）。