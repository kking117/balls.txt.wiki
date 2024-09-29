# Mechanical Notes

In vanilla, elements have different damage multipliers in TVHM+ and NVHM, this has been removed.<br>
For reference this is what Fire looks like in vanilla:

Health | NVHM | TVHM+
---|---|---
Flesh | x1.5 | x1.75
Armor | x0.75 | x0.4
Shield | x0.75 | x0.4

# Elemental Effect Damage


The way the elemental effect damage (damage over time or DoT) works has been changed to be closer to BL1. First of all the elemental effect damage of guns differ based on their type:

Gun | Base Elemental Effect Damage
---|---|
Vanilla | 1
Pistols | 0.8
Revolvers | 1.2
SMGs | 0.8
Rifles | 0.8
Shotguns | 0.8
Snipers | 1.2
Light Launchers | 1.2
Heavy Launchers | 1.8

* Maliwan guns further multiply this value by x1.25.
* While considered a Heavy Launcher, Bandit Launchers use the Light Launcher value since they fire more projectiles.

This partially mimics how elemental procs from BL1 worked, except these don't use the gun's card damage it instead uses its own base damage. This is to avoid elemental effect damage varying wildly between gun setups and to bridge the gap between BL1 and BL2 mechanics.

Elemental effect damage also has two multipliers, one based on its elemental type and the other is based on the target's maximum health.

Element | Damage Multiplier
---|---
Burn | x1
Corrode | x0.625
Electrocute | x2.5

> BL1 also does this for elemental procs so we're doing it here, in effect this just means all Elemental Effects deal the same amount of damage just over different times.

Enemies take additional damage from elemental effect based on their total base health (health + shields).<br>
The exact formula is: 0.8 + (0.1 x (Base Health + Base Shields)<br>
Lowest multiplier is: x1 at 2 total base health.<br>
Highest multiplier is: x5 at 42 total base health.

Enemy | Base Health | Damage Multiplier
---|---|---
Saturn | x81 | x5 (x8.9 without cap)
Badass Psycho | 16 | x2.4
Adult Bullymong | 7 | x1.5
GUN Loader | 5 | x1.3
Psycho | 2 | x1

> Enemies in BL1 seemingly take elemental effect damage damage based on their health, the exact formula I don't know. This is done so that Elemental Effect Damage feels similar to BL1 and also scales well.

Lastly these two changes do not apply to damage the player takes, elemental effect is already incredibly dangerous to the player we don't need more outliers.

> The intent of all of these changes is to make elemental effect damage feel relevant at all stages of the game, while not requiring excessive investment to be viable. This makes it a piece of a build rather than the entire build which allows for flexibility when you inevitably encounter an enemy that is immune to elemental effect.

# Non-Elemental

Health | NVHM | TVHM+
---|---|---
Flesh | x1 | x1
Armor | x0.8 | x0.8
Shield | x1 | x1

Additional Notes:
* Guns without elemental capacitors gain an extra +100% Critical Hit Damage (PreAdd).

# Explosive

Health | NVHM | TVHM+
---|---|---
Flesh | x1 | x1
Armor | x1 | x1
Shield | x0.8 | x0.8

# Fire

Health | NVHM | TVHM+
---|---|---
Flesh | x1.5 | x1.5
Armor | x0.4 | x0.4
Shield | x0.4 | x0.4

# Corrosive

Health | NVHM | TVHM+
---|---|---
Flesh | x0.6 | x0.6
Armor | x1.5 | x1.5
Shield | x0.4 | x0.4

Corrosion Attributes:
```
Damage Resistance (Scale): -5%
```

Additional Notes:
* Corrosion can stack, which means its attributes can as well.

# Shock

Health | NVHM | TVHM+
---|---|---
Flesh | x1 | x1
Armor | x1 | x1
Shield | x2 | x2

Electrocute Attributes:
```
Fire Rate (Scale): -100%
Movement Speed (Scale): -100%
Min Accuracy (Scale): +100%
```

# Slag

Health | NVHM | TVHM+
---|---|---
Flesh | x1 | x1
Armor | x1 | x1
Shield | x1 | x1

Slag Attributes:
```
Damage Resistance (Scale): -50% (-12.5% against Slag)
Movement Speed (Scale): -50%
Elemental Effect Chance Resistance (Scale): -100% (-25% against Slag)
Health Regen (Scale): -10000%
```

Additional Notes:
* Slag lasts 12 seconds instead of 8.
* Slag does not gain any extra benefit in UVHM, to be consistent with other elemental changes.
* Damage against slagged targets is not affected by player count, but duration still is.