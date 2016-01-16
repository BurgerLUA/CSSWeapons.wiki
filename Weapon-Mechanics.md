Weapon mechanics so you know what you're getting into.

## Cone

Current Formula:

( (BaseCone x BurstMultiplier x SilencedMultiplier x CrouchMultiplier x sv_css_cone_scale)
+ (Heat) )
+ SpeedMultiplier

BaseCone being the weapon's base cone value.
BurstMultiplier being an average of a 0.75 multiplier when in burst fire mode.
SilencedMultiplier being an average of a 0.9 multiplier when the weapon is silenced.
CrouchMultiplier being an average of a 0.65 multiplier when the user is crouching
Heat being the weapon's current heat.
SpeedValue being a scaled value based on the current player's speed.


***

## Heat 

Heat is affected by 3 things

* Damage
* Base Cone
* Shots
* Weapon Movespeed
* Convars

Current Formula:

HeatAddedPerShot = 
(Damage*Shots*0.01)
x (math.max(0.001,BaseCone)^-0.1)
x (WeaponMovespeed / 250)
x sv_css_heat_scale
