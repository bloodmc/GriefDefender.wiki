* Build the latest master GD API at https://github.com/GriefDefenderAPI
* Add jar as a `compileOnly` dependency.  (Do not include GD's API in your jar or any of its dependencies as it is provided by GriefDefender)
* Make sure to relocate the following if used via GD API
  *  `com.flowpowered` to `com.griefdefender.lib.flowpowered`  
  *  `net.kyori` to `com.griefdefender.lib.kyori`

See the official GD addon https://github.com/bloodmc/GDHooks to learn how to create a plugin for use with GD's API.