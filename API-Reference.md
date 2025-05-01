# [SRMS_Configuration](https://github.com/Neintonine/gmod-simple-random-map-switcher/blob/master/lua/server/srms/configuration.lua)
Handles loading and managing the configuration
## [loadConfig](https://github.com/Neintonine/gmod-simple-random-map-switcher/blob/master/lua/server/srms/configuration.lua#L60)()
This method loads the configuration and stores it in the local variable `CONFIGURATION`.
## [get](https://github.com/Neintonine/gmod-simple-random-map-switcher/blob/master/lua/server/srms/configuration.lua#L76)(): table|nil
This returns the current configuration or nil, if the configuration was not loaded yet.
## [getValue](https://github.com/Neintonine/gmod-simple-random-map-switcher/blob/master/lua/server/srms/configuration.lua#L84)(key: string): mixed
This returns the value for the configuration under the parameter `key`.

---
# [SRMS_Logger](https://github.com/Neintonine/gmod-simple-random-map-switcher/blob/master/lua/server/srms/logger.lua)
This class defines methods to write stuff in the log.
## [SEVERITY](https://github.com/Neintonine/gmod-simple-random-map-switcher/blob/master/lua/server/srms/logger.lua#L2)
This object defines the different severities the logger can deal with. Please check the object for an up-to-date info
## [log](https://github.com/Neintonine/gmod-simple-random-map-switcher/blob/master/lua/server/srms/logger.lua#L35)(message, severity)
This method writes the `message` to the console, if the `log_verbosity` setting allows it. Additionally it prepends the severity to the `message`.
## [logTable](https://github.com/Neintonine/gmod-simple-random-map-switcher/blob/master/lua/server/srms/logger.lua#L50)(message: string, table: table, severity: int)
Similar to `SRMS_Logger.log`, but after writing the message, it uses `PrintTable` to write `table` to the console.

---
# [SRMS_MapLoader](https://github.com/Neintonine/gmod-simple-random-map-switcher/blob/master/lua/server/srms/map_loader.lua)
A class to make sure, the maps get loaded correctly.

## [GetNextMap](https://github.com/Neintonine/gmod-simple-random-map-switcher/blob/master/lua/server/srms/map_loader.lua#L5)():string
Chooses a map and returns the name. If `single_random_map` is enabled, it will choose a map once, then only return that map.

## [LoadNextMap](https://github.com/Neintonine/gmod-simple-random-map-switcher/blob/master/lua/server/srms/map_loader.lua#L14)()
Loads the last map chosen by `GetNextMap()`. If `GetNextMap()` was never previously executed, `LoadNextMap()` will execute it once.

## [ForgetNextMap](https://github.com/Neintonine/gmod-simple-random-map-switcher/blob/master/lua/server/srms/map_loader.lua#L14)()
Forces the class to forget the last map choosen by `GetNextMap()`

---
# [SRMS_MapPool](https://github.com/Neintonine/gmod-simple-random-map-switcher/blob/master/lua/server/srms/map_pool.lua)
This class handles the map pool, that is used for selecting a random map.

## [GetMaps](https://github.com/Neintonine/gmod-simple-random-map-switcher/blob/master/lua/server/srms/map_pool.lua#L38)(): table<int, string>
Loads the names for the maps. It caches the result, so if you request the maps twice it only grabs the names onces.

## [IsCurrentMapInPool](https://github.com/Neintonine/gmod-simple-random-map-switcher/blob/master/lua/server/srms/map_pool.lua#L73)(): bool
This returns `true`, if the current map is contained in the map pool. This is primarily used to ensure the map is in the pool.

---
# SRMS_RandomMethod (Interface)
This interface is used to select a new map.

## `getRandomMap(): string`
This should return a map name, that can be loaded using "changelevel".