The following extensions have been added for McMMO in GriefDefender

## Flags

* `ability-activate` - Controls whether or not a mcmmo ability can be activated in claim.  
  The following contexts are supported by this flag
  * `mcmmo:skill_level` - The skill level of mcmmo player
  * `mcmmo:skill_type` - The skill type.
* `player-disarm` - Controls whether or not a player can be disarmed in claim.  
* `rupture-damage` - Controls whether or not rupture damage can be applied in claim.  
  The following contexts are supported by this flag
  * `mcmmo:damage_amount` - The damage amount of rupture.
* `skill-use` - Controls whether or not a mcmmo skill can be used in claim.  
  The following contexts are supported by this flag
  * `mcmmo:brewing_block` - The brewing block used during alchemy brew event.
  * `mcmmo:brewing_ingredient` - The brewing ingredient used during alchemy brew event.
  * `mcmmo:repair_amount` - The repair amount used during repair check event.
  * `mcmmo:repair_material` - The repair material used during repair check event.
  * `mcmmo:repar_object` - The object that was repaired.
  * `mcmmo:salvage_item` - The salvaged item during salvage event.
  * `mcmmo:skill_level` - The skill level of mcmmo player
  * `mcmmo:skill_type` - The skill type.
  * `mcmmo:speed` - The speed during player catalysis event.

## Options

* `death-penalty` - Controls whether or not the death penalty will be applied in claim.  
* `xp-gain-modifier` - Controls the xp gain modifier applied to player in claim.  
  The following contexts are supported by this option
  * `mcmmo:skill_level` - The skill level of mcmmo player
  * `mcmmo:skill_type` - The skill type.
  * `mcmmo:reason` - The reason for xp gained.



## Party  

* Joining a party will grant accessor trust to mcmmo party in all owned claims.  
* Joining an ally will grant accessor trust to mcmmo ally in all owned claims.  
* Leaving a party will remove all trust to mcmmo party in all owned claims.  
* Removing an ally will remove all trust to mcmmo ally in all owned claims.   

## Debug

All mcmmo flags will show up in GriefDefender's debug just like any other flag.