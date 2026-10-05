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

---

# 对于Vibe Coding（AI编程）
为了减少AI幻觉（瞎猜API/乱讲语义），请给AI配备完善的代码参考和各个源码库，迁移指南也是可以的。
在此给出两个链接：

[NeoForge社区的迁移指南，泛用性好，包含Forge/NeoForge的变更](https://docs.neoforged.net/primer/docs/)

[Fabric Blog，即FabricAPI的破坏性变更](https://fabricmc.net/blog/)

以及，请积极的Clone你的依赖的源码，这是节省token的方式，不然AI翻Gradle缓存是极其磨蹭的。

PlayerAnimationLibrary、GeckoLib、CCA等模组的文档请自行查找，我个人认为写的没那两Loader的文档好（除了GL，其它的都有点草），NeoForge的文档看着不烧心。

---

# Gradle配置
首先，你需要添加JitPack仓库
```groovy
repositories {
    maven { url 'https://jitpack.io' } //添加这行
}
```
然后是依赖
```groovy
//推荐JitPack，因为它能够给予Apoli/Calio（如果你需要）
modImplementation 'com.github.wuhenqiubai.Shape-Shifter-Curse_Unofficial-Port:shape-shifter-curse-unofficial:版本见jitpack' 
modImplementation 'com.github.wuhenqiubai.Shape-Shifter-Curse_Unofficial-Port:Apoli-Legacy:版本同sscu'
modImplementation 'com.github.wuhenqiubai.Shape-Shifter-Curse_Unofficial-Port:Calio-Legacy:版本同sscu'
//其中，Apoli和Calio非必选，它们的版本号需要和sscu同步（除非你用了bom，这个问AI去），以防我动不动改小bug
//实在不行，万物皆可AI，豆包都行
//这些26.1以前的写法，26.1及以后请把modImplementation改为implementation，下面同理

//如果只依赖sscu，也可以用modrinth的
modImplementation "maven.modrinth:shape-shifter-curse-unoffical-port:版本号"

```

---

# 动画相关
sscu从PlayerAnimator（简称PA）迁移为PlayerAnimationLibrary（简称PAL）。

PAL作为PA的高版本官方续作，在拥有MoLang等特性（并且缓动函数大都正常，不像PA1.21.1的CatmullRom是假实现），我更建议用PAL；
其次，sscu1.21.1包含PA兼容层（及修复的CatmullRom缓动），但是不太稳定……

总的来说：sscu向下兼容动画/模型，关于GeckoLib4→GeckoLib5的变动，自行查找文档。

---
