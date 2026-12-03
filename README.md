# Qurious Crafting - Relics & RrcA4hKeyFix

本仓库包含两个《杀戮尖塔 2》模组：

1. **Qurious Crafting - Relics（怪异炼化 - 遗物）** — 主目录 `mod/`
2. **RrcA4hKeyFix（三选一蓝钥匙修复）** — 独立包 `standalone/RrcA4hKeyFix/`

> **English**: Houses two Slay the Spire 2 mods: **Qurious Crafting - Relics** (deterministically generates 60 point-budget chaos relics per run from the run seed — completely standalone, no Auto-Anthonyology required) and **RrcA4hKeyFix** (standalone Sapphire Key fix when using Relic Reward Choices with Act 4 Heart).

> 注：本仓沿用历史仓库名 `AutoAnthonyRelics`，当前主模组已更名为 **Qurious Crafting - Relics**，完全独立于 [Auto-Anthonyology（东尼算法）](https://steamcommunity.com/sharedfiles/filedetails/?id=3786611028)；早期旧仓 [sts2-autoanthony-relics](https://github.com/Twelve-eight/sts2-autoanthony-relics) 已停更并归档。

---

## 1. Qurious Crafting - Relics（怪异炼化 - 遗物）

每局依据本局种子确定性地生成 60 件混沌遗物（20 普通 / 20 罕见 / 20 稀有）替换随机遗物掉落；采用点数预算制，正面词条消耗点数，负面词条返还点数以换取更强组合。

- **Current Version**: `0.5.10`（built & verified against Slay the Spire 2 **`v0.114.0`**; `min_game_version: 0.111.0` is retained from earlier releases, **has not been runtime-verified on pre-`0.114.0` hosts, and may fail to load on older hosts (`[U]`)** because its `IsAllowedInternal` override relies on newer host API — players on older game builds should upgrade to `v0.114.0`）
- **Steam Workshop**: [3798163198](https://steamcommunity.com/sharedfiles/filedetails/?id=3798163198)
- **Dependency**: [BaseLib](https://steamcommunity.com/sharedfiles/filedetails/?id=3737335127) `>= 3.4.5`（不依赖 Auto-Anthonyology，可自由同装）
- **联机提示**：多人局两端配置须保持一致，推荐配合 [MpConfigSync](https://github.com/Twelve-eight/sts2-mpconfigsync) 自动同步主机配置。

## 2. RrcA4hKeyFix（三选一蓝钥匙修复）

独立轻量修复包：解决同时安装 **Relic Reward Choices（遗物三选一）** 与 **Act 4 Heart** 时，跳过宝箱无法获得蓝钥匙的问题；与 Qurious Crafting - Relics 同装时自动按独立包优先去重，绝不双发钥匙。

- **Current Version**: `0.1.3`（built & verified against Slay the Spire 2 **`v0.114.0`**; `min_game_version: 0.111.0` is retained from earlier releases and **has not been runtime-verified on pre-`0.114.0` hosts (`[U]`)** — players on older game builds should upgrade to `v0.114.0` if load issues occur）
- **Steam Workshop**: [3801352124](https://steamcommunity.com/sharedfiles/filedetails/?id=3801352124)
- **Dependencies**: [BaseLib](https://steamcommunity.com/sharedfiles/filedetails/?id=3737335127) `>= 3.4.5`、[Relic Reward Choices](https://steamcommunity.com/sharedfiles/filedetails/?id=3795496596) `>= 0.3.4`、[Act 4 Heart](https://steamcommunity.com/sharedfiles/filedetails/?id=3747537811) `>= 1.1.7`（缺任一前置时自动休眠）

---

## 安装 / Installation

- **创意工坊**：按上方链接分别订阅所需模组与前置。
- **手动安装（GitHub Releases）**：在 [Releases](https://github.com/Twelve-eight/AutoAnthonyRelics/releases) 中按需下载对应压缩包，解压至 `<Slay the Spire 2>/mods/`，解压后目录结构如下（**请勿**同时启用工坊版与手动本地版）：
  - `mods/QuriousCraftingRelics/{QuriousCraftingRelics.dll,QuriousCraftingRelics.pck,QuriousCraftingRelics.json}`
  - `mods/RrcA4hKeyFix/{RrcA4hKeyFix.dll,RrcA4hKeyFix.json}`

## 从源码构建 / Building from source

前置要求：**.NET 9 SDK** 与已安装的《杀戮尖塔 2》。

```bash
# QuriousCraftingRelics（产物：mod/.godot/mono/temp/bin/Release/QuriousCraftingRelics.{dll,pck}）
dotnet build mod/QuriousCraftingRelics.csproj -c Release \
  -p:Sts2Path="<path-to-Slay-the-Spire-2>" \
  -p:CopyToModsFolderOnBuild=false

# RrcA4hKeyFix 独立包（产物：standalone/RrcA4hKeyFix/.godot/mono/temp/bin/Release/RrcA4hKeyFix.dll）
dotnet build standalone/RrcA4hKeyFix/RrcA4hKeyFix.csproj -c Release \
  -p:Sts2Path="<path-to-Slay-the-Spire-2>" \
  -p:CopyToModsFolderOnBuild=false
```

详细设计与验证记录见 [DEVELOP.md](DEVELOP.md) 与 [DEVLOG.md](DEVLOG.md)。
