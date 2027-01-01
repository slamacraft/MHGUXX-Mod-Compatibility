# MOD 兼容检查 / Compatibility report

原包检查 / Base releases · [补丁方案 / Patches](docs/fixes.md) · [补丁后报告 / Patched report](PATCHED.md)

自制 28 · RM-API 9 · 合计 37 个 Runtime MOD。共 999 条入口和补丁记录，399 条资源路径。

**2 组需要处理，共 3 条阻断规则命中，其中 0 条未登记。** 另有 661 条复核提示、4 条分范围共享记录。

阻断项包含保守拦截，并非每项都在当前版本复现了故障。未报冲突的组合也可能未经实测。

Blockers include reserved ranges. Review-only overlaps and missing observations do not establish compatibility.

## 需要处理 / Blockers

| 模块和版本 | 规则 | 位置或编号 | 依据 | 建议 |
|---|---|---|---|---|
| frontier-five 1.2.0 + rise-hammer 0.8.9 | arc-entry | arc/player/quest/w02.arc#player/mot/w02/w02 | 极之型 ARC 差异与曙光大锤构建源码均改写同一个动作条目。静态证据。 | 使用 tools/hammer 生成 51002 私有动作库补丁。 |
| anjanath-lab 1.1.0 + gu-levels 0.9.21 | id | item:3180-3187 | 蛮颚龙 8 个素材号落入秘传珠 2991–3500 目录区间。 | 原包勿同开。使用 tools/items 修复，旧存档不自动迁移。 |
| anjanath-lab 1.1.0 + gu-levels 0.9.21 | stock-table | item | Windows 两种顺序均初始化失败，秘传珠要求原版道具表，实得 3188 行。 | 原包见退出警告时不要保存。使用 tools/items 的共享登记补丁。 |

## 复核摘要 / Review by pair

完整位置与优先级见命令行 --json 或 --all。reserved 仅来自 Monster-Ports 预留，未计入自制或 RM-API 数量。

| 模块 | 规则 | 数量 | 前三个位置 |
|---|---|---:|---|
| 4002-Rise-Bow 4.0.26 + 4100-Rise-GS 4.6.0 | hook | 34 | +0x169548, +0x268818, +0x26934 |
| 4002-Rise-Bow 4.0.26 + 4200-HS-Blade 0.54.0 | hook | 13 | +0x268818, +0x27c6a0, +0x27c6d4 |
| 4002-Rise-Bow 4.0.26 + cb-combat 4.1 | hook | 21 | +0x169548, +0x28015c, +0x2a2720 |
| 4002-Rise-Bow 4.0.26 + frontier-five 1.2.0 | hook | 2 | +0x27c6a0, +0x27c6d4 |
| 4002-Rise-Bow 4.0.26 + gu-levels 0.9.21 | hook | 5 | +0x1696fc, +0x2ee508, +0x2f4ee0 |
| 4002-Rise-Bow 4.0.26 + native-menu 0.5.4 | hook | 1 | +0x66f0a8 |
| 4002-Rise-Bow 4.0.26 + rise-db 2.2.0 | hook | 13 | +0x169548, +0x2878a0, +0x2a2720 |
| 4002-Rise-Bow 4.0.26 + rise-hammer 0.8.9 | hook | 11 | +0x2878a0, +0x2a2720, +0x2e846c |
| 4002-Rise-Bow 4.0.26 + rise-ls 3.8 | hook | 21 | +0x169548, +0x268818, +0x28015c |
| 4002-Rise-Bow 4.0.26 + rise-mobile-medicine 2.2 | hook | 4 | +0x2a5ce4, +0x2e9720, +0x955c84 |
| 4002-Rise-Bow 4.0.26 + rise-sa 2.7.0 | hook | 17 | +0x169548, +0x2878a0, +0x2a2720 |
| 4100-Rise-GS 4.6.0 + 4200-HS-Blade 0.54.0 | hook | 17 | +0x170968, +0x175ff4, +0x178b00 |
| 4100-Rise-GS 4.6.0 + cb-combat 4.1 | hook | 24 | +0x169548, +0x175ff4, +0x178b00 |
| 4100-Rise-GS 4.6.0 + frontier-five 1.2.0 | hook | 3 | +0x27c6a0, +0x27c6d4, +0x3078b8 |
| 4100-Rise-GS 4.6.0 + gu-levels 0.9.21 | hook | 4 | +0x170968, +0x178b00, +0x2f4ee0 |
| 4100-Rise-GS 4.6.0 + rise-db 2.2.0 | hook | 13 | +0x169548, +0x2878a0, +0x2a2720 |
| 4100-Rise-GS 4.6.0 + rise-hammer 0.8.9 | hook | 12 | +0x2878a0, +0x2a2720, +0x2e846c |
| 4100-Rise-GS 4.6.0 + rise-ls 3.8 | hook | 24 | +0x169548, +0x170968, +0x268818 |
| 4100-Rise-GS 4.6.0 + rise-mobile-medicine 2.2 | hook | 5 | +0x2a5ce4, +0x2e9720, +0x2f0c9c |
| 4100-Rise-GS 4.6.0 + rise-sa 2.7.0 | hook | 19 | +0x169548, +0x175ff4, +0x178b00 |
| 4200-HS-Blade 0.54.0 + cb-combat 4.1 | hook | 15 | +0x175ff4, +0x178b00, +0x21a90 |
| 4200-HS-Blade 0.54.0 + frontier-five 1.2.0 | hook | 4 | +0x27c6a0, +0x27c6d4, +0x2f0670 |
| 4200-HS-Blade 0.54.0 + gu-levels 0.9.21 | hook | 7 | +0x170968, +0x178b00, +0x2ee508 |
| 4200-HS-Blade 0.54.0 + rise-db 2.2.0 | hook | 5 | +0x21a90, +0x2ee508, +0x2f4ee0 |
| 4200-HS-Blade 0.54.0 + rise-hammer 0.8.9 | hook | 4 | +0x2ee508, +0x2f4ee0, +0x3078b8 |
| 4200-HS-Blade 0.54.0 + rise-ls 3.8 | hook | 10 | +0x170968, +0x268818, +0x2ab670 |
| 4200-HS-Blade 0.54.0 + rise-sa 2.7.0 | hook | 8 | +0x175ff4, +0x178b00, +0x2ee508 |
| azure-rathalos 0.4.0 + cb-combat 4.1 | hook | 1 | +0x48c4f0 |
| azure-rathalos 0.4.0 + pink-rathian 0.4.0 | scoped | 2 | +0x684b4, +0xd0ca90 |
| azure-rathalos 0.4.0 + stygian-zinogre 0.8.0 | scoped | 1 | +0x684b4 |
| better-camera 2.0.0-preview.1 + yukumo-hall 0.9.6 | hook | 2 | +0x1c33c, +0x1c358 |
| bow-spread 1.0.0 + free-transmog 2.0 | hook | 2 | +0x887810, +0x88784c |
| bow-spread 1.0.0 + guild-medal 1.2.1 | hook | 2 | +0x887810, +0x88784c |
| bow-spread 1.0.0 + monster-hide 0.3 | hook | 2 | +0x887810, +0x88784c |
| bow-spread 1.0.0 + no-area-move 0.1.0 | hook | 2 | +0x887810, +0x88784c |
| bow-spread 1.0.0 + quest-slowmo 0.1.6 | hook | 2 | +0x887810, +0x88784c |
| bow-spread 1.0.0 + three-palicos 0.4.2 | hook | 2 | +0x887810, +0x88784c |
| cb-combat 4.1 + frontier-five 1.2.0 | hook | 2 | +0x2f0670, +0x3078b8 |
| cb-combat 4.1 + gu-levels 0.9.21 | arc | 3 | chs/arc/village/common_chs.arc, cht/arc/village/common_cht.arc, eng/arc/village/common_eng.arc |
| cb-combat 4.1 + gu-levels 0.9.21 | hook | 7 | +0x178b00, +0x2ad288, +0x2ee508 |
| cb-combat 4.1 + rise-db 2.2.0 | hook | 18 | +0x169548, +0x17cf40, +0x21a90 |
| cb-combat 4.1 + rise-hammer 0.8.9 | arc | 7 | chs/arc/village/common_chs.arc, cht/arc/village/common_cht.arc, eng/arc/village/common_eng.arc |
| cb-combat 4.1 + rise-hammer 0.8.9 | hook | 15 | +0x2a2720, +0x2e846c, +0x2ee508 |
| cb-combat 4.1 + rise-ls 3.8 | arc | 7 | chs/arc/village/common_chs.arc, cht/arc/village/common_cht.arc, eng/arc/village/common_eng.arc |
| cb-combat 4.1 + rise-ls 3.8 | hook | 34 | +0x141b70, +0x146560, +0x146cb8 |
| cb-combat 4.1 + rise-mobile-medicine 2.2 | hook | 5 | +0x2a5ce4, +0x2e9720, +0x2f0c9c |
| cb-combat 4.1 + rise-sa 2.7.0 | arc | 7 | chs/arc/village/common_chs.arc, cht/arc/village/common_cht.arc, eng/arc/village/common_eng.arc |
| cb-combat 4.1 + rise-sa 2.7.0 | hook | 24 | +0x169548, +0x175ff4, +0x178b00 |
| free-transmog 2.0 + gu-levels 0.9.21 | hook | 1 | +0x713db8 |
| free-transmog 2.0 + guild-medal 1.2.1 | hook | 2 | +0x887810, +0x88784c |
| free-transmog 2.0 + monster-hide 0.3 | hook | 2 | +0x887810, +0x88784c |
| free-transmog 2.0 + no-area-move 0.1.0 | hook | 2 | +0x887810, +0x88784c |
| free-transmog 2.0 + quest-slowmo 0.1.6 | hook | 2 | +0x887810, +0x88784c |
| free-transmog 2.0 + three-palicos 0.4.2 | hook | 2 | +0x887810, +0x88784c |
| frontier-five 1.2.0 + gu-levels 0.9.21 | hook | 2 | +0x2f0670, +0x97ddc |
| frontier-five 1.2.0 + rise-db 2.2.0 | hook | 1 | +0x3078b8 |
| frontier-five 1.2.0 + rise-hammer 0.8.9 | hook | 1 | +0x3078b8 |
| frontier-five 1.2.0 + rise-ls 3.8 | hook | 1 | +0x3078b8 |
| frontier-five 1.2.0 + rise-sa 2.7.0 | hook | 1 | +0x3078b8 |
| frontier-five 1.2.0 + yukumo-hall 0.9.6 | hook | 1 | +0x3da8fc |
| gu-levels 0.9.21 + mhfz-em140 reserved | stock-table | 1 | item |
| gu-levels 0.9.21 + rise-db 2.2.0 | hook | 3 | +0x16b15c, +0x2ee508, +0x2f4ee0 |
| gu-levels 0.9.21 + rise-hammer 0.8.9 | arc | 3 | chs/arc/village/common_chs.arc, cht/arc/village/common_cht.arc, eng/arc/village/common_eng.arc |
| gu-levels 0.9.21 + rise-hammer 0.8.9 | hook | 3 | +0x16b15c, +0x2ee508, +0x2f4ee0 |
| gu-levels 0.9.21 + rise-ls 3.8 | arc | 3 | chs/arc/village/common_chs.arc, cht/arc/village/common_cht.arc, eng/arc/village/common_eng.arc |
| gu-levels 0.9.21 + rise-ls 3.8 | hook | 4 | +0x16c0c0, +0x170968, +0x2ee508 |
| gu-levels 0.9.21 + rise-mobile-medicine 2.2 | hook | 1 | +0x2fafc4 |
| gu-levels 0.9.21 + rise-sa 2.7.0 | arc | 3 | chs/arc/village/common_chs.arc, cht/arc/village/common_cht.arc, eng/arc/village/common_eng.arc |
| gu-levels 0.9.21 + rise-sa 2.7.0 | hook | 3 | +0x178b00, +0x2ee508, +0x2f4ee0 |
| guild-medal 1.2.1 + monster-hide 0.3 | hook | 2 | +0x887810, +0x88784c |
| guild-medal 1.2.1 + no-area-move 0.1.0 | hook | 2 | +0x887810, +0x88784c |
| guild-medal 1.2.1 + quest-slowmo 0.1.6 | hook | 2 | +0x887810, +0x88784c |
| guild-medal 1.2.1 + three-palicos 0.4.2 | hook | 2 | +0x887810, +0x88784c |
| monster-hide 0.3 + no-area-move 0.1.0 | hook | 2 | +0x887810, +0x88784c |
| monster-hide 0.3 + quest-slowmo 0.1.6 | hook | 2 | +0x887810, +0x88784c |
| monster-hide 0.3 + three-palicos 0.4.2 | hook | 2 | +0x887810, +0x88784c |
| no-area-move 0.1.0 + quest-slowmo 0.1.6 | hook | 2 | +0x887810, +0x88784c |
| no-area-move 0.1.0 + three-palicos 0.4.2 | hook | 2 | +0x887810, +0x88784c |
| pink-rathian 0.4.0 + stygian-zinogre 0.8.0 | scoped | 1 | +0x684b4 |
| qtan 1.0.14 + yukumo-hall 0.9.6 | hook | 1 | +0x894ff0 |
| quest-slowmo 0.1.6 + three-palicos 0.4.2 | hook | 2 | +0x887810, +0x88784c |
| rise-db 2.2.0 + rise-hammer 0.8.9 | hook | 15 | +0x16b15c, +0x2878a0, +0x2a2720 |
| rise-db 2.2.0 + rise-ls 3.8 | hook | 16 | +0x169548, +0x2878a0, +0x2a2720 |
| rise-db 2.2.0 + rise-mobile-medicine 2.2 | hook | 2 | +0x955c84, +0x956aa0 |
| rise-db 2.2.0 + rise-sa 2.7.0 | hook | 16 | +0x169548, +0x17cf40, +0x2878a0 |
| rise-hammer 0.8.9 + rise-ls 3.8 | arc | 7 | chs/arc/village/common_chs.arc, cht/arc/village/common_cht.arc, eng/arc/village/common_eng.arc |
| rise-hammer 0.8.9 + rise-ls 3.8 | hook | 15 | +0x2878a0, +0x2a2720, +0x2e846c |
| rise-hammer 0.8.9 + rise-mobile-medicine 2.2 | hook | 1 | +0x2f0c9c |
| rise-hammer 0.8.9 + rise-sa 2.7.0 | arc | 7 | chs/arc/village/common_chs.arc, cht/arc/village/common_cht.arc, eng/arc/village/common_eng.arc |
| rise-hammer 0.8.9 + rise-sa 2.7.0 | hook | 15 | +0x2878a0, +0x2a2720, +0x2e846c |
| rise-ls 3.8 + rise-mobile-medicine 2.2 | hook | 5 | +0x2a5ce4, +0x2e9720, +0x2f0c9c |
| rise-ls 3.8 + rise-sa 2.7.0 | arc | 7 | chs/arc/village/common_chs.arc, cht/arc/village/common_cht.arc, eng/arc/village/common_eng.arc |
| rise-ls 3.8 + rise-sa 2.7.0 | hook | 21 | +0x169548, +0x17260c, +0x24e54 |
| rise-ls 3.8 + rise-sharpness 1.1.2 | arc | 7 | chs/arc/quest_chs.arc, cht/arc/quest_cht.arc, eng/arc/quest_eng.arc |
| rise-mobile-medicine 2.2 + rise-sa 2.7.0 | hook | 3 | +0x2f0c9c, +0x955c84, +0x956aa0 |
| rise-sa 2.7.0 + rise-sharpness 1.1.2 | hook | 1 | +0xa4fc9c |

## 登记表 / Inventory

入口数含登记库链接的预留。0 只表示没有记录。各模块的 evidence 字段说明取证范围。

| 来源 | 模块 | 名称 | 版本 | 后端 | Hook / 补丁 | 资源 |
|---|---|---|---|---|---:|---:|
| rm-api | [4002-Rise-Bow](mods/4002-Rise-Bow/mod.json) | 崛起弓箭 | 4.0.26 | native | 73 | 57 |
| rm-api | [4100-Rise-GS](mods/4100-Rise-GS/mod.json) | 崛起大剑 | 4.6.0 | wasm | 55 | 52 |
| rm-api | [4200-HS-Blade](mods/4200-HS-Blade/mod.json) | 黑伤·炽刃 | 0.54.0 | wasm | 40 | 6 |
| rm-api | [better-camera](mods/better-camera/mod.json) | 更好的镜头 | 2.0.0-preview.1 | native | 3 | 0 |
| rm-api | [frontier-five](mods/frontier-five/mod.json) | 极之型五武器 | 1.2.0 | wasm | 8 | 7 |
| rm-api | [gu-levels](mods/gu-levels/mod.json) | 秘传珠 12 点数制（允许免素材） | 0.9.21 | wasm | 423 | 23 |
| rm-api | [hunter-wardrobe](mods/hunter-wardrobe/mod.json) | 猎人衣橱 | 3.1.0 | native | 0 | 0 |
| rm-api | [qtan](mods/qtan/mod.json) | Q 弹 | 1.0.14 | lua | 2 | 0 |
| rm-api | [yukumo-hall](mods/yukumo-hall/mod.json) | 结云村集会浴场 | 0.9.6 | native | 14 | 0 |
| team | [anjanath-lab](mods/anjanath-lab/mod.json) | 冰原蛮颚龙 | 1.1.0 | native | 0 | 12 |
| team | [asong-hp](mods/asong-hp/mod.json) | 怪物血条 | 1.0.0 | native | 0 | 0 |
| team | [azure-rathalos](mods/azure-rathalos/mod.json) | 4G 苍火龙 | 0.4.0 | native | 4 | 12 |
| team | [bow-spread](mods/bow-spread/mod.json) | MHGU 弓散射角度 | 1.0.0 | native | 3 | 1 |
| team | [cb-combat](mods/cb-combat/mod.json) | 凌光盾斧 | 4.1 | native | 79 | 23 |
| team | [free-transmog](mods/free-transmog/mod.json) | 自由幻化 | 2.0 | native | 36 | 84 |
| team | [guild-medal](mods/guild-medal/mod.json) | 公会奖章 · 救世的猎人 | 1.2.1 | native | 3 | 1 |
| team | [hunt-collections](mods/hunt-collections/mod.json) | 怪猎任务合集 | 1.3.0 | native | 7 | 0 |
| team | [molten-tigrex](mods/molten-tigrex/mod.json) | 4G 大轰龙 | 0.4.0 | native | 0 | 12 |
| team | [monster-corpses](mods/monster-corpses/mod.json) | 怪物尸体保留 | 0.4.0 | native | 2 | 0 |
| team | [monster-hide](mods/monster-hide/mod.json) | 怪物显隐 | 0.3 | native | 2 | 1 |
| team | [monster-teleport](mods/monster-teleport/mod.json) | 大怪区域传送 | 0.3 | native | 0 | 1 |
| team | [native-menu](mods/native-menu/mod.json) | 原版菜单 MOD 开关 | 0.5.4 | native | 3 | 0 |
| team | [no-area-move](mods/no-area-move/mod.json) | 无边缘传送 | 0.1.0 | native | 3 | 0 |
| team | [palico-no-aggro](mods/palico-no-aggro/mod.json) | 随从猫无仇恨 | 0.2 | native | 4 | 0 |
| team | [pink-rathian](mods/pink-rathian/mod.json) | 4G 樱火龙 | 0.4.0 | native | 3 | 12 |
| team | [progressive-sharpen](mods/progressive-sharpen/mod.json) | 逐次磨刀与翻滚取消 | 0.4 | native | 3 | 0 |
| team | [quest-batch-clear](mods/quest-batch-clear/mod.json) | 任务柜台批量完成 | 1.1.0 | native | 2 | 0 |
| team | [quest-slowmo](mods/quest-slowmo/mod.json) | 任务完成慢镜头 | 0.1.6 | native | 8 | 1 |
| team | [rise-db](mods/rise-db/mod.json) | 曙光双刀 | 2.2.0 | native | 35 | 3 |
| team | [rise-hammer](mods/rise-hammer/mod.json) | 曙光大锤 | 0.8.9 | native | 25 | 10 |
| team | [rise-ls](mods/rise-ls/mod.json) | 崛起风格太刀 | 3.8 | native | 73 | 27 |
| team | [rise-mobile-medicine](mods/rise-mobile-medicine/mod.json) | 崛起移动用药 | 2.2 | native | 16 | 0 |
| team | [rise-sa](mods/rise-sa/mod.json) | 崛起风格斩斧 | 2.7.0 | native | 39 | 19 |
| team | [rise-sharpness](mods/rise-sharpness/mod.json) | 崛起原生斩味条 | 1.1.2 | native | 1 | 9 |
| team | [stygian-zinogre](mods/stygian-zinogre/mod.json) | 狱狼龙 | 0.8.0 | native | 15 | 12 |
| team | [sunbreak-lunagaron](mods/sunbreak-lunagaron/mod.json) | 曙光冰狼龙 | 0.7.0 | native | 0 | 12 |
| team | [three-palicos](mods/three-palicos/mod.json) | 三只随从猫 | 0.4.2 | native | 15 | 2 |
