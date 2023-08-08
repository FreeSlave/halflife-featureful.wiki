Some features can be adjusted for the mod based on the Half-Life Featureful SDK without rebuilding the game libraries.

The list of featureful configuration files:

* [featureful_client.cfg](../blob/featureful/features/featureful_client.cfg) allows configuring client-side features, like HUD color, allowed client-side cvars and their default values.
* [featureful_server.cfg](../blob/featureful/features/featureful_server.cfg) allows configuring server-side features, related to different aspects of the game, like monsters and items.
* [featureful_monsters.cfg](../blob/featureful/features/featureful_monsters.cfg) is the list of enabled custom monsters (i.e. non-standard for the original Half-Life).
* [featureful_weapons.cfg](../blob/featureful/features/featureful_weapons.cfg) is the list of enabled custom weapons (i.e. non-standard for the original Half-Life).
* [featureful_exec.cfg](../blob/featureful/features/featureful_exec.cfg) is the config file that gets executed on game dll initialization.

These files must be placed in the **features/** subdirectory of your mod.

If you modify these files you must restart the game in order for these changes to take effect.

## File format

The format for **featureful_client.cfg** and **featureful_server.cfg** is basically the same.

The comments start with `//`. Features are defined as key-value pairs separated by spacebars. There're boolean, integer, color and floating-point paramaters.

Boolean parameters can take values `true`, `yes`, `1` and `false`, `no`, `0`.

Color parameters can be either the hexadecimal number (e.g. `0x00FFA000`) or RGB values separated by spacebars (e.g. `255 160 0`)

The format for **featureful_monsters.cfg** and **featureful_weapons.cfg** is a bit different. The comments start with `//` and non-empty lines specify which weapons and monsters should be enabled in the mod.

**featureful_exec.cfg**, unlike others, is a real configuration file, i.e. it will be executed as other .cfg files by the engine. Thus it has a different format compared to other featureful file.

## Distributing

The files should be put in the **features/** subdirectory of your mod directory.

If a feature config file doesn't exist the default parameters will be used in game.
If some feature in the config file is omitted or commented out, the default behavior will be used.

You must disable weapons unused in your mod. Otherwise if you mod is lacking the resources for these weapons there will be a precache error.

You also should disable unused monsters. Even if you don't use some non-standard monster on the mod maps, there can be some errors in console about missing cvars if skill cvars related to this monster are not present in skill.cfg.