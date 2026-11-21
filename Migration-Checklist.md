# 迁移清单

照着勾。每条后面都标了"不勾会怎样"，以及去哪看细节。

- [ ] **1. 网络包全部换成 `BytePayload`**
  搜 `registerGlobalReceiver`、`ServerPlayNetworking.send`、`ClientPlayNetworking.send`。
  老式 `send(player, ID, buf)` 和 4 参回调一个都别留。
  不勾：编不过（老签名没了），或者编过但运行时收不到包。
  细节：[API 变化 §1](API-Changes)。

- [ ] **2. S2C payload 双端注册**
  每个要发的 S2C 包都得 `BytePayload.registerS2C(id)`，并且在客户端注册接收。
  不勾：服务端一发就炸（找不到 codec）。
  细节：[API 变化 §1](API-Changes)。

- [ ] **3. 检查 `FlagData` 用法**
  `grep -rn "getFlag()" 你的源码`，只有 `FlagData` 上调的那个要改成 `flag()`。
  `form.getFormFlag().contains("xxx")` 不用动。
  不勾：编不过。
  细节：[API 变化 §3](API-Changes)。

- [ ] **4. 形态注册不用动**
  `IForm` / `NormalForm` / `RegPlayerForms` 的签名没变，照旧 `registerPlayerForm`。
  不勾：没影响，这条只是让你别瞎改。

- [ ] **5. 动画控制器不用动**
  `AbstractAnimStateController`、`AnimStateControllerDP.*` 没变。只有想用新能力才碰 `AnimationHolder.setEasingType/setSkipFade`。
  细节：[API 变化 §2](API-Changes)。

- [ ] **6. 饰品不用动**
  `AccessoryItem` 的 `canEquip` 签名没变。只有要自己造槽位才用新的 `slotDataOf`。
  细节：[API 变化 §4](API-Changes)。

- [ ] **7. 自己写的 CCA component 要改 NBT 读写**
  `readFromNbt` / `writeToNbt` 的参数跟着 MC 变了，这是依赖改动，不是 SSC 的。
  不勾：编不过。
  去哪查：Minecraft 迁移文档 / [NeoForge primer](https://docs.neoforged.net/primer/docs/)。

- [ ] **8. 映射不用换，但看源码要换脑子**
  addon 继续 Yarn，Loom 会 remap。读 SSCU 源码时用 [API 变化 §0](API-Changes) 的对照表。
  不勾：没影响，但读源码会怀疑人生。

- [ ] **9. 跑 `./gradlew build`，别只 compile**
  Loom 的 mixin AP 会校验注入点，资源/AW 只有 `build` 查。
  不勾：进了游戏才发现 mixin 没注入。

- [ ] **10. 进游戏实测一遍**
  切形态、触发技能、看日志有没有 payload 注册失败 / 收包异常。
  不勾：release 之后被玩家骂。

## 还没核对的部分

- 1.21.11 / 26.1 / 26.2 / 26.3 分支的 public API 没逐个比过。上面结论只对 `ver/1.21.1_main` 负责。
- SSC 的依赖（Apoli / Calio / PAL / GeckoLib / CCA / Pehkui）自己改了啥，没列；去它们各自文档。
- 数据包格式（`ssc_form` 之类）这次没写，先把 Java API 写清楚。
