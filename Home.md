# SSCU Wiki

这是索引。下面每篇都只讲 **SSCU 自己** 的东西——SSC 1.20.1 到 SSCU 的变化。Minecraft、FabricAPI等依赖的改动不说明。

> 总体由大肥鱼编辑，语言风格异常激烈，我也不知道怎么回事，将就一下。(QwQ)

## 适用版本

| 项 | 值 |
|---|---|
| SSC 基线 | `upstream/master` @ `a3e8d33d`（2026-11-18，MC 1.20.1，Yarn，SSC 1.10.0） |
| SSCU 目标 | `ver/1.21.1_main` @ `bbce25e8`（2026-11-18，MC 1.21.1，MojMap，1.10.0.56） |
| 已核对 | 只有 1.21.1 逐个 public 核对；1.21.11 / 26.1 / 26.2 / 26.3 还没做 |
| 对照样本 | [shape-shifter-curse-addon](https://github.com/wuhenqiubai/shape-shifter-curse-addon/tree/ver/1.21.1)（Yarn 映射，虽然我更不下去了） |

## 页面

| 页面 | 概述 |
|---|---|
| [版本迁移文档](https://github.com/wuhenqiubai/Shape-Shifter-Curse_Unofficial-Port/wiki/Shape%E2%80%90Shifter%E2%80%90Curse-Unofficial%E2%80%90Port-%E7%89%88%E6%9C%AC%E8%BF%81%E7%A7%BB%E6%96%87%E6%A1%A3) | 迁移总说明，以及一些注意事项 |
| [API 变化](https://github.com/wuhenqiubai/Shape-Shifter-Curse_Unofficial-Port/wiki/API-Changes) | SSC → SSCU 变了的 public API，带 before/after |
| [迁移清单](https://github.com/wuhenqiubai/Shape-Shifter-Curse_Unofficial-Port/wiki/Migration-Checklist) | 照着勾，别靠记忆 |
| [数据包 diff](https://github.com/wuhenqiubai/Shape-Shifter-Curse_Unofficial-Port/wiki/Datapack-Diff) | 544 个 power JSON 实际 diff 结果，MC 侧 / Apoli 侧分开 |

## 三条前提

- SSCU 的源码是 **MojMap**，addon 继续用 **Yarn** 也能编译，Loom 会做映射。别看到 `FriendlyByteBuf` 就以为要改映射，正常写 addon 不用。
- 这 wiki 只写 SSC 自己的 API。MC / Fabric / Apoli / Calio / PAL / GeckoLib / CCA / Pehkui 的变更，去各自文档。要链接的清单在[版本迁移文档](https://github.com/wuhenqiubai/Shape-Shifter-Curse_Unofficial-Port/wiki/Shape%E2%80%90Shifter%E2%80%90Curse-Unofficial%E2%80%90Port-%E7%89%88%E6%9C%AC%E8%BF%81%E7%A7%BB%E6%96%87%E6%A1%A3)末尾。
- 每条 API 结论都能在 SSCU 源码里找到对应文件；有出入请开 issue。
