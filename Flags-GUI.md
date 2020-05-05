The flag GUI is designed to allow both users and admins to easily administer their claim flags.

The command to access the flags GUI is `/cf` or `/gd flag claim`

## Admin

When an admin runs the command, they will see the following

![Admin GUI](https://i.imgur.com/qhjURb6.png)

By default, admins have access to 2 modes `PRESET` and `ADVANCED`.
The `PRESET` mode is designed for users that a claim owner can modify to further control his/her claim.
There are 2 delivered groups that GD ships with, `USER` and `ADMIN`.  
By default, ALL `USER` flags start off as `undefined` which simply means it has not been set in the claim.
Both groups are dynamically generated on server startup from config as shown below

<details>
  <summary>Custom Flag Config</summary>

```GriefDefender {
    # Used to define a group of custom flags for players/admins.
    # Each group defined will be displayed in the flag GUI for users.
    # Groups can have the following settings : 
    #    enabled=<true|false>: Whether the group is enabled.
    #    admin-group=<true|false>: Whether this group is considered for admin use only.
    #    Note: GUI toggles in admin groups will always use configured definition contexts.
    #          However, non-admin groups, such as 'user', will always apply to current claim only.
    #    Note: If you assign users the permission 'griefdefender.admin.advanced-flags', they will be able to access admin presets within the claim tab.
    #          It is recommended not to assign this permission to users for best experience.
    #    hover=<text>: The hover text to be displayed when hovering over group name in GUI.
    #    title=<text>: The title text to be used for TAB display.
    #    value=<true|false>: This is used to set a default value for the flag definition. It is only used in conjunction with 'override=<type>, default=<type> settings.
    #    contexts=["key=value"]: A list of definition contexts that will be applied to all permissions.
    # Note: This is primary used with 'default' and 'override' contexts. Ex. contexts=["default=global"]
    # Note: You must specify one of the following contexts :'gd_claim_default=<type>' , 'gd_claim_override=<type>', or 'gd_claim=claim'
    # Each group will have an associated permission in order to be viewable.
    # The 'user' group will use the permission : 'griefdefender.custom.flag.group.user'
    # The 'admin' group will use the permission : 'griefdefender.custom.flag.group.admin'
    # Within each group, you can define flag definitions.
    # Each flag definition must be defined in the following format:
    # enabled: Controls whether the definition is enabled. Accepts a value of 'true' or 'false'
    # default-value: The default value to assign flag definition.
    # description: The flag description to display on hover. Uses the legacy text format.
    # permissions: The list of permissions to link to definition. Each permission accepts the following contexts :
    #    flag=<linked-flag>: This context is used to link the permission to a GD specific flag. Ex. 'flag=block-break' would link permission to GD's block-break flag
    #    source=<id>: This context is used to specify a source id such as 'minecraft:creeper'.
    #    target=<id>: This context is used to specify a target id such as 'minecraft:chest'.
    #    state=<properties>: This context is used to specify a blockstate property such as 'state=lit:true'.
    # Note: All flag definitions that contain a definition context of 'gd_claim_default' or 'gd_claim_override' will be applied to permissions during server startup.
    # Note: Required if no source or target context is specified, the permission will default to ALL.
    # Note: Available contexts are : flag, source, target, state, used_item, item_name
    # These contexts may change, See https://github.com/bloodmc/GriefDefender/wiki for latest information.
    custom-flags {
        groups {
            admin {
                # Set to true if this flag group is for admin use only.
                # Note: If admin group, the permission is 'griefdefender.admin.custom.flag.<groupname>
                # Note: If user group (admin set false), the permission is 'griefdefender.user.custom.flag.<groupname>
                admin-group=true
                definitions {
                    chorus-fruit-teleport {
                        contexts=[
                            "gd_claim_default=basic"
                        ]
                        default-value=false
                        description="Controls whether a player can use chorus fruit to teleport."
                        enabled=true
                        permissions=[
                            "flag=interact-item-secondary, target=minecraft:chorus_fruit"
                        ]
                    }
                    creeper-block-explosion {
                        contexts=[
                            "gd_claim_default=basic"
                        ]
                        default-value=false
                        description="Controls whether a creeper can explode blocks."
                        enabled=true
                        permissions=[
                            "flag=explosion-block, source=minecraft:creeper"
                        ]
                    }
                    creeper-entity-explosion {
                        contexts=[
                            "gd_claim_default=basic"
                        ]
                        default-value=false
                        description="Controls whether a creeper can explode entities."
                        enabled=true
                        permissions=[
                            "flag=explosion-entity, source=minecraft:creeper"
                        ]
                    }
                    exp-drop {
                        contexts=[
                            "gd_claim_default=basic"
                        ]
                        default-value=true
                        description="Controls whether experience orbs can drop."
                        enabled=true
                        permissions=[
                            "flag=entity-spawn, target=minecraft:xp_orb"
                        ]
                    }
                    fall-player-damage {
                        contexts=[
                            "gd_claim_override=global"
                        ]
                        default-value=true
                        description="Controls whether players can take fall damage."
                        enabled=true
                        permissions=[
                            "flag=entity-damage, target=minecraft:player, source=minecraft:fall"
                        ]
                    }
                    fire-spread {
                        contexts=[
                            "gd_claim_override=basic"
                        ]
                        default-value=false
                        description="Controls whether fire can spread."
                        enabled=true
                        permissions=[
                            "flag=entity-damage, source=minecraft:fire",
                            "flag=block-modify, source=minecraft:fire"
                        ]
                    }
                    monster-animal-damage {
                        contexts=[
                            "gd_claim_default=basic"
                        ]
                        default-value=false
                        description="Controls whether monsters can deal damage to animals."
                        enabled=true
                        permissions=[
                            "flag=entity-damage, source=#monster, target=#animal",
                            "flag=projectile-impact-entity, source=#monster, target=#animal"
                        ]
                    }
                    monster-player-damage {
                        contexts=[
                            "gd_claim_default=basic"
                        ]
                        default-value=true
                        description="Controls whether monsters can deal damage to players."
                        enabled=true
                        permissions=[
                            "flag=entity-damage, source=#monster, target=minecraft:player",
                            "flag=projectile-impact-entity, source=#monster, target=minecraft:player"
                        ]
                    }
                    monster-spawn {
                        contexts=[
                            "gd_claim_default=basic"
                        ]
                        default-value=true
                        description="Controls whether monsters, such as creepers and skeletons, can spawn."
                        enabled=true
                        permissions=[
                            "flag=entity-spawn, target=#monster"
                        ]
                    }
                    piston-use {
                        contexts=[
                            "gd_claim_default=basic"
                        ]
                        default-value=true
                        description="Controls whether pistons can be used."
                        enabled=true
                        permissions=[
                            "flag=block-break, source=minecraft:piston",
                            "flag=block-place, source=minecraft:piston"
                        ]
                    }
                    player-block-break {
                        contexts=[
                            "gd_claim_default=basic"
                        ]
                        default-value=false
                        description="Controls whether players can break blocks."
                        enabled=true
                        permissions=[
                            "flag=block-break, source=minecraft:player"
                        ]
                    }
                    player-block-interact {
                        contexts=[
                            "gd_claim_default=basic"
                        ]
                        default-value=false
                        description="Controls whether players can interact with blocks.\n&bNote&f: This does not include inventory blocks such as chests."
                        enabled=true
                        permissions=[
                            "flag=interact-block-secondary, source=minecraft:player"
                        ]
                    }
                    player-block-place {
                        contexts=[
                            "gd_claim_default=basic"
                        ]
                        default-value=false
                        description="Controls whether players can place blocks."
                        enabled=true
                        permissions=[
                            "flag=block-place, source=minecraft:player"
                        ]
                    }
                    player-damage {
                        contexts=[
                            "gd_claim_default=basic"
                        ]
                        default-value=true
                        description="Controls whether players can be damaged."
                        enabled=true
                        permissions=[
                            "flag=entity-damage, target=minecraft:player"
                        ]
                    }
                    player-enderpearl-interact {
                        contexts=[
                            "gd_claim_default=basic"
                        ]
                        default-value=true
                        description="Controls whether players can use an enderpearl."
                        enabled=true
                        permissions=[
                            "flag=interact-item-secondary, target=minecraft:enderpearl, source=minecraft:player"
                        ]
                    }
                    player-enter {
                        contexts=[
                            "gd_claim=claim"
                        ]
                        default-value=true
                        description="Controls whether a player can enter this claim."
                        enabled=true
                        permissions=[
                            "flag=enter-claim, source=minecraft:player"
                        ]
                    }
                    player-entity-interact {
                        contexts=[
                            "gd_claim_default=basic"
                        ]
                        default-value=true
                        description="Controls whether players can interact with entities.\n&bNote&f: This does not include chest access with entities such as horses."
                        enabled=true
                        permissions=[
                            "flag=interact-entity-secondary, source=minecraft:player"
                        ]
                    }
                    player-exit {
                        contexts=[
                            "gd_claim=claim"
                        ]
                        default-value=true
                        description="Controls whether a player can exit this claim."
                        enabled=true
                        permissions=[
                            "flag=exit-claim, source=minecraft:player"
                        ]
                    }
                    player-item-drop {
                        contexts=[
                            "gd_claim_default=basic"
                        ]
                        default-value=true
                        description="Controls whether players can drop items."
                        enabled=true
                        permissions=[
                            "flag=item-drop, source=minecraft:player"
                        ]
                    }
                    player-item-pickup {
                        contexts=[
                            "gd_claim_default=basic"
                        ]
                        default-value=true
                        description="Controls whether players can pickup items."
                        enabled=true
                        permissions=[
                            "flag=item-pickup, source=minecraft:player"
                        ]
                    }
                    player-portal-use {
                        contexts=[
                            "gd_claim_default=basic"
                        ]
                        default-value=true
                        description="Controls whether players can use portals."
                        enabled=true
                        permissions=[
                            "flag=interact-block-secondary, target=#portal, source=minecraft:player"
                        ]
                    }
                    player-teleport-from {
                        contexts=[
                            "gd_claim_default=basic"
                        ]
                        default-value=true
                        description="Controls whether players can teleport from this claim."
                        enabled=true
                        permissions=[
                            "flag=entity-teleport-from, target=minecraft:player"
                        ]
                    }
                    player-teleport-to {
                        contexts=[
                            "gd_claim_default=basic"
                        ]
                        default-value=true
                        description="Controls whether players can teleport to this claim."
                        enabled=true
                        permissions=[
                            "flag=entity-teleport-to, target=minecraft:player"
                        ]
                    }
                    tnt-block-explosion {
                        contexts=[
                            "gd_claim_default=basic"
                        ]
                        default-value=false
                        description="Controls whether tnt can explode blocks."
                        enabled=true
                        permissions=[
                            "flag=explosion-block, source=minecraft:tnt"
                        ]
                    }
                    tnt-entity-explosion {
                        contexts=[
                            "gd_claim_default=basic"
                        ]
                        default-value=false
                        description="Controls whether tnt can explode entities."
                        enabled=true
                        permissions=[
                            "flag=explosion-entity, source=minecraft:tnt"
                        ]
                    }
                    wither-block-break {
                        contexts=[
                            "gd_claim_default=basic"
                        ]
                        default-value=false
                        description="Controls whether withers can break blocks."
                        enabled=true
                        permissions=[
                            "flag=block-break, source=minecraft:wither"
                        ]
                    }
                    wither-entity-break {
                        contexts=[
                            "gd_claim_default=basic"
                        ]
                        default-value=false
                        description="Controls whether withers can damage entities."
                        enabled=true
                        permissions=[
                            "flag=entity-damage, source=minecraft:wither"
                        ]
                    }
                }
                # Whether flag definition group is enabled.
                enabled=true
                # The hover text to be displayed when hovering over group name in GUI.
                hover=""
                # The title text to be used for TAB display.
                title=""
            }
            user {
                # Set to true if this flag group is for admin use only.
                # Note: If admin group, the permission is 'griefdefender.admin.custom.flag.<groupname>
                # Note: If user group (admin set false), the permission is 'griefdefender.user.custom.flag.<groupname>
                admin-group=false
                definitions {
                    block-trampling {
                        contexts=[
                            "gd_claim_default=basic"
                        ]
                        default-value=false
                        description="Controls whether farmland and turtle eggs can be trampled."
                        enabled=true
                        permissions=[
                            "flag=collide-block, target=minecraft:turtle_egg, target=minecraft:farmland"
                        ]
                    }
                    chest-access {
                        contexts=[
                            "gd_claim_default=basic"
                        ]
                        default-value=false
                        description="Controls whether a player can access chest inventories."
                        enabled=true
                        permissions=[
                            "flag=interact-block-secondary, target=minecraft:chest, source=minecraft:player",
                            "flag=interact-inventory, target=minecraft:chest, source=minecraft:player"
                        ]
                    }
                    crop-growth {
                        contexts=[
                            "gd_claim_default=basic"
                        ]
                        default-value=false
                        description="Controls whether crops can grow."
                        enabled=true
                        permissions=[
                            "flag=block-grow, target=#crop"
                        ]
                    }
                    damage-animals {
                        contexts=[
                            "gd_claim_default=basic"
                        ]
                        default-value=false
                        description="Controls whether animals can be damaged."
                        enabled=true
                        permissions=[
                            "flag=entity-damage, target=#animal"
                        ]
                    }
                    enderman-grief {
                        contexts=[
                            "gd_claim_default=basic"
                        ]
                        default-value=false
                        description="Controls whether enderman can grief."
                        enabled=true
                        permissions=[
                            "flag=block-break, source=minecraft:enderman"
                        ]
                    }
                    fire-damage {
                        contexts=[
                            "gd_claim_default=basic"
                        ]
                        default-value=false
                        description="Controls whether fire can cause damage."
                        enabled=true
                        permissions=[
                            "flag=block-modify, source=minecraft:fire"
                        ]
                    }
                    grass-growth {
                        contexts=[
                            "gd_claim_default=basic"
                        ]
                        default-value=true
                        description="Controls whether grass can grow."
                        enabled=true
                        permissions=[
                            "flag=block-grow, target=minecraft:grass"
                        ]
                    }
                    ice-form {
                        contexts=[
                            "gd_claim_default=basic"
                        ]
                        default-value=true
                        description="Controls whether ice can form."
                        enabled=true
                        permissions=[
                            "flag=block-modify, target=minecraft:ice"
                        ]
                    }
                    ice-melt {
                        contexts=[
                            "gd_claim_default=basic"
                        ]
                        default-value=true
                        description="Controls whether ice can melt."
                        enabled=true
                        permissions=[
                            "flag=block-modify, target=minecraft:water, source=minecraft:ice"
                        ]
                    }
                    lava-flow {
                        contexts=[
                            "gd_claim_default=basic"
                        ]
                        default-value=false
                        description="Controls whether lava can flow."
                        enabled=true
                        permissions=[
                            "flag=liquid-flow, source=minecraft:lava, target=minecraft:air"
                        ]
                    }
                    leaf-decay {
                        contexts=[
                            "gd_claim_default=basic"
                        ]
                        default-value=true
                        description="Controls whether leaves can decay."
                        enabled=true
                        permissions=[
                            "flag=leaf-decay"
                        ]
                    }
                    lighter {
                        contexts=[
                            "gd_claim_default=basic"
                        ]
                        default-value=false
                        description="Controls whether a player can use flint and steel."
                        enabled=true
                        permissions=[
                            "flag=interact-item-secondary, target=minecraft:flint_and_steel"
                        ]
                    }
                    lightning {
                        contexts=[
                            "gd_claim_default=basic"
                        ]
                        default-value=false
                        description="Controls whether lightning can cause harm."
                        enabled=true
                        permissions=[
                            "flag=entity-damage, source=minecraft:lightning_bolt"
                        ]
                    }
                    mushroom-growth {
                        contexts=[
                            "gd_claim_default=basic"
                        ]
                        default-value=true
                        description="Controls whether mushrooms can grow."
                        enabled=true
                        permissions=[
                            "flag=block-grow, target=#mushroom"
                        ]
                    }
                    mycelium-spread {
                        contexts=[
                            "gd_claim_default=basic"
                        ]
                        default-value=true
                        description="Controls whether mycelium can spread."
                        enabled=true
                        permissions=[
                            "flag=block-spread, target=minecraft:mycelium"
                        ]
                    }
                    pvp {
                        contexts=[
                            "gd_claim_default=basic"
                        ]
                        default-value=true
                        description="Controls whether PvP combat is allowed."
                        enabled=true
                        permissions=[
                            "flag=entity-damage, source=minecraft:lava, target=minecraft:air"
                        ]
                    }
                    ride {
                        contexts=[
                            "gd_claim_default=basic"
                        ]
                        default-value=true
                        description="Controls whether vehicles(including animals) can be mounted."
                        enabled=true
                        permissions=[
                            "flag=entity-riding, target=#vehicle, source=minecraft:player",
                            "flag=interact-entity-secondary, target=#vehicle, source=minecraft:player"
                        ]
                    }
                    sleep {
                        contexts=[
                            "gd_claim_default=basic"
                        ]
                        default-value=true
                        description="Controls whether players can sleep in beds."
                        enabled=true
                        permissions=[
                            "flag=interact-block-secondary, target=minecraft:bed, source=minecraft:player",
                            "flag=interact-item-secondary, target=minecraft:bed, source=minecraft:player"
                        ]
                    }
                    snow-fall {
                        contexts=[
                            "gd_claim_default=basic"
                        ]
                        default-value=true
                        description="Controls whether snow can fall."
                        enabled=true
                        permissions=[
                            "flag=block-place, target=minecraft:snow"
                        ]
                    }
                    snow-melt {
                        contexts=[
                            "gd_claim_default=basic"
                        ]
                        default-value=true
                        description="Controls whether snow can melt."
                        enabled=true
                        permissions=[
                            "flag=block-break, target=minecraft:snow"
                        ]
                    }
                    snowman-trail {
                        contexts=[
                            "gd_claim_default=basic"
                        ]
                        default-value=true
                        description="Controls whether snowmen can create snow beneath them."
                        enabled=true
                        permissions=[
                            "flag=block-modify, source=minecraft:snowman"
                        ]
                    }
                    soil-dry {
                        contexts=[
                            "gd_claim_default=basic"
                        ]
                        default-value=true
                        description="Controls whether soil will dry."
                        enabled=true
                        permissions=[
                            "flag=block-modify, state=moisture:0"
                        ]
                    }
                    spawn-ambient {
                        contexts=[
                            "gd_claim_default=basic"
                        ]
                        default-value=true
                        description="Controls whether ambients, such as bats, can spawn."
                        enabled=true
                        permissions=[
                            "flag=entity-spawn, target=#ambient"
                        ]
                    }
                    spawn-animal {
                        contexts=[
                            "gd_claim_default=basic"
                        ]
                        default-value=true
                        description="Controls whether animals, such as cows and pigs, can spawn."
                        enabled=true
                        permissions=[
                            "flag=entity-spawn, target=#animal"
                        ]
                    }
                    spawn-aquatic {
                        contexts=[
                            "gd_claim_default=basic"
                        ]
                        default-value=true
                        description="Controls whether aquatics, such as squids and guardians, can spawn."
                        enabled=true
                        permissions=[
                            "flag=entity-spawn, target=#aquatic"
                        ]
                    }
                    vehicle-use {
                        contexts=[
                            "gd_claim_default=basic"
                        ]
                        default-value=false
                        description="Controls whether vehicles(boats, minecarts, etc.) can be placed, ridden and broken."
                        enabled=true
                        permissions=[
                            "flag=interact-block-secondary, used_item=#vehicle",
                            "flag=interact-item-secondary, target=#vehicle",
                            "flag=entity-damage, target=#vehicle",
                            "flag=entity-riding, target=#vehicle",
                            "flag=interact-entity-secondary, target=#vehicle"
                        ]
                    }
                    vine-growth {
                        contexts=[
                            "gd_claim_default=basic"
                        ]
                        default-value=true
                        description="Controls whether vines(and kelp) can grow."
                        enabled=true
                        permissions=[
                            "flag=block-grow, target=minecraft:vine"
                        ]
                    }
                    water-flow {
                        contexts=[
                            "gd_claim_default=basic"
                        ]
                        default-value=false
                        description="Controls whether water can flow."
                        enabled=true
                        permissions=[
                            "flag=liquid-flow, source=minecraft:water, target=minecraft:air"
                        ]
                    }
                }
                # Whether flag definition group is enabled.
                enabled=true
                # The hover text to be displayed when hovering over group name in GUI.
                hover=""
                # The title text to be used for TAB display.
                title=""
            }
        }
    }
}
```

</details>

Admins are free to fully customize the delivered flag definitions as they see fit. Read the config comments on how to create your own flag definitions.

The following permission controls access to each user flag `griefdefender.user.custom.flag.<group>.<flagname>`.
As an example, lets assume you want to deny user access to the `damage-animals` flag. You would enter the following in LuckPerms , `/lp group <groupname> set griefdefender.user.custom.flag.user.damage-animals false`

If you want to modify `USER` flag definitions in a claim that you do not own, you must have ignoreclaims permissions and enter `/ignoreclaims` before executing `/cf` command.

The ADMIN tab in GUI will list the delivered admin flag definitions which are designed to be a bit more user friendly for staff members that have control to modify server flags.


## User

As a user, if you enter the `/cf` command, you will see the following

![User GUI](https://i.imgur.com/phLGMou.png)

As shown above, all user flags start off as `undefined` which simply means the owner of claim you are standing in has not set any user flags.
Note: This does NOT mean the claim is not protected, it just means that GD will fallback to default flag permissions to determine if a specific action should be protected or not.

As a claim owner, if you want to test what non-trusted users experience in your claim, use the `/cfd` (claim flag debug) command which will toggle you as a non-trusted user for test purposes. When done testing, simply run `/cfd` again to disable it.