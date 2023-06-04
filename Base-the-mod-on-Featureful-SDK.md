So, you want to port your mod or create a new one using Featureful SDK.

### Download the mod sample

This is optional, but might be helpful for a quick start. You can grab the archive with the mod sample from the [Releases](https://github.com/FreeSlave/halflife-featureful/releases). 

### Install game libraries

Note that the latest release may not include the latest version of Featureful SDK game libraries and fgd. Github [Actions](https://github.com/FreeSlave/halflife-featureful) provide the latest artifacts (auto-builds) of game libraries for Windows and Linux.

You can also grab SDK source code and build game libraries yourself. The process is described in the [README](../blob/featureful/README.md) of this repository.

Whatever method you choose to get game libraries, you should copy `hl.dll` to the `dlls/` directory of your mod and `client.dll` to the `cl_dlls` directory of your mod. Then adjust the `liblist.gam` of your mod if needed. It should point to "dlls\hl.dll" as gamedll. You can rename the server library if you want.

`liblist.gam` example:
```
game "My Mod"
startmap "c0a0"
trainmap "t0a0"
sp_entity "info_player_start"
mp_entity "info_player_deathmatch"
gamedll "dlls\hl.dll"
gamedll_linux "dlls/hl.so"
secure "0"
```

### Feature configuration

The main point of Featureful SDK is being configurable via a set of configuration files. If you downloaded the repository from github, you can take sample configuration files from the [features](../tree/featureful/features) directory. The configuration files are also included in the release in the mod sample directory.

Read the [[Feature-configuration]] wiki page about the files format.

### Enabling custom weapons

Decide which of the available [[new weapons|Weapons#new-weapons]] you want to include in your mod. Based on that you should put all required resources to your mod either from the mod sample or other sources (e.g. from gearbox/ folder of Opposing Force). The resources vary depending on the weapon and usually include:

* Models (`v_`, `p_` and `w_`)
* HUD sprites and .txt file describing the weapon hud (e.g. weapon_eagle.txt)
* Projectile sprites and models (for some weapons, e.g. shock rifle, spore launcher)
* Sounds
* `events/*.sc` file (the Grapple doesn't need `.sc` file)
* Additional [[skill cvars|Cvars-and-commands#weapons-cvars]] in skill.cfg.

Open `featureful_weapons.cfg` in your mod directory and configure the list of enabled weapons. The list of all available weapons:
```
pipewrench
knife
medkit
grapple
eagle
m249
displacer
sniperrifle
sporelauncher
shockrifle
penguin
uzi
```

### Enabling custom monsters

Decide which of available non-standard Half-Life [[monsters|Monsters#monsters-by-faction]] you want to be use in the mod. Monsters need new resources to be included in the mod directory.

* Models (the monster's model itself; sometimes gibs and projectiles)
* Sounds
* Sprites (visual effects related to the monster)
* Additional [[skill cvars|Cvars-and-commands#monster-cvars]] in skill.cfg
* Some monsters need additional entries in the `sound/sentences.txt`. E.g. Otis needs sentences with `OT_`prefix.

Open `featureful_monsters.cfg` in your mod directory and configure the list of enabled monsters. The list of all available monsters:
```
cleansuit_scientist
rosenberg
keller
otis
barniel
kate

babygarg

gonome
zombie_barney
zombie_soldier

human_grunt_ally
human_grunt_medic
human_grunt_torch

hwgrunt

male_assassin
blkop_apache
blkop_osprey

robogrunt

pitdrone
shocktrooper
shockroach
voltigore
babyvoltigore
pitworm
geneworm

drillsergeant
recruit
```

`featureful_monsters.cfg` defines the list of enabled monsters. To configure the aspects of monster behavior, edit the `featureful_server.cfg`.

## Configuring server-side features

You can edit some server-side features via `featureful_server.cfg`. The file provided in the repo or mod sample directory contains comments describing the features, so we don't go into detail on each feature here.

There's also a `featureful_exec.cfg` file which is getting executed by the engine and needs to be in the regular `.cfg` format (like server.cfg or skill.cfg). In this file you can set some cvars to values specific for your mod for features that are currently implemented as cvars only (e.g. `pushablemode` cvar).

## Configuring client-side features

You can edit some client-side features via `featureful_client.cfg`. The file provided in the repo or mod sample directory contains comments describing the features, so we don't go into detail on each feature here.
