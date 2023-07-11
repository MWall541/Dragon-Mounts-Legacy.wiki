DM:L Offers configs in the three different scopes of Minecraft. `Server, Common, and Client`

The configs have comments, and are essentially self explanatory.

## Server
`dragonmounts-server.toml`

To those unfamiliar, server configs are only found in the `serverconfigs` folder within your world folder. (Forge has a feature where you can make your configs “global” which applies them on every world. Simply place the desired configs in the `defaultconfigs` folder of your game instance.)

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