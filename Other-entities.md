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
* New flag `No sound` to prevent playing an explosion sound.
* New flag `Activator is attacker` to send the entity's activator as an attacker when dealing damage (e.g. to make monsters angry at the activator).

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

#### func_ladder

* [[images/svencoop.png]] Can be turned off and on. New flag `Start Off`.

#### func_tank

* New parameter `Bullet count` to configure a limited number of bullets for tank.
* Controllable tanks now can be removed from the map without a risk of crashing the game if tank was removed during the player's usage.
* [[images/spirit.png]] New flag `Laser spot`.
* [[images/spirit.png]] New parameter `Behavior`.

#### func_tracktrain

* [[images/svencoop.png]] Custom move, start and brake sounds.
* New parameter `Sound radius` to configure platform sounds attenuation.

#### func_train

* [[images/spirit.png]] New parameter `Custom move sound`.
* [[images/spirit.png]] New parameter `Custom stop sound`.
* [[images/spirit.png]] New flag `Origin on paths`.
* [[images/spirit.png]] New flag `Initially On`.
* New parameter `Sound radius` to configure platform sounds attenuation.
* Fixed a bug when train did not stop playing its sound when stopped by trigger.
* [[images/svencoop.png]] New parameter `Obey Trigger Mode` to make train interpret the use-type when triggered.
* Move sound pitch can be configured.

#### func_wall

* [[images/svencoop.png]] New flag `Use angles` to make the `func_wall` use angles defined in the map source file for the entity. Note that the angle will be applied only in the game, you can't preview the result in the editor.

#### info_player_deathmatch

* [[images/svencoop.png]] Can be turned on and off.

#### monstermaker

* Flag `Start ON` is working now (was bugged in Half-Life).
* [[images/svencoop.png]] New flag `Cyclic backlog` for keeping track of the number of monsters who could not be spawned at the time of monstermaker's calling in order to spawn them later.
* [[images/svencoop.png]] New flag `Auto size BBox` for a more precise calculation of free area when checking if monster fits the area.
* New parameter `warpball` to set a warpball template (either `env_warpball` or `env_xenmaker` entity) in order to automatically play teleportation effects on monster spawn.
* Can set custom health, body, skin, blood color, relationship class, gibs and model for spawned monsters.
* New flag `No ground check`. The hack to remove the check for space under the monstermaker. Useful for spawning flying monsters or monsters that should fall.
* New parameter `Warp at monster's...` for better control of warpball effects position.
* New parameter `Position to place monster at` for a dynamic monster spawn position.
* New flag `Align to player` to make the spawned monster align towards the player.
* Dead monsters no longer block the spawn point (this needs more testing).
* New parameter `Spawn delay` to delay monster's spawning upon a monstermaker call. This allows the monstermaker to play its warpball effect before spawning a monster. While the delay is in effect the invisible hull is created to prevent other monsters and players from blocking the monster's spawn (note that other entities like doors and trains still can get in the way).

#### game_counter

* [[images/svencoop.png]] New flag `Fire if over limit`

#### momentary_rot_button

* Entity now respects its master value (in Half-Life it did not care).

#### multi_manager

* [[images/svencoop.png]] Configuring use-types using delay value suffixes: `#0` for Off, `#1` for On, `#2` for Kill. In addition to Sven Co-op like suffixes, the following are implemented as alternatives to digit suffixes: `#off`, `#on`, `#kill`.
* Two additional suffixes are `#forward` and `#reverse` used to forward or forward-reversed the use type the `multi_manager` was triggered with. Example: if `multi_manager` was triggered with `On` use type, all targets which have `#forward` suffix in the delay value will be triggered with `On`. All targets which have `#reverse` suffix in the delay will be triggered with `Off`.
* Same changes regarding the delay value suffixes are applied to `multi_trigger` and `multi_sequence` entities.
* [[images/spirit.png]] `Once only` flag to remove multi-manager after it fires all its targets.

#### scripted_sentence

* New parameter `Required state` to require a certain monster state for saying a sentence.
* New parameter `Follow action` to make a monster start or stop following upon saying a sentence.
* More options for `Sound Radius` parameter.
* New parameter `Target's Activator` allows to set activator to either script itself or the speaking monster when triggering the script target.
* `Speaker` can be `*locus` (`!activator`) for chained scripted sentences.
* `Require listener` flag to make sentence playable only if listener is present.

#### scripted_sequence

See [[Scripted Sequences|Scripted-Sequences]]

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
* [[images/svencoop.png]] New flag `Relative Teleport`.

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
* [[images/opfor.png]] env_blowercannon - shoots various projectiles (e.g. spores or shockbeams).
* [[images/opfor.png]] env_electrified_wire
* [[images/opfor.png]] env_rope - Opposing Force climbable rope.
* [[images/spirit.png]] env_decal - dynamically creates a decal.
* [[images/spirit.png]] env_dlight - creates a dynamic light.
* [[images/spirit.png]] [[images/cstrike.png]] env_fog
* [[images/spirit.png]] env_model
* env_modeltrain - similar to func_train, but always non-solid and represented by a single model instead of brushes.
* [[images/opfor.png]] env_spritetrain - similar to func_train, but always non-solid and represented by a single sprite instead of brushes.
* [[images/spirit.png]] env_shockwave - creates various wave effects (similar to houndeye's wave attack).
* env_soundmark - allows to insert a world sound or smell. Some monsters are aware of those.
* [[images/spirit.png]] env_state - a simpler alternative to multisource, can be used as a master to lock some entities.
* env_streak - generate streaks.
* [[images/bshift.png]] env_warpball - easy way to create a teleportation effect for monster spawns. Also can be set as a template effect for monstermaker.
* [[images/svencoop.png]] env_xenmaker - teleportation effect + optional monster spawn. Can be set as a template effect for monstermaker. This entity was added for compatibility with Sven Co-op. Prefer using env_warpball on your maps.
* func_breakable_effect - invisible non-solid brush entity that can be triggered to create the same effect as from breaking the func_breakable, i.e. sounds and gibs.
* func_illusionary_toggle - similar to func_wall_toggle, but non-solid.
* [[images/opfor.png]] info_displacer_earth_target - can be turned on and off.
* [[images/opfor.png]] info_displacer_xen_target - can be turned on and off.
* [[images/opfor.png]] info_pitworm_steam_lock
* [[images/spirit.png]] locus_beam - create a beam between two Locus Positions.
* [[images/spirit.png]] monster_target - a fake monster for other monsters to target as if it was their enemy.
* [[images/spirit.png]] motion_manager - allows to sync a motion of one entity with another.
* multi_trigger - alternative to multi_manager for which J.A.C.K. can show connections to its targets.
* multi_sequence - similar to multi_trigger, but delays are relative to the time the previous target is fired.
* [[images/opfor.png]] op4mortar
* [[images/opfor.png]] pitworm_gibshooter
* player_hasitem - check if player has a specified item (suit, flashlight or longjump).
* player_hasweapon - check if player has a specified weapon.
* [[images/svencoop.png]] squadmaker - just an alias for monstermaker, for compatibility with Sven Co-op.
* [[images/svencoop.png]] trigger_change_class - dynamically change the classification of the monster.
* [[images/spirit.png]] [[images/svencoop.png]] trigger_changevalue - change the arbitrary value of entity by key. Note that it may bring unexpected results. Don't use this entity unless you absolutely have to.
* [[images/spirit.png]] trigger_command - execute server command.
* trigger_configure_monster - configure monster's parameters during the game.
* [[images/svencoop.png]] trigger_entity_iterator (constant and multi-threaded modes are not implemented yet)
* [[images/opfor.png]] trigger_geneworm_hit
* [[images/svencoop.png]] trigger_hurt_remote - a point entity, alternative to the trigger_hurt that can deal damage to a specific target.
* trigger_killmonster - kill monster (possibly gibbing), playing random death animation.
* trigger_look - a brush entity used to trigger something when the player look at something while standing in the trigger area. Similar to the Source entity of the same name.
* [[images/spirit.png]] trigger_motion - sync a motion of one entity with another.
* [[images/opfor.png]] [[images/bshift.png]] trigger_playerfreeze - disable player movement and take away the weapon control.
* trigger_mp3audio - plays mp3 audio file from the mod directory.
* trigger_player_teleport - teleport player from its current position to destination point
* [[images/svencoop.png]] trigger_random - fire a random target out of the defined set of targets.
* [[images/svencoop.png]] trigger_random_time - an alias to trigger_random, for compatibility with Sven Co-op.
* [[images/svencoop.png]] trigger_random_unique - an alias to trigger_random, for compatibility with Sven Co-op.
* [[images/svencoop.png]] trigger_respawn - respawn player (in multiplayer).
* trigger_skill_test - fire a trigger depending on the current game difficulty.
* [[images/spirit.png]] trigger_sound
* [[images/spirit.png]] trigger_startpatrol - makes a monster to start patrolling on path of path_corners.
* trigger_timer - continuously fire the same target over random delays.
* [[images/opfor.png]] trigger_xen_return

## Note about ropes

Opposing Force ropes use many entities and this may cause bugs with attachments on the certain maps. If you want to avoid this you can increase the number of bits for `skin` field of `entity_state_t` in the delta.lst (just copy it from Half-Life to your mod directory and modify), from 9 to 12. The sample mod of Featureful SDK already provides a custom delta.lst, so you can take it from here.