Configurations exists in two places.

- First, there is the server configuration. This defines, whats the general usage should be and is applied to any gamemode (that is allowed to use this addon).
- Secondly, there is the gamemode configuration. That allows more control, how the addon should be used for this gamemode.

## Priority
The priority goes from top to bottom. The top being the first, that get overriden.

- Addon-Server-Defaults
- Addon-Gamemode-Defaults
- Server-Configuration: `garrysmod/cfg/srms-config.json`
- Gamemode-Configuration: `garrysmod/gamemodes/<GAMEMODE>/cfg/srms-config.json`

## Values

- gamemodes
  * This defines, which gamemodes should be affected by this addon. This will not add the functionality at all, when the gamemode is not included. 
    Use `false` to allow all gamemodes.
    This is only usable in the server configuration. Otherwise, it has no effect.
  * Default: `false`

### Randomizer
- map_prefixes
  * This allows for custom gamemodes to add own prefixes or to add more prefixes to existing maps.
  * Example for TTT to add CS maps: `["ttt", "de"]`
- prevent_repeats
  * This ensures, that the map never repeats. This is implemented per random method.
  * Default: `true`
- random_method
  * This defines, how the maps are selected.
    - "simple": This does the bare minimum, when selecting a new map. It just picks a random map from the map pool. 
      This may not feel very random, despite it being the most random of them all.
  * Default: `"simple"`
* single_random_map
  + If set `true`, this will only perform the randomization once per loaded map, afterwards it will always use that.
  + Default: `false`

### Technical
- override_next_map
  - This will override the functions "game.GetMapNext" and "game.LoadNextMap" to add its functionality. This may simplify intergrations to some gamemodes, while the other may not expect the change.
  - Default: `false`
- force_map
  * This will check if the current map is in the map pool and if not, it will load a random map from the map pool according to the `random_method`.
  * Default: `false`
- log_verbosity
  * This defines how many logging events gets logged. This is a number, where the higher number means, it and everything below it gets logged.
    + 1: ERROR - Logs only errors
    + 2: WARNING - Logs errors and warnings
    + 3: INFO - Logs errors, warnings and various other logs
    + 4: DEBUG - Logs everything above and also verious info about the system.
  - Default: `2`

## Example Configuration
```json
{
  "log_verbosity": 1,
  "map_prefixes": ["ttt", "cs"]
}
```