# 文档简介

这份文档讲的是：**把 SSC 1.20.1 的 Mod / 数据包搬到 SSCU 时，除了能编译、能跑，还要注意什么。** 依赖（MC、Fabric API、Apoli、Calio、PAL、GeckoLib、CCA、Pehkui）自己的变更不在这里展开——那些去各自文档，文末留了清单。

SSC 本身是一堆东西拼起来的，包括但不限于：

* 把 `PlayerAnimator`（SSCU 里换成 `PlayerAnimationLibrary`）桥到 `GeckoLib` 的动画层
* 自己实现的动画控制器（`player_animation/v3`）
* 内嵌的 `Origins`
* Form 形态系统
* 网络包同步（SSCU 里包了一层 `BytePayload`）

跨版本迁移时最要命的是**行为一致性**，不是"能编译"。你以前写的逻辑到了 1.21.1 上跑出来效果不对，那也是迁失败了。

> 先确认一件事：出问题的是你的 addon，还是 SSCU 本身没复刻好。SSCU 早期实现很糙，有些逻辑到现在可能还没补。查的时候别一上来就怀疑自己。

---

# 真正的 API 变化

这页只是总说明。**SSC 自己的 Java API 具体改了哪几处、before/after 怎么写，看 [API 变化](API-Changes)。** 一句话版本：

- 网络包换成了 `BytePayload`，这个不改编不过。
- `FormUtils.FlagData` 从 class 改成 record，`getFlag()` 变 `flag()`。
- 形态、Perk、Minion、Mana、动画控制器的公共 API 基本没动。

改完照着 [迁移清单](Migration-Checklist) 勾一遍。

---

# 对于 Vibe Coding（AI 编程）

AI 会瞎编 API、乱讲语义，这跟它聪不聪明没关系，是它没看过你的源码。给它喂足上下文：

- [NeoForge/primer 迁移指南](https://docs.neoforged.net/primer/docs/)：泛用性好，MC 原版的改名和增删都在尾巴的对照表里。
- [Fabric Blog](https://fabricmc.net/blog/)：讲 Fabric API 的破坏性变更，primer 不覆盖的那一半。

还有一条：**把依赖源码 clone 下来**。让 AI 翻 Gradle 缓存里的 jar 又慢又容易看错签名，直接给源码路径快得多。

PlayerAnimationLibrary、GeckoLib、CCA 这些的文档自己找。个人看法：除了 GeckoLib 的文档还能看，其它几个都挺草，NeoForge 那两份看着不烧心。

---

# Gradle 配置

先加 JitPack：

```groovy
repositories {
    maven { url 'https://jitpack.io' } // 加这行
}
```

依赖：

```groovy
// 推荐 JitPack，因为能一起拿到 Apoli / Calio
modImplementation 'com.github.wuhenqiubai.Shape-Shifter-Curse_Unofficial-Port:shape-shifter-curse-unofficial:版本见jitpack'
modImplementation 'com.github.wuhenqiubai.Shape-Shifter-Curse_Unofficial-Port:Apoli-Legacy:版本同sscu'
modImplementation 'com.github.wuhenqiubai.Shape-Shifter-Curse_Unofficial-Port:Calio-Legacy:版本同sscu'
// Apoli / Calio 非必选，但版本号要和 SSCU 同步（除非你用 bom），免得 SSCU 修小 bug 时对不上版本。
// 26.1 以前用 modImplementation；26.1 及以后改 implementation，下面同理。

// 只依赖 SSCU 的话，也可以用 Modrinth 的
modImplementation "maven.modrinth:shape-shifter-curse-unoffical-port:版本号"
```

---

# 动画相关

SSCU 从 PlayerAnimator（PA）换成了 PlayerAnimationLibrary（PAL）。

PAL 是 PA 的高版本续作，MoLang 那些特性都有，而且缓动函数大多是真的——不像 PA 1.21.1 的 CatmullRom 是个假实现。所以建议直接用 PAL。

SSCU 1.21.1 还留着 PA 兼容层（顺手修了 CatmullRom 缓动），但不太稳，能不用就别用。

模型和动画资源是向下兼容的，老的 geo/animation 基本能直接读。GeckoLib 4 → 5 的破坏性改动自己查文档，这属于依赖变更，不在这份文档的范围里。

---

# 依赖变更去哪查

这些不是 SSC 的 API，wiki 不写细节，只给入口：

| 依赖 | 查什么 | 链接 |
|---|---|---|
| Minecraft 1.20.1 → 1.21.1 | 原版方法改名/删除 | [NeoForge primer](https://docs.neoforged.net/primer/docs/) |
| Fabric API | 事件、payload、资源监听接口 | [Fabric Blog](https://fabricmc.net/blog/) |
| Apoli-Legacy / Calio-Legacy | 用的 [BluSpring](https://github.com/BluSpring) 的 fork，Power 那套基本没动；细的破坏性变更没有文档，得拿 SSC 和 SSCU 的 power 对 diff | 看下面"Apoli / Calio 怎么 diff" |
| PlayerAnimationLibrary（PAL） | 动画、MoLang、骨骼 API | [docs.zigythebird.com](https://docs.zigythebird.com/) |
| GeckoLib（GL5，26.x） | 新版渲染/模型 API | [wiki.geckolib.com](https://wiki.geckolib.com/) |
| GeckoLib（GL4，1.21.x） | 老版渲染/模型 API | [旧 wiki](https://github.com/bernie-g/geckolib/wiki) |
| Cardinal Components（CCA） | component 注册与 NBT 序列化 | [ladysnake.org/wiki/cardinal-components-api](https://ladysnake.org/wiki/cardinal-components-api/) |
| Pehkui-Rebuilt | 缩放 API | API 没动，用法同原版 Pehkui；Rebuilt 只加了 datapack 和配置 |
| Trinkets | 饰品槽 API | [Trinkets wiki](https://github.com/emilyploszaj/trinkets/wiki) |
| Curios | 饰品槽 API | [Curios 文档](https://docs.illusivesoulworks.com/category/curios) |

这份表只做导航，不抄细节；链接失效请开 issue。

## Apoli / Calio 怎么 diff

这俩没有 changelog 可查，别等文档了。要看破坏性变更，盯两处：

1. **数据侧**：SSC 1.20.1 的 power / origin JSON，和 SSCU 里同名数据对 diff。字段改名、类型收紧、默认值变化都在这里露出来。
2. **代码侧**：SSCU 把 `apoli/`、`calio/` 直接作为子项目放在仓库里；把你用的 Apoli/Calio 版本和这两个子项目 diff，注册表 ID、序列化类型、condition 解析这些差异就在这。

diff 出来再决定要不要改你的 power 文件，别照着旧版 Origins 文档硬套。

已经跑过一遍：结果在 [数据包 diff](https://github.com/wuhenqiubai/Shape-Shifter-Curse_Unofficial-Port/wiki/Datapack-Diff)。544 个 power 里 27 个有差异，分 MC 侧 / Apoli 侧 / SSC 自己三类列好了，直接照着改。
