# Block Reference

> **[中文版](Blocks-zh)**

## Overview

| Category | Color | Count | Description |
|----------|-------|-------|-------------|
| Events | Orange | 10 | Game event hooks |
| Register | Pink | 14 | Item/recipe/building/tile/liquid/locale |
| Body | Green | 20+ | Player state setters |
| Limb | Teal | 15+ | Per-limb state access & actions |
| Item | Blue | 12 | Item operations |
| Sound | Purple | 2 | Play sound effects |
| World | Cyan | 7 | World manipulation |
| Flow | Deep Orange | 5 | Control flow |
| Values | Lime Green | 15+ | Math/string/random |
| Booleans | Dark Purple | 10+ | Comparisons/logic |
| Variables | Coral | 2 | Variable operations |
| Lists | Purple | 3 | List operations |

---

## Events (Orange)

Hat blocks — must be placed at the top of a script.

| Block | Description | Generated C# Method |
|-------|-------------|---------------------|
| when mod awakes | Fires on game load | `Awake()` |
| on every frame | Called every frame | `Update()` |
| when hurt | Player takes damage | `OnHurt(float amount)` |
| when die | Player dies | `OnDie()` |
| when pick up item | Item picked up | `OnPickup(Item item)` |
| when drop item | Item dropped | `OnDrop(Item item)` |
| when wear equipment | Equipment worn | `OnWear(Item item)` |
| when healed | Player healed | `OnHeal(float amount)` |
| when last stand | Last stand triggered | `OnLastStand()` |
| when enter world | New world entered | `OnEnterWorld()` |

---

## Register (Pink)

### Register Item

Basic item registration. Outputs `//REGISTER_ITEM:` marker, extracted by backend into `RegisterContent.cs`.

```
Register Item:
  ID: [custom item "myItem"]  ← must connect Item-type block
  Name: "My Item"
  Desc: "A description"
  Category: weapon | tool | medical | food | material | armor | container | misc | nospawn
  Sprite: [sprite "sprite.png"]  ← optional, connect Sprite-type block
```

### Register Advanced Item (CCL)

Uses `CustomItemInfo` for full CCL extension property support.

### Recipe Registration

```
Recipe:
  Ingredients: [list ...]  ← Array type
  Output: [item ...]       ← Item type
  Amount: [number ...]
  Condition: [number ...]  ← Output item condition (0~1)
  Repair: [true/false]     ← Is this a repair recipe
```

### Building Registration

```
Register Building:
  ID: "myBuilding"
  Name: "My Building"
  Desc: "A building"
  Health: 250
  Placement: Floor | Wall | Ceiling
```

### Tile Registration

```
Register Tile:
  ID: "myTile"
  Name: "My Tile"
  Health: 100
  Collider: Grid | Sprite | None
  Gen: Vein | HeavyVeins | Singular | Stripe | Inner | Outskirt
```

### Liquid Registration

```
Register Liquid:
  ID: "myLiquid"
  Name: "My Liquid"
  Desc: "A custom liquid"
  Color R/G/B: [number] [number] [number]
  Value per liter: [number]
```

Liquid flags: drinkable, healthUsable, injectable, injectionSickness, unobtainable

### Locale Registration

```
Locale:
  Type: item | building | title
  ID: "myItem"
  ZH: "中文名"
  EN: "English Name"
```

---

## Body (Green)

### Setters

| Block | Parameter |
|-------|-----------|
| eat | hunger, weight gain |
| drink | amount |
| set happiness | value |
| set temperature | value |
| talk | text |
| set pain | value |
| set stress | value |
| set heart rate | value |
| set blood pressure | value |
| set immunity | value |
| set energy | value |
| set brain health | value |
| set shock | value |
| set blood volume | value |
| set sickness | value |
| set wetness | value |
| set radiation | value |
| sleep | — |
| wake | — |

### Action Blocks

| Block | Description |
|-------|-------------|
| ragdoll | Trigger ragdoll physics |
| jump | Player jumps |
| switch hands | Swap left/right hand items |
| throw item | Throw held item |

---

## Limb (Teal)

### Limb Index

| Value | Body Part |
|-------|-----------|
| 0 | Head |
| 1 | Torso |
| 2 | Left Arm |
| 3 | Right Arm |
| 4 | Left Leg |
| 5 | Right Leg |

### Getters/Setters

- skin_health / set_skin_health
- muscle_health / set_muscle_health
- pain / set_pain
- bleed / set_bleed
- infection

### Booleans

- is broken
- is dislocated
- is infected
- is dismembered

### Actions

- break limb / mend limb
- dislocate limb / undislocate limb
- dismember

---

## Item (Blue)

### Action Blocks

| Block | Target | Operation |
|-------|--------|-----------|
| item | this/left/right | use/drop/equip |
| consume | this/left/right | amount |
| set item condition | this/left/right | =/+/- + value |
| set item weight | this/left/right | value |
| set item value | this/left/right | value |
| set decay minutes | this/left/right | value |
| set slot rotation | this/left/right | value |

### Advanced Item Property Blocks

| Block | Properties |
|-------|------------|
| set container properties | capacity, maxWeightPerItem, encumbranceReduction, itemsVisible, tagRestriction |
| set weapon/tool properties | damage, structuralDamage, distance, knockBack, cooldown, staminaUse, piercing |
| set wearable properties | wearLimb, slotId, armor, isolation, hitDurabilityLossMultiplier |
| set liquid container | capacity, autoFill, liquidId, liquidAmount |
| set battery properties | preset, startCharge, spawnWithBattery |
| set light properties | intensity, radius, color RGB |
| set bandage properties | effectiveness, skinHeal, bandageSlow, painReduction, boneHeal, dislocation |
| set syringe properties | capacity, amountPerUse, autoFill, liquidId, liquidAmount |

---

## World (Cyan)

| Block | Parameters |
|-------|------------|
| set tile | X, Y, tile ID |
| destroy block | X, Y |
| replace block | X, Y, old tile, new tile |
| spawn at | X, Y, item |
| give player item | item, amount |
| give player item to slot | item, slot, amount |
| player depth (meters) | — |

---

## Flow (Deep Orange)

| Block | Description |
|-------|-------------|
| if...then | Conditional branch |
| if...then...else | Conditional branch |
| repeat N times | Fixed-count loop |
| while...loop | Condition loop |
| for i = N to M loop | For loop |

---

## Values (Lime Green)

| Block | Type | Description |
|-------|------|-------------|
| number | Number | Direct number input |
| string | String | Direct text input |
| variable | Number | Read variable |
| custom item | Item | Input item ID |
| item | Item | Select vanilla item |
| math operation | Number | +, −, ×, ÷, %, pow |
| math function | Number | round, abs, sqrt, neg |
| random integer | Number | Range random |
| clamp | Number | Clamp range |
| string length | Number | String length |
| join | String | String concatenation |
| contains | Boolean | String contains |

---

## Booleans (Dark Purple)

| Block | Description |
|-------|-------------|
| true / false | Constants |
| is item equipped | Check equip state |
| is item in inventory | Check inventory state |
| number comparison | >, <, =, ≥, ≤ |
| and / or | Logical AND/OR |
| not | Logical NOT |

---

## Variables (Coral)

| Block | Description |
|-------|-------------|
| set...to | Set variable value |
| change...by | Increment variable |

---

## Lists (Purple)

| Block | Description |
|-------|-------------|
| list item N | Get list item |
| list length | Get list length |
| add to list | Append item |
