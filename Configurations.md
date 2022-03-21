DM:L Offers configs in the three different scopes of Minecraft. `Server, Common, and Client`

The configs have comments, and are essentially self explanatory.

## Server
`dragonmounts-server.toml`

To those unfamiliar, server configs are only found in the `serverconfigs` folder within your world folder. (There are mods out there to make these configs "global" but it is not my place to redirect you to those here.)

```toml
#Should Ender Dragon Eggs replenish on the exit portal after a respawned dragon is deafeated?
#Useful for multiplayer scenarios.
replenish_eggs = true
#Should dragon eggs generate in treasure chest loot tables?
#Useful for multiplayer scenarios and offering alternative ways to obtain eggs.
#Different types of egg breeds can be found in different chests (if configured.)
use_loot_tables = false
#Should Dragon Eggs adapt to their environments and change breeds?
update_habitats = true
#Number of times a dragon is able to breed.
#Range: > 0
breed_limit = 2
```

## Common
`dragonmounts-common.toml`
```toml
#Allow the vanilla ender egg to be interacted with? (Hatchable)
#Useful to help with mod compatability
allow_egg_override = true
```

## Client
`dragonmounts-client.toml`
```toml
#Should flight controls use the game camera (true) or vertical keybinds? (false)
camera_flight_controls = true
```

`camera_flight_controls` may deserve a bit more explaining, however: This options allows you to use the mouse to fly in the vertical direction you want, OR, if your not a fan of how the elytra is handled, you can use keybinds instead. To fly upwards, you can use your jump key, and to descend, DM:L introduces a keybind specifically for that. It can be found in your options, and defaults to `z`.