This page provides example code for new recipe templates and materials.

## Materials

**Example 1. New materials**

At data pack location `morewoods:materials/alder.json`
```json
{
  "type": "wooden",
  "variants": {
    "block": "morewoods:alder_planks",
    "boat": "morewoods:alder_boat",
    "button": "morewoods:alder_button",
    "door": "morewoods:alder_door",
    "fence": "morewoods:alder_fence",
    "fence_gate": "morewoods:alder_fence_gate",
    "log": "morewoods:alder_log",
    "logs": "morewoods:alder_logs",
    "pressure_plate": "morewoods:alder_pressure_plate",
    "sign": "morewoods:alder_sign",
    "slab": "morewoods:alder_slab",
    "stairs": "morewoods:alder_stairs",
    "trapdoor": "morewoods:alder_trapdoor",
    "wood": "morewoods:alder_wood"
  }
}
```

**Example 2. Extended materials**

At data pack location `minecraft:materials/spruce.json`
```json
{
  "variants": {
    "chair": "furnish:spruce_chair",
    "table": "furnish:spruce_table"
  }
}
```

## Recipe Templates

**Example 1. Hammer**

At data pack location `hammers:templates/recipes/hammer.json`
```json
{
    "type": "minecraft:crafting_shaped",
    "pattern": [
        "###",
        " /",
        " / "
    ],
    "key": {
        "#": {
            "item$variant": "block"
        },
        "/": {
            "item": "minecraft:stick"
        }
    },
    "result": {
        "item$variant": "hammer",
        "count": 1
    },
    "$requirements": {
        "variants": [
            "block",
            "hammer"
        ]
    }
}
```

**Example 2: Ore Processing**

At data pack location `techinspired:templates/recipes/raw_from_crushing.json`

```json
{
    "type": "techinspired:crushing",
    "group$material": "ingot",
    "ingredient": {
        "item$variant": "ore"
    },
    "result$variant": "raw",
    "count": 2,
    "experience": 0.1,
    "crushingtime": 200
}
```