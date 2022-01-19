# File path
`./data/gunsrpg/loot/airdrop.json`

# File structure
Root element must contain 2 main configuration objects:

* categories <br />
Categories are array of various rarities which will be used by airdrops

* lootConfiguration <br />
Loot configuration object contains mappings to ids defined in `categories` category and provides loot pools for them.

**Example file**
```json
{
    "categories": [
        {
            "id": "common",
            "weight": 80
        },
        {
            "id": "rare",
            "weight": 3
        }
    ],
    "slots": [
        {
            "count": 3,
            "weight": 15
        },
        {
            "count": 4,
            "weight": 15
        }
    ],
    "lootConfiguration": {
        "common": [
            {
                "weight": 15,
                "item": "minecraft:dirt",
                "count": {
                    "function": "gunsrpg:const",
                    "value": 16
                }
            },
            {
                "weight": 13,
                "item": "minecraft:grass",
                "count": {
                    "function": "gunsrpg:rng",
                    "min": 10,
                    "max": 16
                }
            }
        ],
        "rare": [
            {
                "weight": 15,
                "item": "gunsrpg:netherite_556mm",
                "count": {
                    "function": "gunsrpg:rng",
                    "min": 5,
                    "max": 15
                }
            }
        ]
    }
}
```

# Structure properties
## Categories
Property key: `categories` <br />
Property value: array `[]` containing category objects

### Category object structure
Each category is made of two simple properties: <br />
`id` - unique identifier for loot category <br />
`weight` - specifies how often will be this category used compared to other categories

## Loot configurations
Property key: `lootConfiguration` <br />
Property value: object `{}` containing mappings of loot pools for defined categories <br />

All category ids defined in `categories` array must contain their mappings in this object!

### Category loot pool properties
`item` - ID of item **mandatory** <br />
`weight` - Rarity of this loot pool entry **default: 1** <br />
`count` - count set function **default: 1**

# Count Function
## Functions
### Constant
Function ID: `gunsrpg:const` <br />

Uses `value` property which contains number in range from <0; 64>. Default value is `1`

### Random value from interval
Function ID: `gunsrpg:rng` <br />
`min` property defines lower bound of interval <br />
`max` property defines upper bound of interval <br />

Resulting interval looks like this: <`min`; `max`>