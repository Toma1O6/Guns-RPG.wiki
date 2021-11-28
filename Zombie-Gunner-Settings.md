## Important links
[Weapon IDs](https://github.com/Toma1O6/Guns-RPG/wiki/Weapon-IDs)<br />
[Material IDs](https://github.com/Toma1O6/Guns-RPG/wiki/Material-IDs)

## File path
`./data/gunsrpg/loadout/zombieGunnerSettings.json`

## File structure
Root element is expected to be an array `[]` which contains all loadout entries `{}` inside. For example:
```json
{
    "globalProps": {
        "damageMultiplier": 0.5,
        "inaccuracy": 0.1,
        "accuracyBonus": 0.025
    },
    "loadouts": [
        {
            "weight": 15,
            "gun": "weaponID",
            "magazine": 7,
            "reloadTime": 40,
            "firerate": 20,
            "ammo": "materialID",
            "capColor": "ffffff"
        },
        {
            "weight": 30,
            "gun": "weaponID",
            "magazine": 13,
            "reloadTime": 60,
            "firerate": 4,
            "ammo": "materialID",
            "capColor": "ff0000",
            "shootTask": {
                "inaccuracy": 0.2,
                "accuracyBonus": 0.05,
                "damageMultiplier": 0.7,
                "burstSize": 3,
                "burstDelay": 15
            }
        },
        {
            "weight": 5,
            "gun": "weaponID",
            "magazine": 30,
            "reloadTime": 45,
            "firerate": [ 10, 8, 6 ],
            "ammo": [ "materialIDforEasyDiff", "materialIDforMediumDiff", "materialIDforHardDiff" ],
            "capColor": "00ff00",
            "shootTask": {
                "inaccuracy": 0.15,
                "accuracyBonus": 0.03,
                "damageMultiplier": [ 0.5, 0.75, 1.0 ],
                "burstSize": 2,
                "burstDelay": 6
            }
        }
    ]
}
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