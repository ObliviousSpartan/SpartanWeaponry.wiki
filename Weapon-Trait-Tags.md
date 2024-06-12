### ****Important**** 
The below info applies only to and is up to date for the version of Spartan Weaponry 3.0.7 for Minecraft 1.19.2.

## Info
The following contains a list of all Weapon Trait Tags being used in Spartan Weaponry

Adjusting these tags will allow weapons to have different traits based on their weapon type (e.g. Longsword) or their material (e.g. Copper)

It is **highly** recommended to set the replace value in the tag to 'true' to prevent just adding new traits to the weapon rather than replacing them.

Check here to see an implementation of these tags: [https://github.com/ObliviousSpartan/SpartanWeaponry/blob/f0ab270838beab0d9f16a026072e38244edf013f/src/generated/resources/data/spartanweaponry/tags/spartanweaponry/weapon_traits/greatsword.json](https://github.com/ObliviousSpartan/SpartanWeaponry/blob/f0ab270838beab0d9f16a026072e38244edf013f/src/generated/resources/data/spartanweaponry/tags/spartanweaponry/weapon_traits/greatsword.json)

For example, the tag below if overriding `spartanweaponry:greatsword` will replace the Greatsword traits to have the Shield Breach trait, rather than the Sweep III trait:

    {
      "replace": true,
      "values": [
        "spartanweaponry:two_handed_2",
        "spartanweaponry:reach_1",
        "spartanweaponry:shield_breach"
      ]
    }

Find the values for the Weapon Trait types here: [https://github.com/ObliviousSpartan/SpartanWeaponry/wiki/Weapon-Trait-Registry-Names](https://github.com/ObliviousSpartan/SpartanWeaponry/wiki/Weapon-Trait-Registry-Names)

## Restrictions
Traits can be any combination of four types: Melee, Ranged, Throwing and Action.
Depending on which trait you are attempting to apply to a weapon, there are restrictions on which traits can go on which weapon type.
Each weapon type has a Archetype which dictates which traits types can be applied to them.

Incompatible trait types on the Archetype's trait tag will result in errors showing up in the weapon's tooltip. Material trait tags will silently ignore them instead since some of their benefits won't apply to them.

Additionally only **one** Action Weapon Trait can be applied to any melee weapon type (since they use the use key to work) and can't be applied to material traits tags!

## Tags
|     Weapon Trait Tag Name     | Melee | Ranged | Throwing | Action
|-----------------------|-------|------|------|------|
|`spartanweaponry:dagger`| Yes | No | No | Yes |
|`spartanweaponry:parrying_dagger`| Yes | No | No | Yes |
|`spartanweaponry:longsword`| Yes | No | No | Yes |
|`spartanweaponry:katana`| Yes | No | No | Yes |
|`spartanweaponry:saber`| Yes | No | No | Yes |
|`spartanweaponry:rapier`| Yes | No | No | Yes |
|`spartanweaponry:greatsword`| Yes | No | No | Yes |
|`spartanweaponry:club`| Yes | No | No | Yes |
|`spartanweaponry:cestus`| Yes | No | No | Yes |
|`spartanweaponry:battle_hammer`| Yes | No | No | Yes |
|`spartanweaponry:warhammer`| Yes | No | No | Yes |
|`spartanweaponry:spear`| Yes | No | No | Yes |
|`spartanweaponry:halberd`| Yes | No | No | Yes |
|`spartanweaponry:pike`| Yes | No | No | Yes |
|`spartanweaponry:lance`| Yes | No | No | Yes |
|`spartanweaponry:longbow`| No | Yes | No | No |
|`spartanweaponry:heavy_crossbow`| No | Yes | No | No |
|`spartanweaponry:throwing_knife`| No | No | Yes | No |
|`spartanweaponry:tomahawk`| No | No | Yes | No |
|`spartanweaponry:javelin`| No | No | Yes | No |
|`spartanweaponry:boomerang`| No | No | Yes | No |
|`spartanweaponry:battleaxe`| Yes | No | No | Yes |
|`spartanweaponry:flanged_mace`| Yes | No | No | Yes |
|`spartanweaponry:glaive`| Yes | No | No | Yes |
|`spartanweaponry:quarterstaff`| Yes | No | No | Yes |
|`spartanweaponry:scythe`| Yes | No | No | Yes |
|`spartanweaponry:materials/wood`| Yes | Yes | Yes | No |
|`spartanweaponry:materials/stone`| Yes | Yes | Yes | No |
|`spartanweaponry:materials/iron`| Yes | Yes | Yes | No |
|`spartanweaponry:materials/golden`| Yes | Yes | Yes | No |
|`spartanweaponry:materials/diamond`| Yes | Yes | Yes | No |
|`spartanweaponry:materials/netherite`| Yes | Yes | Yes | No |
|`spartanweaponry:materials/copper`| Yes | Yes | Yes | No |
|`spartanweaponry:materials/tin`| Yes | Yes | Yes | No |
|`spartanweaponry:materials/bronze`| Yes | Yes | Yes | No |
|`spartanweaponry:materials/steel`| Yes | Yes | Yes | No |
|`spartanweaponry:materials/silver`| Yes | Yes | Yes | No |
|`spartanweaponry:materials/electrum`| Yes | Yes | Yes | No |
|`spartanweaponry:materials/lead`| Yes | Yes | Yes | No |
|`spartanweaponry:materials/nickel`| Yes | Yes | Yes | No |
|`spartanweaponry:materials/invar`| Yes | Yes | Yes | No |
|`spartanweaponry:materials/constantan`| Yes | Yes | Yes | No |
|`spartanweaponry:materials/platinum`| Yes | Yes | Yes | No |
|`spartanweaponry:materials/aluminum`| Yes | Yes | Yes | No |