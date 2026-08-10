The configuration for each "platform" is in a different format, but they all have the same options.

### General
Options for the whole server
* `atLeastTwoPlayers` - Requires at least two players online to announce chat messages
* `onlyMultiplayer` - (Fabric/NeoForge/Forge only) Only announces in multiplayer servers (LAN and dedicated servers, but not single player)
* `enableWorldGuardIntegration` - (Bukkit only) Whether the WorldGuard integration is enabled
* `enableTownyIntegration` - (Bukkit only) Whether the Towny integration is enabled
* `enableFlagWarIntegration` - (Bukkit only) Whether the FlagWar integration is enabled
* `enableSiegeWarIntegration` - (Bukkit only) Whether the SiegeWar integration is enabled
* `enableRegionGuardIntegration` - (Sponge only) Whether the RegionGuard integration is enabled

### Default
Default world options. These options will be applied to every newly created worlds/dimensions.

See about the options in [World Options](#world-options)

### World Options
Every world/dimension has its own options set
* `enabled` - Whether PvP time will be enabled for this world
* `engineMode`
  * 1: Configurable total day time (Default)
  * 2: Automatic check (Works on any custom dimension, Fabric/NeoForge/Forge only)
  * -1: PvP always disabled
  * -2: PvP always enabled
* `totalDayTime` - The amount of time in ticks a day has (the vanilla overworld has 24000 ticks, only used for engine mode 1)
* `startTime` - The time in ticks which the PvP time will start (Defaults to 13000 ticks, engine mode 1 only)
* `endTime` - The time in ticks which the PvP time will end (Defaults to 500 ticks, engine mode 1 only)
* `startMessage` - The message that will be sent when the PvP is enabled
* `endMessage` - The message that will be sent when the PvP is disabled
* `startCmds` - The command list that will be executed when PvP is enabled
* `endCmds` - The command list that will be executed when PvP is disabled