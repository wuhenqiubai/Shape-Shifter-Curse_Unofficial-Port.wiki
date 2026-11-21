# API 变化：SSC 1.20.1 → SSCU 1.21.1

这页只回答一个问题：**我以前按 SSC 1.20.1 的 API 写的 addon，换到 SSCU 要改哪几行？**

比较的两端：

| 端 | commit | 说明 |
|---|---|---|
| SSC | `upstream/master` @ `a3e8d33d` | MC 1.20.1，Yarn 映射，SSC 1.10.0 |
| SSCU | `ver/1.21.1_main` @ `bbce25e8` | MC 1.21.1，MojMap 映射，1.10.0.56 |

方法很笨：把这俩版本里 addon 真用到的类逐个抽 public/protected 签名出来对比，再人工把"MC 改名"和"SSC 自己改的"分开。下文的"没变"是逐签名比过的，不是感觉。

## 0. 先把映射这事说清楚

SSCU 源码是 MojMap，你的 addon 用 Yarn 也没事——Loom 会把 SSCU 的 jar 从 intermediary remap 到你的映射命名空间。[SSCAddon](https://github.com/wuhenqiubai/shape-shifter-curse-addon/tree/ver/1.21.1) 自己就是 `yarn 1.21.1+build.3`，直接依赖 SSCU 编译，一行映射都没换。

所以：**写 addon 不用管映射**。只有你要读 SSCU 源码、或者写 mixin/反射碰内部字段时，才需要这张对照表：

| Yarn（你写 addon 用的） | MojMap（SSCU 源码里的） |
|---|---|
| `net.minecraft.client.MinecraftClient` | `net.minecraft.client.Minecraft` |
| `net.minecraft.network.PacketByteBuf` | `net.minecraft.network.FriendlyByteBuf` |
| `PacketByteBufs` | `FriendlyByteBufs` |
| `net.minecraft.nbt.NbtCompound` | `net.minecraft.nbt.CompoundTag` |
| `net.minecraft.text.Text` | `net.minecraft.network.chat.Component` |
| `PlayerEntity` | `Player` |
| `ServerPlayerEntity` | `ServerPlayer` |
| `net.minecraft.util.Identifier` | `net.minecraft.resources.Identifier` |
| `ClientPlayNetworkHandler` | `ClientPacketListener` |

## 1. 网络包：多了一层 `BytePayload`

这是最硬的一项：不改编不过。

SSC 1.20.1 是裸 `PacketByteBuf` 那套：

```java
// 注册（老写法）
ClientPlayNetworking.registerGlobalReceiver(PACKET_CLAW_STATE, (client, handler, buf, sender) -> {
    int phase = buf.readInt();
    client.execute(() -> applyPhase(phase));
});

// 发送（老写法）
PacketByteBuf buf = PacketByteBufs.create();
buf.writeInt(phase);
ServerPlayNetworking.send(player, PACKET_CLAW_STATE, buf);
```

SSCU 新增了 `net.onixary.shapeShifterCurseFabric.networking.BytePayload`，一个 record：

```java
public record BytePayload(Type<BytePayload> id, FriendlyByteBuf data) implements CustomPacketPayload
```

配套的静态方法：`id(Identifier)`、`registerS2C(Identifier)`、`registerC2S(Identifier)`、`registeredS2C()`、`registeredC2S()`。单个包上限 1 MiB（`BytePayload.java` 里的 `MAX_SIZE`），超了直接抛。

用起来是这样（SSCAddon 的实际写法）：

```java
// 注册：S2C 要双端都注册，服务端 send 的时候需要 codec
BytePayload.registerS2C(PACKET_CLAW_STATE);

// 客户端收
ClientPlayNetworking.registerGlobalReceiver(BytePayload.id(PACKET_CLAW_STATE), (payload, ctx) -> {
    PacketByteBuf buf = payload.data();   // MojMap 里是 FriendlyByteBuf
    int phase = buf.readInt();
    ctx.client().execute(() -> applyPhase(phase));
});

// 服务端发
PacketByteBuf buf = PacketByteBufs.create();
buf.writeInt(phase);
ServerPlayNetworking.send(player, new BytePayload(BytePayload.id(PACKET_CLAW_STATE), buf));
```

几个容易踩的：

- 空包用 `PacketByteBufs.empty()`，别自己 new。
- 广播给多个玩家时，同一个 buf 不能反复 `send`，后发的会读到末尾。SSCAddon 是 `PacketByteBufs.copy(buf)` 给每个接收者一份（`SscAddonNetworking.java:237-249`）。
- S2C 只注册客户端会咋样？服务端发的时候找不到 codec，直接炸。注册两遍。
- C2S 同理，用 `BytePayload.registerC2S(...)`。

证据：`networking/BytePayload.java`；SSCAddon 的 `network/SscAddonNetworking.java`（注册在 `registerS2CPayloads`，发送在 `syncClawState` / `syncDashState` / `sendEmpty`）。

## 2. 动画：只加了三个口子

v3 那套控制器（`AbstractAnimStateController`、`AnimStateControllerDP.OneAnimController`、`WithSneakAnimController`、`AnimStateEnum`、`AnimUtils.AnimationHolderData`）公共签名没动，老 addon 的控制器能直接编。

新加的东西：

| 成员 | 作用 |
|---|---|
| `AnimationHolder.getEasingType()` / `setEasingType(EasingType)` | 每个动画自己的缓动类型，类型来自 PAL 的 `com.zigythebird.playeranimcore.easing.EasingType` |
| `AnimationHolder.isSkipFade()` / `setSkipFade(boolean)` | 跳过淡入淡出，切动画不想被过渡糊一层时用 |
| `AnimSystem.normalizeAnimBoneName(String)` | 骨骼名归一化工具，具体规则看实现 |
| `player_animation.ShortestArcFadeModifier`（新类） | 最短弧淡入修饰器 |

`AnimationHolder` 是链式用的，新字段也是返回 `this`，写法没变。

## 3. 形态：核心 API 没变，只有一个 FlagData 改成了 record

`IForm`、`NormalForm`、`RegPlayerForms`、`PlayerFormBodyType`、`IFormGroup` 的 public 签名和 SSC 1.20.1 一样。建形态还是：

```java
NormalForm form = new NormalForm(id)
        .formFlag(NoInstinct, SpecialForm)
        .perkTree(RegPerks.T_Xxx);
RegPlayerForms.registerPlayerForm(form);
```

变的是 `player_form.utils.FormUtils.FlagData`：

| | SSC 1.20.1 | SSCU |
|---|---|---|
| 类型 | `public static class FlagData` | `public record FlagData(String flag)` |
| 读 flag | `flagData.getFlag()` | `flagData.flag()` |
| 判断 | `flagData.hasFlag(form)` | 没变 |

预定义常量（`NoInstinct`、`SpecialForm`、`NoCursedMoonEffect` 这些）签名没变，`new FlagData("x")` 也还能用（record 构造器同签名）。只有你自己调过 `getFlag()` 才要改成 `flag()`。判断形态的常规写法跟以前一样，SSCAddon 满仓的 `form.getFormFlag().contains("special_form")` 一个字没动。

## 4. 饰品：`AccessoryItem` 多了个 `slotDataOf`

新增：

```java
public static SlotData slotDataOf(String ioName, @Nullable String group, @Nullable String slotName, int index)
```

拿槽位标识用的，`SSCAddon` 里继承 `AccessoryItem` 的那些物品（`ActiveCoralNecklaceItem` 之类）的 `canEquip(ItemStack, LivingEntity, SlotData)` 签名没变，不用跟着改。

## 5. 杂项

- 新增 `status_effects.TStatusApplier`，有个 `applyStatusByChance(...)`（3 参）。要按概率挂状态可以直接用，省得自己算 random。
- `networking.ModPacketsC2S` 删了 `sendDetachRequest(1)`，加了 `registerClient()`。你如果调过 detach 请求，得自己补包；一般 addon 用不到。
- `render.form_render.FormModel.handleAnimations(3)` 没了。这是渲染内部方法，正常 addon 不该调；调了说明你在掏 SSC 内部，照着 `FormRenderFeature` 的流程自己迁。
- `FormDataPackReloadListener.reload(1)` 变成 `onResourceManagerReload(1)`，Fabric 资源监听接口的改名，跟 SSC 自己无关。

## 6. 明确没变的部分（可以少改很多）

下面这些在 SSCU 里 public 签名和 SSC 1.20.1 一致，逐个比过的：

| 包 / 类 | 状态 |
|---|---|
| `player_form.IForm / NormalForm / RegPlayerForms / PlayerFormBodyType / IFormGroup` | 一样 |
| `player_form.utils.PlayerFormComponent / RegPlayerFormComponent / TransformManager` | 一样（NBT 读写那两个方法的参数跟着 MC 变了，见第 7 节） |
| `player_form.skin.PlayerSkinComponent / RegPlayerSkinComponent` | 一样（同上） |
| `perk.*`（`IPerk`、`NormalPerk`、`PerkTree`、`RegPerks`、`VirtualPerk`、`IPerkClient`） | 一样 |
| `minion.IMinion / IPlayerEntityMinion / MinionRegister / PlayerMinionComponent` | 一样（`MinionBase` 里跟 MC 改名的方法见第 7 节） |
| `mana.ManaUtils / ManaComponent / RegManaComponent` | 一样（NBT 同上） |
| `status_effects.CTPUtils`、`player_animation.v3.*` | 一样 |
| `items.RegCustomItem / RegCustomPotions`、`blocks.RegCustomBlock` | 一样 |

## 7. 不是 SSC 的改动，别在这里找答案

比较两边源码时会看到一堆签名对不上，大部分不是 SSC 改的，是依赖改了、SSC 跟着改。这里只按类别点名，不抄细节：

| 你碰到的改动 | 属于 | 去哪查 |
|---|---|---|
| 原版类/方法改名、NBT 读写参数变化、实体/方块/屏幕方法签名变化 | Minecraft | [NeoForge primer](https://docs.neoforged.net/primer/docs/) 末尾的改名对照表 |
| 网络接收回调签名变化、payload 注册方式、资源监听接口签名 | Fabric API | [Fabric Blog](https://fabricmc.net/blog/) |
| 动画/渲染方法消失或改签名 | GeckoLib（1.21.x 是 GL4，26.x 是 GL5） | [GL5 新 wiki](https://wiki.geckolib.com/) / [GL4 旧 wiki](https://github.com/bernie-g/geckolib/wiki) |
| 形态缩放的调用方式 | Pehkui-Rebuilt | API 没改，参照原版 Pehkui；Rebuilt 只是加了自己的 datapack/配置 |
| Origin / power 的 JSON 字段 | Apoli-Legacy / Calio-Legacy（BluSpring fork） | 没有独立文档；破坏性变更拿 SSC 和 SSCU 的 power 对 diff（数据 + `apoli/`、`calio/` 子项目），见迁移文档里那节 |
| 动画/骨骼 API | PlayerAnimationLibrary | [docs.zigythebird.com](https://docs.zigythebird.com/) |
| component / NBT 序列化 | Cardinal Components | [ladysnake.org/wiki/cardinal-components-api](https://ladysnake.org/wiki/cardinal-components-api/) |
| 饰品槽 | Trinkets / Curios | [Trinkets wiki](https://github.com/emilyploszaj/trinkets/wiki) / [Curios 文档](https://docs.illusivesoulworks.com/category/curios) |

这份 wiki 不展开这些内容，上面的链接够你查了。
