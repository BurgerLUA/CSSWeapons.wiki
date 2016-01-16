Weapon mechanics so you know what you're getting into.

## Cone

Cone is based on the weapon's current heat (amount of bullets fired in a quick succession), weapon multipliers (burst fire, silencer), crouching, and movement. Crouching and shooting in short bursts will give you the greatest accuracy.

`Cone = ( (BaseCone x BurstMultiplier x SilencedMultiplier x CrouchMultiplier x sv_css_cone_scale) + (Heat) ) + SpeedMultiplier`

* BaseCone being the weapon's base cone value.
* BurstMultiplier being an average of a 0.75 multiplier when in burst fire mode.
* SilencedMultiplier being an average of a 0.9 multiplier when the weapon is silenced.
* CrouchMultiplier being an average of a 0.65 multiplier when the user is crouching
* Heat being the weapon's current heat.
* SpeedValue being a scaled value based on the current player's speed. High speed = high cone increase, no speed = no cone increase.


***

## Heat 

Heat is added by shooting the weapon frequently in quick succession. This causes inaccuracy. Heat is reduced over time, and can be managed by shooting in short bursts.

`HeatAddedPerShot = 
(BaseDamage*BaseShots*0.01)
x BaseCone * BaseConeMultiplier
x WeaponMovespeedMultiplier`

* BaseDamage being the weapon's base damage
* BaseShots being the weapon's base shots
* BaseCone being the weapon base cone
* BaseConeMultiplier being a multiplier causing low cones to have higher heat, and high cones to have lower heat.
* WeaponMovespeedMultiplier being a multiplier causing heavy weapons to have less heat and light ones to have more heat.

## Recoil

Much like heat, recoil is added by shooting the weapon.

`RecoilAddedPerShot = BaseDamage x BaseShots x BaseDelay x 1.875`

* BaseDamage being the weapon's base damage
* BaseShots being the weapon's base shots
* BaseDelay being the weapon's base delay

## Damage

Damage is based on where you hit, distance related and limb related.

`BaseDamage x getsmallest(1,DamageFalloff/Distance) x LimbMultiplier`

* BaseDamage being the weapon's base damage
* DamageFalloffbeing the weapon's base damage falloff
* Distance being the distance the bullet traveled before hitting the target
* LimbMultiplier being the limb multipliers (2 for head, 1 for torso, 0.5 for arms and legs)

