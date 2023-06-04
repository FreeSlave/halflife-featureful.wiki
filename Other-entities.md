## Changes to Half-Life entities

### Common changes

* [[images/spirit.png]] Reaction of entity to its master's state can be reverted by adding `~` symbol at the start of the referred name.

### Changes to specific entities

#### ambient_generic

* [[images/spirit.png]] New parameters `Entity to play from` and `Channel to use for that entity`.

#### env_beverage

* [[images/svencoop.png]] `Health for pickup` parameter.
* [[images/svencoop.png]] Customizable can model.

#### env_explosion

* New parameter `Fireball Sprite` to configure the explosion sprite.
* New parameter `Custom sprite scale` to configure the explosion sprite scale.

#### env_funnel

* [[images/spirit.png]] [[images/svencoop.png]] `Repeatable` flag.
* [[images/spirit.png]] [[images/svencoop.png]] Custom particle sprite.

#### env_shooter

* New flag `Don't wait till land`, so the spawned gibs may start fading out before landing.

#### env_smoker

* `env_smoker` existed in Half-Life, but was an auxiliary entity, not intended for use by level-designers. Now it got proper implementation and additional parameters.

#### env_spark

* [[images/spirit.png]] New flag `Cyclic` for playing spark effect once on triggering.

#### env_sprite

* [[images/spirit.png]] env_sprite can be attached to entity (or an attachment point).
* [[images/svencoop.png]] `Once + Remove` flag to remove sprite after playing it once.

#### func_breakable

* [[images/svencoop.png]] Most of spawnobject values are compatible with those in Sven Co-op.
* [[images/svencoop.png]] New flag `Explosive Only` to make the breakable resistant to any non-explosive damage.
* New flag `Op4Mortar only` to make the breakable resistant to anything besides op4mortar shells.
* `Relative to attack` option is now working as intended (was buggy in Half-Life).
* `Not solid` flag to make breakable non-solid (can be destroyed only with trigger).

#### func_button, func_rot_button

* [[images/spirit.png]] New flag `Direct use only` to require a non-occluded view of entity in order to use it (superceded by a new parameter `Player use policy`)
* New parameter `Player use policy` to choose an algorithm of detecting if player can use a button.
* [[images/spirit.png]] New flag `Player Can't Use` to disallow player use (button still can be called via other entities)
* [[images/svencoop.png]] Custom sounds (including locked and unlocked sounds and sentences).
* func_rot_button is no sparking anymore if flag 64 is set. In Half-Life the conflicting flag from func_button was being applied unintentionally.
* New parameter `Use Type` to set the passed use type to a button's target (On or Off).

#### func_door

* [[images/spirit.png]] New parameter `Direct use only` to require a non-occluded view of entity in order to use it.
* [[images/spirit.png]] New flag `Force Touchable` allows to open named doors by touching.
* [[images/svencoop.png]] New parameter `Ignore Targetname` allows to open named doors by touching (same as the flag above, but in the parameter form).
* [[images/svencoop.png]] Custom Move and Stop sounds.
* [[images/svencoop.png]] Custom `Locked` and `Unlocked` sounds and sentences.
* New parameter `Sound radius` to configure door sounds attenuation.
* [[images/svencoop.png]] New parameters `Fire On Open Start`, `Fire On Close Start`, `Fire On Open End` and `Fire On Close End` and corresponding parameters to denote trigger states.
* [[images/svencoop.png]] New parameter `Obey Trigger Mode` to make doors interpret the use-type when triggered.

#### func_healthcharger and func_recharge

* Can be turned off and on by a trigger.
* [[images/svencoop.png]] New parameter `Custom Juice Amount`.
* [[images/svencoop.png]] New parameters `Custom Loop Sound`, `Custom Denied Sound` and `Custom Start Sound`.
* New parameter `Custom Recharge Sound`.
* [[images/svencoop.png]] New parameters `Trigger On Empty` and `Trigger On Recharged`.
* New parameter `Trigger On First Use`.

#### func_tank

* New parameter `Bullet count` to configure a limited number of bullets for tank.
* Controllable tanks now can be removed from the map without a risk of crashing the game if tank was removed during the player's usage.
* [[images/spirit.png]] New flag `Laser spot`.
* [[images/spirit.png]] New parameter `Behavior`.

#### func_tracktrain

* [[images/svencoop.png]] Custom move, start and brake sounds.

#### func_train

* [[images/spirit.png]] New parameter `Custom move sound`.
* [[images/spirit.png]] New parameter `Custom stop sound`.
* [[images/spirit.png]] New flag `Origin on paths`.
* [[images/spirit.png]] New flag `Initially On`.
* New parameter `Sound radius` to configure platform sounds attenuation.
* Fixed a bug when train did not stop playing its sound when stopped by trigger.
* [[images/svencoop.png]] New parameter `Obey Trigger Mode` to make train interpret the use-type when triggered.
* Move sound pitch can be configured.

#### info_player_deathmatch

* [[images/svencoop.png]] Can be turned on and off.

#### monstermaker

* Flag `Start ON` is working now (was bugged in Half-Life).
* [[images/svencoop.png]] New flag `Cyclic backlog` for keeping track of the number of monsters who could not be spawned at the time of monstermaker's calling in order to spawn them later.
* [[images/svencoop.png]] New flag `Auto size BBox` for a more precise calculation of free area when checking if monster fits the area.
* New parameter `warpball` to set a warpball template (either `env_warpball` or `enx_xenmaker` entity) in order to automatically play teleportation effects on monster spawn.
* Can set custom health, body, skin, blood color, relationship class, gibs and model for spawned monsters.
* New flag `No ground check`. The hack to remove the check for space under the monstermaker. Useful for spawning flying monsters or monsters that should fall.
* New parameter `Warp at monster's...` for better control of warpball effects position.
* New parameter `Position to place monster at` for a dynamic monster spawn position.
* New flag `Align to player` to make the spawned monster align towards the player.
* Dead monsters no longer block the spawn point (this needs more testing).
* New parameter `Spawn delay` to delay monster's spawning upon a monstermaker call. This allows the monstermaker to play its warpball effect before spawning a monster. While the delay is in effect the invisible hull is created to prevent other monsters and players from blocking the monster's spawn (note that other entities like doors and trains still can get in the way).

#### momentary_rot_button

* Entity now respects its master value (in Half-Life it did not care).

#### multi_manager

* [[images/svencoop.png]] Configuring use-types using delay value suffixes: `#0` for Off, `#1` for On, `#2` for Kill.
* [[images/spirit.png]] `Once only` flag to remove multi-manager after it fires all its targets.

#### scripted_sentence

* New parameter `Required state` to require a certain monster state for saying a sentence.
* New parameter `Follow action` to make a monster start or stop following upon saying a sentence.
* More options for `Sound Radius` parameter.
* New parameter `Target's Activator` allows to set activator to either script itself or the speaking monster when triggering the script target.
* `Speaker` can be `*locus` for chained scripted sentences.
* `Require listener` flag to make sentence playable only if listener is present.

#### scripted_sequence

* Game doesn't crash anymore if `scripted_sequence` is deleted while script is played.
* New parameter `Fire on Animation start` allows to sync animation start and firing a trigger (useful for retina scanner animations).
* [[images/opfor.png]] New flag `Continuous animation` for smooth transition between animations that are meant to play one after another.
* New flag `Apply new angles`. If animation turns monster, set new angles after sequence finished (example: houndeye's jumpwindow animation).
* New parameter `Target's Activator` allows to set activator to either script itself or the possessed monster when triggering a script target at the end of sequence or at the animation start.
* `Target Monster` can be `*locus` for chained scripted sequences.
* [[images/spirit.png]] New parameter `Turn Target` to make monster face the specified target instead of a script entity.
* [[images/spirit.png]] New parameter `Turn mode` to make monster turn to script entity position instead of aligning with its facing.
* [[images/spirit.png]] New parameter `Move Target` to make monster to walk/run/teleport to the location of the specified entity instead of a script entity.
* [[images/svencoop.png]] New parameter `Move to radius` to make monster stop moving when they approach the provided distance to script entity.
* [[images/spirit.png]] New parameter `Priority` to allow script to possess the monster even if they're currently playing another script.
* New option for `Move to position` - `Teleport`. Unlike `Instantaneous` it does not require scripted sequence to be called twice in order for monster to proceed playing animation.
* New parameter `Required follower state` - depending on this the script will start only when the target monster starts or stops following the player.
* New flag `Auto-Search` to make the `scripted_sequence` to act as if doesn't have a name. This allows to remove the script from the map while in-game with some other entity's `KillTarget` while preserving the behavior of the unnamed script.
* New flag `Force idle looping` for force idle animation looping even if it doesn't have a loop flag.
* New flag `Try once`. By default once triggered the script will continue to search for the target monster if it could not find one instantly. This flag prevents such behavior making `scripted_sequence` do the search only once per firing. If it could not find the appropriate monster, nothing happens.
* [[images/spirit.png]] New parameter `Repeat action X more times` to repeat an animation multiple times.
* New flag `Don't reset head turn`. When monster is talking to someone else, the monster turns its head to the listener. By default playing `scripted_sequence` on such monster resets the head turn. Use this flag to avoid this behavior.
* New parameter `Interruption policy`. The alternative to the `No Interruptions` flag. This can be set to `By Death Only` which would allow to make the script uninterruptable unless the monster dies during the script.
* New parameter `Search policy`. By default `scripted_sequence` is searching a monster by targetname and then by classname (using the name provided in `Target Monster`). This is usually redundant and can be unwanted. This parameter allows to set whether you want the script to search the monster by targetname only or by classname only.
* New parameter `Apply search radius`. By default search radius is taken into account only when searching for a monster by a classname. This parameter allows to apply the same behavior when searching the monster by the targetname.
* New flag `Remove on interruption`. This flag is useful in scripts with idle animation to ensure that the script won't be triggered again if it was interrupted by damage dealt to the possessed monster.

#### trigger_camera

* The camera view is getting restored on save/restore.

#### trigger_multiple, trigger_once

* [[images/spirit.png]] [[images/svencoop.png]] New flag `Everything else` to accept anything else besides players, monsters and pushables as activator on touching.
* [[images/spirit.png]] New parameter `Triggered only by entity` to filter touchers by targetname or classname.

#### trigger_push

* [[images/svencoop.png]] New flag `No clients`.
* [[images/svencoop.png]] New flag `No monsters`.

#### trigger_relay

* [[images/svencoop.png]] New flag `Forward activator` flag to pass the original activator when triggering targets.

#### trigger_teleport

* [[images/svencoop.png]] New parameter `Start Inactive` to make teleport inactive until it's triggered by name.
* [[images/svencoop.png]] New flags `Keep angles` and `Keep velocity` to keep player's angles and velocity upong teleporting.

#### xen_spore, xen_plantlight, xen_hair, xen_tree

* [[images/svencoop.png]] New flag `Drop to Floor`.
* [[images/svencoop.png]] New flag `Non Solid`.

## New entities

* ambient_random - like ambient_generic, but plays a random sound from the set.
* [[images/spirit.png]] calc_position
* [[images/spirit.png]] calc_ratio
* [[images/spirit.png]] calc_subvelocity
* [[images/spirit.png]] calc_velocity_path
* [[images/spirit.png]] calc_velocity_polar
* [[images/opfor.png]] env_blowercannon
* [[images/opfor.png]] env_electrified_wire
* [[images/opfor.png]] env_rope
* [[images/spirit.png]] env_decal
* [[images/spirit.png]] env_dlight
* [[images/spirit.png]] [[images/cstrike.png]] env_fog
* [[images/spirit.png]] env_model
* env_modeltrain - like env_spritetrain, but with animated model and configurable movement sound.
* [[images/opfor.png]] env_spritetrain
* [[images/spirit.png]] env_shockwave
* env_soundmark - allows to insert a world sound or smell. Some monsters are aware of those.
* [[images/spirit.png]] env_state
* env_streak - generate streaks.
* [[images/bshift.png]] env_warpball - easy way to create a teleportation effect for monster spawns. Also can be set as a template for monstermaker (similarly to env_xenmaker)
* [[images/svencoop.png]] env_xenmaker
* [[images/opfor.png]] info_displacer_earth_target - can be turned on and off.
* [[images/opfor.png]] info_displacer_xen_target - can be turned on and off.
* [[images/opfor.png]] info_pitworm_steam_lock
* [[images/spirit.png]] locus_beam
* [[images/spirit.png]] monster_target
* [[images/spirit.png]] motion_manager
* multi_trigger - alternative to multi_manager for which J.A.C.K. can show connections to its targets.
* [[images/opfor.png]] op4mortar
* [[images/opfor.png]] pitworm_gibshooter
* [[images/svencoop.png]] squadmaker
* [[images/svencoop.png]] trigger_change_class
* [[images/spirit.png]] [[images/svencoop.png]] trigger_changevalue
* [[images/spirit.png]] trigger_command
* trigger_configure_monster - configure monster's parameters during the game.
* [[images/svencoop.png]] trigger_entity_iterator (constant and multi-threaded modes are not implemented yet)
* [[images/opfor.png]] trigger_geneworm_hit
* [[images/svencoop.png]] trigger_hurt_remote
* trigger_killmonster - kill monster (possibly gibbing), playing random death animation.
* trigger_look - a brush entity used to trigger something when the player look at something while standing in the trigger area. Similar to the Source entity of the same name.
* [[images/spirit.png]] trigger_motion
* [[images/opfor.png]] [[images/bshift.png]] trigger_playerfreeze
* trigger_mp3audio - plays mp3 audio file from the mod directory.
* trigger_player_teleport - teleport player from its current position to destination point
* [[images/svencoop.png]] trigger_random
* [[images/svencoop.png]] trigger_random_time
* [[images/svencoop.png]] trigger_random_unique
* [[images/svencoop.png]] trigger_respawn
* [[images/spirit.png]] trigger_sound
* [[images/spirit.png]] trigger_startpatrol
* trigger_timer - continuously fire the same target over random delays.
* [[images/opfor.png]] trigger_xen_return

## Note about ropes

Opposing Force ropes use many entities and this may cause bugs with attachments on the certain maps. If you want to avoid this you can increase the number of bits for `skin` field of `entity_state_t` in the delta.lst (just copy it from Half-Life to your mod directory and modify), from 9 to 12.