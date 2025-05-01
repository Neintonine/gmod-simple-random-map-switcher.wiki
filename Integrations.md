The add-on adds an object called "SRMS_MapLoader", which can be used to choose and load a random map, based on the configuration given.

## Existing Gamemode-Integrations
- TTT
- Sandbox

## Adding new integrations

### The easy method
First the question is, does the gamemode already have a system to change maps and if so, does it use the `game.GetMapNext()` and `game.LoadNextMap()` functions? If so, you can save yourself a lot of work, by just set the parameter `override_next_map` to `true` in your server configuration or in the gamemode configuration.

### The other method
If not, then sadly you need to figure out, when to change the map. 

If the gamemode already has a system to change maps, maybe it fires some event, you can use. If not, you need to find your own way to decided when to change the map.

When you do, you can use the `SRMS_MapLoader.GetNextMap()` function to get the name for the next map (to f.E. show to players) and then use `SRMS_MapLoader.LoadNextMap()` to load that map. Its internally ensured, that the last map returned by `SRMS_MapLoader.GetNextMap()` gets used by `SRMS_MapLoader.LoadNextMap()`.

### Share your integrations
You got a gamemode, that doesn't have a integration build in and found a way to add one and want to share it? Fantastic! 

Either open a pull request to add it into the repo or open an issue, if you don't feel like integrating it yourself.

If your integration is larger, so you need/want it to be a seperate workshop-item feel free to open a issue, so we can update the list of supported gamemodes.