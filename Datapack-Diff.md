# 数据包 diff：SSC 1.20.1 → SSCU 1.21.1

[API 变化](https://github.com/wuhenqiubai/Shape-Shifter-Curse_Unofficial-Port/wiki/API-Changes) 管 Java 侧。这页管 JSON：power、origin、tag 这些数据包内容在迁移里到底变了什么。

> 其实呢，有一些是凭我个人偏好来改的，看看就得了，有没有报错还是建议丢进游戏测完看log，再回到这里。

数据是跑出来的，不是凭印象：把两边 `src/main/resources/data` 下的 544 个 power JSON 逐个解析后递归比较，`origins/` 和目录结构走 git diff。**544 个 power 里只有 27 个有差异**，剩下的原样。

## 怎么分"MC 侧"和"Apoli/Calio 侧"

- **MC 侧**：改了是因为 Minecraft 自己变了（注册表路径、命令语法、`FoodProperties` 字段）。只换 MC 版本也会遇到，跟 Apoli 无关。
- **Apoli/Calio 侧**：power JSON 的字段名/类型/枚举被 fork 改了。这是 Apoli/Calio 的破坏性变更。
- **SSC 自己**：内容调整，不是依赖问题，列出来只是为了说明这些不是遗漏项。

---

## A. 面向 MC 的变更

### A1. `/give` 的物品 NBT 换成 components

1.21 把物品 NBT 删了，改成组件。4 个狐狸形态的 creature bottle 文件里是这样改的：

```diff
- "/give @p minecraft:splash_potion{Potion:\"shape-shifter-curse:feed_potion\"}"
+ "/give @p minecraft:splash_potion[minecraft:potion_contents={potion:\"shape-shifter-curse:feed_potion\"}]"
```

涉及文件：`form_familiar_fox_2_use_illager_creature_bottle`、`form_familiar_fox_3_use_human_creature_bottle`、`form_familiar_fox_3_use_illager_creature_bottle`、`form_familiar_fox_3_use_sorcery_creature_bottle`。

### A2. 食物属性字段（`eat_entity` power 的 `food`）

`eat_entity` 是 SSC 自己的 power 类型，但 `food` 里装的是 MC 的 `FoodProperties`，字段跟着 MC 改了：

| 1.20.1 | 1.21.1 | 说明 |
|---|---|---|
| `hunger` | `nutrition` | 改名 |
| `always_edible` | `can_always_eat` | 改名 |
| `meat` | 没了 | 是不是肉改由 tag 判断，别在 JSON 里写 |
| `effects[].chance` | `effects[].probability` | 改名 |

实例是 `test_power.json`。这条对写 `eat_entity` 的 addon 最直接：字段照上表改。

### A3. 数据包目录单数化

1.21 注册表路径全改成单数。git 里看着 117 个新增 + 111 个删除，其实大部分是纯改名：

| 1.20.1 | 1.21.1 |
|---|---|
| `data/<ns>/advancements/` | `data/<ns>/advancement/` |
| `data/<ns>/recipes/` | `data/<ns>/recipe/` |
| `data/<ns>/loot_tables/` | `data/<ns>/loot_table/` |
| `data/<ns>/functions/` | `data/<ns>/function/` |
| `data/<ns>/tags/items/` | `data/<ns>/tags/item/` |
| `data/<ns>/tags/blocks/` | `data/<ns>/tags/block/` |
| `data/<ns>/tags/entity_types/` | `data/<ns>/tags/entity_type/` |
| `data/<ns>/tags/damage_types/` | `data/<ns>/tags/damage_type/` |

统计：73 个 R100（内容一模一样、纯改名），另有约 44 个相似度不到 100 的改名（配方之类内部也有调整，不属于 power API）。Trinkets 的 `trinkets/tags/items/` 也是同样改法。

### A4. 附魔和伤害类型进了数据包

新增：

- `data/origins/enchantment/water_protection.json`
- `data/origins/tags/damage_type/protected_by_water_protection.json`

1.21 把保护附魔这类东西改成数据驱动，原版的 `water_protection` 不再是一个能直接引用的硬编码值。addon 要是自己写过附魔，走同样的路。

---

## B. 面向 Apoli / Calio 的变更

这些是 power JSON schema 本身被 fork 改掉的地方。只观察到了下面三处，别的没动。

### B1. `item_on_item` 的 `result`：`item/amount` → `id/count`

```diff
 "result": {
-  "item": "minecraft:amethyst_shard",
-  "amount": 3
+  "id": "minecraft:amethyst_shard",
+  "count": 3
 }
```

实例：`form_allay_sp_amethyst_shard_from_block.json`。用 `item_on_item` 的 addon 都得改这两个键。

### B2. `particle`：对象变字符串

```diff
- "particle": { "type": "minecraft:cloud" }
+ "particle": "minecraft:cloud"
```

涉及 6 个文件：`form_anubis_wolf_{0,2,3}_wither_attack`、`form_snow_fox_bottled_snowfall{,_plus}_tool`、`form_spider_3_web_bridge`。

### B3. action 的 `space`：`local` → `local_horizontal`

```diff
- "space": "local"
+ "space": "local_horizontal"
```

涉及 5 个文件：`form_axolotl_2_water_spurt`、`form_ocelot_{1,2}_sneaking_jump_far`、`form_ocelot_3_jump_far`、`form_spider_3_jump_lower_and_far`。

### 没变的

544 个 power 里其余 517 个两版一模一样；Apoli 的 power `type` 一个都没改名，condition/action 的 `type` 也没改名（除了下面 C1 那种内容级替换）。

---

## C. SSC 自己的调整（不是依赖）

### C1. 狐狸药水制作换成了自定义 action

6 个 `form_familiar_fox_{2,3}_craft_*_potion.json`：

```diff
- "entity_action": { "type": "apoli:execute_command", "actions": [...] }
+ "entity_action": { "type": "shape-shifter-curse:consume_mana", "mana": 5 }
+ "result": { "id": "minecraft:splash_potion", "count": 3, "components": { "minecraft:potion_contents": { "potion": "minecraft:harming" } } }
```

`consume_mana` 是 SSCU 新加的自定义 action。这一段不是 APoli 改的，是内容重写——但它顺带展示了新写法：给物品用 `result` + `components`，别再拼命令。

### C2. 图腾物品修正

`form_anubis_wolf_3_undying.totem_stack.item`：`minecraft:air` → `minecraft:totem_of_undying`。之前写错成空气了。

### C3. 文案修正

3 个文件的 `modifier.name` 去掉了括号，纯展示文案。

---

## 给 addon 的用法

- 你写的是 **Apoli 原生 power**（`item_on_item`、`spawn_particle`、`execute_command` 之类）→ 对照 B 表改字段。
- 你写的是 **SSC 自定义 power**（`eat_entity` 等）→ 对照 A2 改食物字段；命令里给物品按 A1 改。
- 你自己的数据包目录 → 按 A3 单数化，否则加载不到。
- 迁移后跑一遍 `/reload`，日志里 `Failed to parse` 基本就是漏了上面某一条。

## 范围

- 只覆盖 `ver/1.21.1_main`；1.21.11 / 26.x 没做同样的 diff。
- 只覆盖 SSC 自己的 `data/`；你 addon 自己的数据包不在里面。
- 比较的是 JSON 的结构和值，不判断语义是否等价（比如两个不同的 tag 名恰好指向同一批物品，脚本不会合并）。
