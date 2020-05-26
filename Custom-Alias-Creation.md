## User-Friendly Commands

One of the multiple uses that you can implement in your server is creating alias commands that will enhance the ability and improve the use of these advanced options, making them more accesible for everyone with shorter commands.

For this, you may need to install an alias plugin like CustomCommands, or the commands.yml inside of the server folder. 

Here is one example of using the brand new fly-speed option. This example was developed using CMI alias system built-in, but as mentioned before, you can use any.

```
 CustomAlias:
  fspeed:
    Cmds:
    - asConsole! lp user [playerName] meta set griefdefender.player-fly-speed $1
    - asConsole! cmi msg [playerName] !&aFlight Speed set to &6$1
    - asConsole! cmi msg [playerName] !&aTo make it effective, please join and leave a claim.
    Perm: true
```

You could basically make anything from GriefDefender shortened with custom alias.