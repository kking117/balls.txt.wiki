# Mechanical Notes

In vanilla, elements have different damage multipliers in TVHM+ and NVHM, this has been removed.<br>
For reference this is what Fire looks like in vanilla:

Health | NVHM | TVHM+
---|---|---
Flesh | x1.5 | x1.75
Armor | x0.75 | x0.4
Shield | x0.75 | x0.4

Additionally base elemental effect damage now varies based on the gun's type:

Gun | Base Elemental Effect Damage | Maliwan
---|---|---
Vanilla | 1 | 1
Pistols | 1 | N/A
Revolvers | 1.5 | 1.875
SMGs | 1 | 1.25
Rifles | 1 | N/A
Shotguns | 1 | N/A
Snipers | 1.5 | 1.875
Light Launchers | 1.5 | N/A
Heavy Launchers | 3 | 3.75

> While considered a Heavy Launcher, Bandit Launchers use the Light Launcher value since they fire more projectiles.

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
* Corrosion deals x0.75 the listed amount, since it's the longest DoT.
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

Additional Notes:
* To make up for the fact that Electrocute is the shortest DoT and cannot stack, it now deals x2.5 the listed amount.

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