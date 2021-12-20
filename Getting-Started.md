:warning: In this page, we will explain how to start using GriefDefender in your Bukkit/Sponge server step by step. :warning: 

## Getting Started

### Requirements

* [LuckPerms](https://luckperms.github.io/) permission plugin.  
> **NOTE: GD only supports LuckPerms v5.**

:warning: GD makes heavy use of LP's `default` group. Make sure your LP groups are inheriting the `default` group or GD will not function properly. LP also strongly recommends to never disable this group. See https://github.com/lucko/LuckPerms/wiki/Default-Groups#where-to-start :warning: 

##### Sponge
* An up-to-date [Sponge].

##### Bukkit
* An up-to-date [Paper] or [Spigot].

### Installation

:warning: If using `spark`, update to latest version at https://ci.lucko.me/job/spark/ :warning:   
:warning: Set `spawn-protection` to `0` in `server.properties` to allow GD to protect spawn. If this is not set properly, the server will block actions before GD has a chance to see it. :warning:   

Download the latest GriefDefender jar from spigot's plugin website. Be sure to choose your correct Minecraft version, and keep it always updated! After the download drop it into your server's plugins folder.

Now start your server once to generate all configuration files, to check if GriefDefender was loaded sucessfully you can check console for `[GriefDefender] Loaded successfully`. Next shut down your server and start configuring your server.

### Configuration

> **NOTE: There are also a few options that have to be set using your permission system, you can read more about those on the [Options wiki page](https://github.com/bloodmc/GriefDefender/wiki/Advanced-Options).**

All configuration files can be found in a folder called `GriefDefender` in your servers config or plugins directory.

```
config/
└── GriefDefender/
    ├── logs/
    ├── worlds/
    │   ├── minecraft/
    │   │   ├── normal/
    │   │   │   ├── world/
    │   │   │   │   ├── ClaimData/
    │   │   │   │   ├── SchematicData/
    │   │   │   │   └── world.conf
    │   │   │   └── dimension.conf
    │   │   └── other...
    │   └── 
    ├── flags.conf
    ├── global.conf
    └── options.conf
```

You can change a number of settings in the [config file](https://github.com/bloodmc/GriefDefender/wiki/Global-Config). The file has detailed annotations that should make it clear what each option does. There are three types of configs:

* Global
* Dimension
* World

Global configuration files can affect all of a server’s worlds and dimensions. This is the default level for configs.  
Dimension configuration files are used to affect a certain dimension or group of worlds. These types of configs will override the global config files. World configuration files are used to modify individual worlds only.   
World configs override dimension and global configs.

Claim data can be found inside the folder of the dimension the claim is in, e.g. all overworld world claims are saved inside 

`config/GriefDefender/worlds/minecraft/overworld/world/ClaimData` for Sponge  
`plugins/GriefDefender/worlds/minecraft/overworld/world/ClaimData` for Bukkit  

### Language

GD supports the following languages : `de_DE, en_US, es_ES, fr_FR, it_IT, pl_PL, ru_RU, tr_TR, zh_CN, zh_HK`

The default language is `en_US`.  
To change the lang, open `global.conf` and under `message` category change `locale="en_US"` to the language you want.  

### Storage

GD uses hocon file storage by default. This does not affect performance as all file data is loaded into memory at startup.  
If you want to switch to database storage, you can choose an available database option in `storage.conf` found within the plugins config folder.  

### Economy Mode
:warning: Before enabling economy mode, make sure to test on a TEST server to make sure all settings are working properly. :warning:

By default, GD allows players to accrue claim blocks to be used for claim creation.  
However, If you want all claims created to use economy directly instead of claim blocks then set `economy-mode` to `true` in `global.conf`.  
With `economy-mode` turned on, all claim creations will prompt players with a confirmation of claim cost. Once confirmed, the funds will be taken from the player account.  
If you want to bypass these confirmations, set the permission `griefdefender.user.claim.economy.create-confirm` to `false`.

After this setting is turned on, open up `options.conf` and configure the following options to a value greater than `0`
* `economy-block-cost`  
* `economy-sell-return` 

Note: If you want to use the `/buyclaimblocks` or  `/sellclaimblocks` commands then you MUST configure the above 2 options as well. These commands do not require `economy-mode` to be turned on.  
 
### Permissions

:warning: It is VERY IMPORTANT you follow https://github.com/bloodmc/GriefDefender/wiki/Permissions#important before proceeding. :warning:  
:warning: If you want to remove user permissions that do not apply to your server, it is HIGHLY recommended to keep `griefdefender.user.*` applied to them and simply deny the permissions you do not. If you remove `griefdefender.user.*` and attempt to apply all GD permissions manually, you will run into many issues.  

After install GriefDefender correctly, you need to give your players permission to claim land, they aren't given by default. The only permission needed for basic GD setup is `griefdefender.user.*`. For basic admin setup, give admins the permission `griefdefender.admin.*` and `griefdefender.user.*`. 

If you want more fine tuned permissions you can find all permissions [here](https://github.com/bloodmc/GriefDefender/wiki/Permissions) and for a list of all command permissions & their usage check [here](https://github.com/bloodmc/GriefDefender/wiki/Commands-Usage-&-Permissions). 

If you believe that commands might be a little longer or hard to memorize, consider creating custom alias. [Click here for more information](https://github.com/bloodmc/GriefDefender/wiki/Custom-Alias-Creation)

To apply the above permissions to a group in LuckPerms, run the following command

```
/lp group <group> permission set griefdefender.user.*
```

For `<group>` use your default group, use `default` if you don't have one.

Once GD is installed and running, see https://github.com/bloodmc/GriefDefender/wiki/Claim-Management to learn how to create a protection claim and manage it.

### Options
:warning: It is VERY IMPORTANT you follow https://github.com/bloodmc/GriefDefender/wiki/Options before proceeding. :warning:  
:warning: All persisted options(meta) set in LuckPerms will take priority over defaults in `options.conf` :warning:

If you want to configure settings such as how many initial blocks a player can start with, claim creation limits, etc.. then you should start out by adjusting GD's default options found in `options.conf`.  All default option settings are applied at server startup.  

[Paper]: https://papermc.io/downloads
[Spigot]: https://www.spigotmc.org/wiki/buildtools/
[Sponge]: https://www.spongepowered.org/downloads