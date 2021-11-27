## Important links
[Weapon IDs](https://github.com/Toma1O6/Guns-RPG/wiki/Weapon-IDs)<br />
[Material IDs](https://github.com/Toma1O6/Guns-RPG/wiki/Material-IDs)

## File path
`./data/gunsrpg/loadout/zombieGunnerWeapons.json`

## File structure
Root element is expected to be an array `[]` which contains all loadout entries `{}` inside. For example:
```json
[
    {
        "weight": 15,
        "gun": "weaponID",
        "color": "ffffff",
        "firerate": 20,
        "ammo": "materialID"
    },
    {
        "weight": 30,
        "gun": "weaponID",
        "color": [
            "00ff00",
            "ffff00",
            "ff0000"
        ],
        "firerate": [
            3,
            6,
            9
        ],
        "ammo": [
            "easyDifficultyMaterialID",
            "normalDifficultyMaterialID",
            "hardDifficultyMaterialID"
        ]
    }
]
```

## Entry properties
### Weight
Defines propability that this entry will be picked from entry pool. <br />
> Bigger value = Bigger chance

How to calculate selection percentage? <br />
```
totalWeight = sum of all weights in the file.
weight = your picked weight.

% = (weight / totalWeight) * 100
```
For those curious, there's the [class](https://github.com/Toma1O6/Guns-RPG/blob/1.16.5/src/main/java/dev/toma/gunsrpg/util/math/WeightedRandom.java#L21) which handles the weight selection logic.

### Gun
This should be self explanatory. This property defines which gun will be used by entity.

### Ammo
This should be also self explanatory. Defines which ammo material will be used by entity.
However ammo material can also depend on difficulty. See the [Example](https://github.com/Toma1O6/Guns-RPG/wiki/ZombieGunnerWeapons#File-Structure) for more details. <br />
**Make sure the material is compatible with your weapon (i.e. pistols cannot use rocket materials) otherwise the entry will be ignored!**