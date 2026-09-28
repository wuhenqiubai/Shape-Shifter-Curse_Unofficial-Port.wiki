# 文档简介
本文档仅介绍SSC非官方移植本体的变更与依赖的变化，对Minecraft、FabricAPI和CCA等依赖的变更会以链接的形式定向到站外文档。

首先，SSC模组本身是由多个模块组成的复杂系统，包括但不限于：
* 桥接`PlayerAniamtor`（SSCU中为`PlayerAnimationLibrary`）与`GeckoLib`的动画系统
* 独立实现的动画控制器
* 内嵌的`Origins`
* From形态系统
* 网络包同步

将SSC1.20.1的Mod/DataPack迁移到本非官方移植时，最需注重的即代码行为跨版本时的一致性，这是除了能编译能运行以外的第一准则。
> 在检查自己的Mod/DataPack有没有问题之前，请确认一下是不是SSCU的问题，因为我的早期实现极其差劲，截至目前，部分逻辑可能仍未复刻。

# 对于Vibe Coding（AI编程）
为了避免AI幻觉（瞎猜API），请给AI配备完善的代码参考和各个源码库，迁移指南也是可以的。
在此给出两个链接：

[NeoForge社区的迁移指南，泛用性好，包含Forge/NeoForge的变更](https://docs.neoforged.net/primer/docs/)

[Fabric Blog，即FabricAPI的破坏性变更](https://fabricmc.net/blog/)

以及，请积极的Clone你的依赖的源码，这是节省token的方式，不然AI翻Gradle缓存是极其磨蹭的

---
更新中
---
