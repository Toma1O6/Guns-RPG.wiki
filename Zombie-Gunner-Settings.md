# Important links
[Weapon IDs](https://github.com/Toma1O6/Guns-RPG/wiki/Weapon-IDs)<br />
[Material IDs](https://github.com/Toma1O6/Guns-RPG/wiki/Material-IDs)

# File path
`./data/gunsrpg/loadout/zombieGunnerSettings.json`

# File structure
Root element contains 2 main configuration objects:<br />
- [globalProps](https://github.com/Toma1O6/Guns-RPG/wiki/Zombie-Gunner-Settings#global-properties) <br />
Global props is set of global attributes which are applied on all loadouts (unless overriden by specific loadout).

- [loadouts](https://github.com/Toma1O6/Guns-RPG/wiki/Zombie-Gunner-Settings#loadouts) <br />
Loadouts element contains set of all available loadouts, which are applied on zombie gunners based on their chance, which is specified by `weight` parameter.

**Example file**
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

# Structure properties
## Global properties
Property key: `globalProps` <br />
Property value: object `{}` containing set of properties defined below

### Mandatory properties
- `damageMultiplier`
- `inaccuracy`
- `accuracyBonus`

### Optional properties
*Element doesn't contain any optional properties*

## Global property values
### Damage multiplier
Key: `damageMultiplier` <br />
Determines damage multiplier which is applied to projectiles. Calculation:
```java
resultDamage = initialDamage * damageMultipler
```

### Inaccuracy
Key: `inaccuracy`<br />
Determines biggest projectile trajectory offset from target in degrees. <br />
For inaccuracy calculation, see [this article](https://github.com/Toma1O6/Guns-RPG/wiki/Zombie-Gunner-Settings#accuracy-calculation).

### Accuracy bonus
Key: `accuracyBonus`<br />
Reduces inaccuracy value based on difficulty. The value represents single step in inaccuracy reduction. For more details, go to [this article](https://github.com/Toma1O6/Guns-RPG/wiki/Zombie-Gunner-Settings#accuracy-calculation).

***
## Loadout properties
Property key: `loadouts` <br />
Property value: Array of loadouts defined in object structure.

### Mandatory properties
- `weight`
- `gun`
- `magazine`
- `reloadTime`
- `firerate`
- `ammo`

### Optional properties
- `capColor` -> when undefined, no color is applied
- `shootTask` -> when undefined, global properties are used

## Loadout property values
### Weight
Defines propability that this entry will be picked from entry pool. <br />
> Bigger value = Bigger chance

How to calculate selection percentage? <br />
```java
totalWeight = sum of all weights in the file.
weight = your picked weight.

% = (weight / totalWeight) * 100
```
For those curious, there's the [class](https://github.com/Toma1O6/Guns-RPG/blob/1.16.5/src/main/java/dev/toma/gunsrpg/util/math/WeightedRandom.java#L21) which handles the weight selection logic.

### Gun
This should be self explanatory. This property defines which gun will be used by entity.

### Magazine
Defines mob magazine capacity before it will have to reload. Value must be bigger than 0.

### Reload time
Defines mob reload time in ticks. Value must be bigger than 0.

### Firerate
Defines mob firerate. Firerate is defined as delay in ticks between shots. Value must be bigger than 0.

### Ammo
Defines which ammo will be used by the mob. You need to enter valid value which is present in [Material list](https://github.com/Toma1O6/Guns-RPG/wiki/Material-IDs) and the **material must be compatible with the weapon!**

### Cap color
Defines cap color of the mob. Value is in RGB format HEX code. You can use [this website](https://htmlcolorcodes.com/color-picker/) for HEX color picker.

### Shoot task
Allows further AI manipulation such as burst fire, inaccuracy or damage multiplier. For more info see [Shoot task JSON structure](https://github.com/Toma1O6/Guns-RPG/wiki/Zombie-Gunner-Settings#shoot-task-properties).

***

## Shoot task properties
Property key: `shootTask` <br />
Property value: Set of properties which directly influence AI from entity loadout.

### Mandatory properties
*Element doesn't contain any mandatory properties*

### Optional properties
- `inaccuracy` -> when undefined, value is taken from global properties
- `accuracyBonus` -> when undefined, value is taken from global properties
- `damageMultiplier` -> when undefined, value is taken from global properties
- `burstSize` -> when undefined, value is equal to `magazine` property
- `burstDelay` -> when undefined, value is equal to `firerate` property

## Shoot task property values
### Inaccuracy
Defines mob inaccuracy. Inaccuracy is defined as offset angle on X and Y axis in degrees.

### Accuracy bonus
Makes mob more accurate based on difficulty. This value is multiplied by `difficulty index` and subtracted from `inaccuracy`. For more details go to [this article](https://github.com/Toma1O6/Guns-RPG/wiki/Zombie-Gunner-Settings#accuracy-calculation).

### Damage multiplier
Allows you to have complete control over mob dealt damage. Result damage is
```java
damage = initialDamage * multiplier
```

### Burst size
Allows you to specify how many rounds can be fired by mob in some timeframe. This is particularly useful for automatic weapons with small firerate values, so your mobs are not always immediately dumping their magazines into you.

### Burst delay
Specifies delay in ticks for how long mob cannot shoot after finishing it's burst sequence.

# Implementation details
## Difficulty controlled property
Difficulty controlled properties allow you to define different values for different difficulties. For example you may want the mob to use more powerful ammo on hard difficulty and less powerful one on easy difficulty. All you have to do is to implement array of values for various difficulties as property value. Example:
```json
"someProperty": [
    "valueForEasyDifficulty",
    "valueForNormalDifficulty",
    "valueForHardDifficulty"
]
```

## Difficulty controlled property list
- `reloadTime`
- `firerate`
- `ammo`
- `shootTask.damageMultiplier`
- `shootTask.burstDelay`

## Accuracy calculation
Let's define values:<br />
```java
inaccuracy = 0.15
accuracyBonus = 0.05
```
Now ingame are 3 difficulties which allow hostile mob spawning - `Easy`, `Normal`, `Hard`. So we assign index to each difficulty like this:
| Difficulty | Index |
|------------|-------|
| Easy       | 1     |
| Normal     | 2     |
| Hard       | 3     |

Now we have everything we want. So now we can calculate final inaccuracy value which will be used.
```java
// Values
inaccuracy = 0.15
accuracyBonus = 0.05
difficultyIndex = 2
// Result
finalInaccuracy = inaccuracy - (difficultyIndex * accuracyBonus)
```
And that's it, nothing else needs to be done.
> If inaccuracy is smaller or equal 0 that means zombie gunner will have perfect accuracy