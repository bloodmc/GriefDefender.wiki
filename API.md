* Build the latest master GD API at https://github.com/bloodmc/GriefDefenderAPI
* Add jar as a `compileOnly` dependency.  (Do not include GD's API in your jar or any of its dependencies as it is provided by GriefDefender)
* Make sure to relocate the following if used via GD API
  *  `com.flowpowered` to `com.griefdefender.lib.flowpowered`  
  *  `net.kyori.event` to `com.griefdefender.lib.kyori.event`  
Note: If you make use of any API methods that accepts a kyori component as parameter then you will need to relocate adventure too. However the above relocations are the least invasive.  

Note: Latest API snapshots can be found on maven repo https://repo.glaremasters.me/#browse/browse:bloodshot:com%2Fgriefdefender%2Fapi%2F2.0.0-SNAPSHOT  
Note: Maven repo for plugins is `https://repo.glaremasters.me/repository/bloodshot`  
See https://github.com/bloodmc/RealEstate/blob/master/pom.xml#L134-L139 for example

## Plugin Examples using GD's API  

* [GDHooks](https://github.com/bloodmc/GDHooks)
* [RealEstate](https://github.com/bloodmc/RealEstate)