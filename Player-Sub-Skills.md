Sub-skills can not be increased directly . They are influenced by the main skills (Strength, Dexterity, Vigor, Resistance)

## Damage Influences
***
### Physical Damage (Base value 1) 
`([Base Value] x [influence]) x ( ([Dexterity] x [Strenght]) - ([Magic] x 0.025) x 0.05)`
### Fire , Lightning  , Poison and Magic Damage (Base value 0) 
`[Base Value] x [influence] `

**Influence :** Is a sub-skill multiplier (Players have a influence of 1 and , for example , bosses will have 3 or 5 or influence , it will make have the Player level but with more dmg/def/health/stamina/etc...).

**Base Value :** Is the default value of the sub-skill.

## Defense Influences
***
### Physical Defense (Base Value 1)
`([Base Value] x [influence]) x ( [Vigor] x [Resistance] - ([Magic] x 0.025) x 0.05)`
### Fire Defense (Base Value 1)
`([Base Value] x [influence]) x ( ([Vigor] x [Resistance]) x 0.0025)`
### Lightning Defense (Base Value 1)
`([Base Value] x [influence]) x ([Resistance] x Magic x 0.025)`
### Poison Defense (Base Value 1)
`([Base Value] x [influence]) x ([Vigor] x 0.25)`
### Magic Defense (Base Value 1)
`([Base Value] x [influence]) x ([Magic] x 0.05 - ([Vigor] x [Resistance] x 0.025))`

**Why Defense is more complex than Damage?**

Idk , but the system works very well . The weapons will gave more damage than armors have defense so this can balance a bit. (A because no one gave fire , poison or lightning dmg with bare hands)