# 墨韵 InkAura

Minecraft Java Edition 东方水墨武器模组的公开发布仓库。本项目自 `3.1.0` 起由“墨韵 InkBrush”正式更名为“墨韵 InkAura”。本仓库仅提供编译完成的 JAR 与版本说明，不包含源代码。

为兼容旧世界和资源，当前版本仍保留内部模组 ID `inkbrush`；这是正常兼容行为。旧版本目录继续保留发布时的 InkBrush 名称。

## 版本下载

| Minecraft | 加载器 | 模组版本 | 下载与说明 |
| --- | --- | --- | --- |
| 1.20.1 | Fabric | 1.0.0 | [进入 1.20.1 目录](./1.20.1/) |
| 1.21.1 | NeoForge 21.1.250 | **3.11.0-forging-v3-alpha.1（炼器V3精确矩阵/28状态）** | [下载与验证边界](./1.21.1/3.11.0-forging-v3-alpha.1/) |
| 1.21.11 | Forge 61.2.1 | 2.0.1.0-vfx-env（VFX + 环境联动测试版） | [进入 1.21.11 目录](./1.21.11/) |

每个 Minecraft 版本均使用独立目录，其中只包含该版本的 JAR 和独立 `README.md`。请勿把不同游戏版本或不同加载器的 JAR 混用。

3.5.0 Alpha 新增142方块、3种流体、十种专属群系及墨韵维度限定自然生成；原六阶丹炉造型保留。含建筑转换、灵植和功能器物，新增内容只在墨韵新区块自然生成，旧区块不重刷。14项真实服务器测试与客户端模型检查通过，仍为Alpha；大型宗门、生物与天气未完成。

3.4.1 Alpha 改用开局领取的传送图纸：副手图纸＋主手龙蛋右键激活，再将激活图纸放主手右键展开阴阳裂缝门。首名玩家进入即关闭；破虚前无法返回，死亡和重登也不解除限制。旧羊毛八卦入口已停用。请先阅读独立版本说明并使用备份或测试存档。

历史快照 [3.7.0-worldgen-v3-alpha.3](./1.21.1/3.7.0-worldgen-v3-alpha.3/)：18群系三维世界生成、地质宿主矿、生态资源与林冠校准。需要GeckoLib4.8.3；仍有长期内存/生态/结构/兼容待验收项，详见独立README。3.5.0及更早目录保留。

本轮新增 [3.9.0-cultivation-alpha.1](./1.21.1/3.9.0-cultivation-alpha.1/)：灵力、三次初始资质抽取、七系天赋、修行页、破虚双向往返与四类固定主药丹方。27项服务端与实际客户端操作验证通过，仍保留Alpha和长期兼容边界。需GeckoLib4.8.3。

历史 [3.9.0-cultivation-alpha.2](./1.21.1/3.9.0-cultivation-alpha.2/) 新增可重复使用的“破虚测试令”，右键直达破虚；仅创造/命令获取。28项服务端及真实客户端操作/存档验证通过。

## 仓库结构

```text
1.20.1/
├─ README.md
└─ inkbrush-1.0.0+mc1.20.1.jar

1.21.1/
├─ README.md
├─ 3.10.0-forging-v2-alpha.2/
│  ├─ README.md
│  └─ inkaura-3.10.0-forging-v2-alpha.2+mc1.21.1-neoforge.jar
├─ 3.5.0-ink-realm-block-art-alpha/
│  ├─ README.md
│  └─ inkaura-3.5.0-ink-realm-block-art-alpha+mc1.21.1-neoforge.jar
├─ 3.0.0/
│  ├─ README.md
│  └─ inkbrush-3.0.0+mc1.21.1-neoforge.jar
├─ 3.1.0/
│  ├─ README.md
│  └─ inkaura-3.1.0+mc1.21.1-neoforge.jar
├─ 3.2.0/
│  ├─ README.md
│  └─ inkaura-3.2.0+mc1.21.1-neoforge.jar
├─ 3.3.0/
│  ├─ README.md
│  └─ inkaura-3.3.0+mc1.21.1-neoforge.jar
├─ 3.3.4-alchemy-art-fix/
│  ├─ README.md
│  └─ inkaura-3.3.4-alchemy-art-fix+mc1.21.1-neoforge.jar
├─ 3.3.6-alchemy-refine/
│  ├─ README.md
│  └─ inkaura-3.3.6-alchemy-refine+mc1.21.1-neoforge.jar
├─ 3.4.0-ink-dimension-alpha/
│  ├─ README.md
│  └─ inkaura-3.4.0-ink-dimension-alpha+mc1.21.1-neoforge.jar
└─ 3.4.1-portal-blueprint-alpha/
   ├─ README.md
   └─ inkaura-3.4.1-portal-blueprint-alpha+mc1.21.1-neoforge.jar

1.21.11/
├─ README.md
├─ 1.2.0/
│  ├─ README.md
│  └─ inkbrush-1.2.0+mc1.21.11-forge.jar
├─ 1.4.0/
│  ├─ README.md
│  └─ inkbrush-1.4.0+mc1.21.11-forge.jar
├─ 1.4.1/
│  ├─ README.md
│  └─ inkbrush-1.4.1+mc1.21.11-forge.jar
├─ 1.5.0/
│  ├─ README.md
│  └─ inkbrush-1.5.0+mc1.21.11-forge.jar
├─ 1.5.3-disable_vfs/
│  ├─ README.md
│  └─ inkbrush-1.5.3-disable_vfs+mc1.21.11-forge.jar
├─ 1.5.4-release/
│  ├─ README.md
│  └─ inkbrush-1.5.4-release+mc1.21.11-forge.jar
├─ 1.6.0-vfs-release/
│  ├─ README.md
│  └─ inkbrush-1.6.0+mc1.21.11-forge.jar
├─ 2.0.0/
│  ├─ README.md
│  └─ inkbrush-2.0.0+mc1.21.11-forge.jar
├─ 2.0.1-vfx/
│  ├─ README.md
│  └─ inkbrush-2.0.1-vfx+mc1.21.11-forge.jar
└─ 2.0.1.0-vfx-env/
   ├─ README.md
   └─ 1.21.11_vfx_env_2.0.1.0.jar
```

## 通用安装方法

1. 根据 Minecraft 版本安装目录中标明的加载器及依赖。
2. 下载对应版本目录内的 JAR。
3. 将 JAR 放入该游戏实例的 `mods` 文件夹。
4. 删除或禁用同一模组的旧版或其他 Minecraft 版本 JAR，然后启动游戏。`InkBrush` 与 `InkAura` JAR 不可同时加载。

## 闭源说明

本仓库仅用于分发可运行的模组文件及说明文档。源代码未在此仓库公开。

历史 [3.9.1-ui-ecology-alpha.1](./1.21.1/3.9.1-ui-ecology-alpha.1/)：灵脉预览确认、角色属性条、成长书搜索导航、精确生成缓存及鸟类曲线巡飞。30项原生回归和正常世界UI/336格固定轨迹检查通过；首次入境慢tick、24视距、全部远处Mesh及长期多人性能仍待验证。

历史 [3.9.2-block-items-alpha.1](./1.21.1/3.9.2-block-items-alpha.1/)：219个方块的物品栏立体显示、持握/地面/展示框比例修复；构建、资源及实机加载/重载通过，既有玩法与世界资源保留。

最新 [3.10.0-forging-v2-alpha.2](./1.21.1/3.10.0-forging-v2-alpha.2/)：指定部件万物炼器、300独占器纹与九境套装，全部150款武器/工具/护甲精细模型升级、4800配色绑定。完整构建与本轮实际模型加载/重载检查通过；多人、实际在炼重启及长期兼容等未闭环范围保留，详见该Alpha版本说明。

最新炼器V3 Alpha：[下载与操作说明](./1.21.1/3.11.0-forging-v3-alpha.1/)。300普通器纹/8100阶值、每件装备基础灵气、V3状态与旧schema隔离；82项完整及最终57项专项范围重叠，真实客户端与NaN恢复已验，根因/长期多人边界见版本说明。
