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
    "lootConfiguration": {
        "common": [
            {
                "weight": 15,
                "item": "minecraft:dirt",
                "count": {
                    "function": "gunsrpg:constant",
                    "value": 16
                }
            },
            {
                "weight": 13,
                "item": "minecraft:grass",
                "count": {
                    "function": "gunsrpg:range",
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
                    "function": "gunsrpg:range",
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
