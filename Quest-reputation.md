## General information
Reputation is used to determine base tier of quests given by [Mayor](https://github.com/Toma1O6/Guns-RPG/wiki/Mayor). Reputation is tied to specific Mayor, so even if you manage to max out one Mayor, the moment you find new one, you will have to level up reputation again for the new mayor.

## Status overview
There are 5 stages of reputation:
- `STRANGER` - Default status assigned to everyone upon first interaction
- `NEUTRAL` - Unlocked after reaching reputation value of 5.0, unlocks tier II quests.
- `FRIENDLY` - Unlocked after reaching reputation value of 10.0, unlocks tier III quests.
- `LOYAL` - Unlocked after reaching reputation value of 20.0, unlocks tier IV quests.
- `HERO` - Unlocked after reaching reputation value of 40.0, unlocks tier V quests.

## Reputation functionality and calculation
Your exact reputation value is hidden to you, however there are few things you should know. You cannot go below 0, even if you fail every quest. And once reaching max value which is `50.0`, you will be rewarded with special item.

Reputation calculation is quite simple:
For completed quest:
```js
reputationReward = questTier * 0.2
```
For failed quest:
```js
reputationPenalty = questTier * 0.3
```

Based on these calculations you can see, that failing quests will cost you more reputation than completing exactly same quest. So you need to be careful and actually only choose quests which you believe can be finished by you. 