Weapon mechanics so you know what you're getting into.

## Cone

Cone is affected by 2 things:

* Base Cone
* Heat
* Movement

## Heat 

Heat is affected by 3 things

* Damage
* Base Cone
* Shots
* Weapon Movespeed
* Convars

Current Formula:

HeatAddedPerShot = 
(Damage*Shots*0.01) x
(math.max(0.001,BaseCone)^-0.1) x
(WeaponMovespeed / 250) x
GetConVarNumber("sv_css_heat_scale") x
