## Basic

### `datacriteria:int` and `datacriteria:float`

Delegates for `NumberRange.IntRange` and `NumberRange.FloatRange` respectively. Treated as primitives and thus basic types.

```json
{
  "number": 500,
  "range": {
    "min": 100,
    "max": 1000
  }
}
```

### `datacriteria:bool`

```json
{
  "bool": true
}
```

### `datacriteria:char`

The first character in a string value. Just specify one character, please.

```json
{
  "char": "a"
}
```

### `datacriteria:string`

```json
{
  "str": "lorem ipsum"
}
```

### `datacriteria:id`

`Identifier` equality predicate.

```json
{
  "id": "namespace:path/to/resource"
}
```

## Delegates

[The Minecraft wiki's advancement page](https://minecraft.fandom.com/wiki/Advancement/JSON_format#List_of_triggers) demonstrates a lot of these predicates in detail, but doesn't give them a dedicated format section of their own. Still, the following examples are limited.

### `minecraft:item`

`ItemPredicate` matcher. This actually matches an `ItemStack`, although it's an easy conversion from an `Item`. Use `datacriteria:id` if you only care about item IDs.

```json
{
  "item": {
    "items": [
      "minecraft:stick"
    ],
    "count": {
      "min": 10
    }
  }
}
```

### `minecraft:enchantments`

`EnchantmentPredicate` matcher. Takes a `Map<Enchantment, Integer>`. Contains one enchantment and matches against itself in the map if found. More useful as a `list_of` while passing the same map repeatedly.

```json
{
  "enchant": {
    "enchantment": "minecraft:sharpness",
    "levels": 3
  }
}
```

### `minecraft:state`

Matches either a `BlockState` or a `FluidState` as a `StatePredicate`. Use `Parameters.state(BlockState)` and `Parameters.state(FluidState)` respectively.

```json
{
  "state": {
    "properties": {
      "full": true,
      "direction": {
        "min": "north",
        "max": "west"
      }
    }
  }
}
```

### `minecraft:block` and `minecraft:fluid`

Matches a specific `BlockPos` as a `BlockPredicate` or `FluidPredicate`. Use `Parameters.block(ServerWorld, BlockPos)`.<br>
Note: `BlockPredicate` has an added `NbtPredicate` under the `nbt` field.

```json
{
  "block": {
    "blocks": [
      "minecraft:stripped_oak_log"
    ],
    "tag": "minecraft:logs"
  },
  "fluid": {
    "fluids": [
      "minecraft:water"
    ]
  }
}
```

### `minecraft:light_level`

Tests the light level at a block position using `LightPredicate`. Use `Parameters.block(ServerWorld, BlockPos)`. Essentially a wrapper around a `NumberRange.IntRange` as an object with a `light` key. [See example](#datacriteriaint-and-datacriteriafloat).

### `minecraft:entity_check`

Checks against one of the various predicates found in `EntityPredicates`. Input an `Entity`. Valid predicates:
- `exists`: Exists in the world; 'alive'
- `exists_and_living`: Exists and is an instance of `LivingEntity`
- `not_mounted`: Does not have any passengers and is not riding a vehicle
- `is_inventory`: Exists and is an instance of `Inventory`
- `not_creative_nor_spectator`
- `not_spectator`
- `can_collide`: Is not a spectator and passes `Entity#isCollidable`

### `minecraft:entity_type`

Tests an `EntityType<?>` as an `EntityTypePredicate`. Supports tags of entity types if a `#` is the first character.

```json
{
  "type": "#minecraft:skeletons",
  "just_stray": "minecraft:stray"
}
```

### `minecraft:entity_variant`

### `minecraft:entity_effects`

### `minecraft:entity_equipment`

### `minecraft:entity_flags`

### `minecraft:entity`

### `minecraft:player`

### `minecraft:damage_source`

### `minecraft:damage`

### `minecraft:distance`

### `minecraft:location`

### `minecraft:nbt`