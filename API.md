## Retrieve the API instance
### Platform independent
You can get an API instance with the following method:
```java
IPvPTimeAPI api = PvPTimeAPI.getAPI();
```
You can't use PvPTime as a soft dependency using this method.

### Bukkit

Bukkit uses `String` to as the world identifier.

```java
Plugin plugin = Bukkit.getServer().getPluginManager().getPlugin("PvPTime");

if(plugin != null && plugin instanceof PvPTimeBukkit) {
    IPvPTimeAPI<String> api = ((PvPTimeBukkit)plugin).getAPI();
    // Use the API
}
```

### Sponge

Sponge uses `ResourceKey` to as the world identifier.

Using the service manager:
```java
Optional<IPvPTimeAPI> api = Sponge.server().serviceProvider().provide(IPvPTimeAPI.class);

if(api.isPresent()) {
    IPvPTimeAPI<ResourceKey> pvptime = api.get();
    // Use the API
}
```

Getting directly from the plugin instance:
```java
Optional<PluginContainer> optional = Sponge.getPluginManager().getPlugin("pvptime");

if(optional.isPresent()) {
    Optional<?> plugin = optional.get().getInstance();
    if(plugin.isPresent() && plugin.get() instanceof PvPTimeSponge) {
        IPvPTimeAPI<ResourceKey> api = ((PvPTimeSponge)plugin.get()).getAPI();
        // Use the API
    }
}
```

### NeoForge

NeoForge uses `ResourceKey<Level>` to as the level identifier.

```java
Function<IPvPTimeAPI<ResourceKey<Level>>, Void> func = (api) -> {
    // Use the API
    return null;
};

InterModComms.sendTo("pvptime", "api", () -> func);
```