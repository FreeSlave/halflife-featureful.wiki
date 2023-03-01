# Half-Life Featureful SDK

**Half-Life Featureful** aims at providing features the classic Half-Life mod might need. This includes entities from various mods and official addons, as well as additional entity parameters, bugfixes and new monsters' abilities and behavioral changes.

Note that some entities and features may require additional files to be included in your mod distribution. These can be models, sounds, sprites, etc.

In case you enable new monsters or weapons don't forget to add their skill values to skill.cfg. Talking monsters will also require changes in sentences.txt. Weapons require events .sc files.

## Feature overview

* All Opposing Force [[monsters|Monsters]] and [[weapons|Weapons]] are implemented, as well as other opfor-specific entities (excluding CTF-related).
* Some of Spirit of Half-Life features merged into the codebase, e.g. the locus system.
* Improved Node graph building (e.g. now nodes can connect through doors).
* Modeled health and HEV chargers and eye scanner from PS2 version of Half-Life are implemented.
* Introduced many new entities and additional parameters for standard Half-Life entities that allow for the easier logic setup on levels. Timers, trigger randomizers. Useful properties for **monstermaker**, **scripted_sequence** and **scripted_sentence**. Precise configuration of some behavior aspects of monsters.
* Improvements to [[monsters|Monsters]]' AI and new abilities for standard monsters.
* A lot of features and behavior aspects can be adjusted specifically for your mod via the [[Feature configuration]] files without rebuilding the game libraries.
* Crossplatform. Support for GoldSource and Xash3D-FWGS. VGUI and VGUI-less builds. SDK potentially may work on mobile platforms, but it needs to be tested.

## Features from mods and addons

Throughout this documentation we use the following icons to mark if the entity, flag, parameter, cvar or some other feature is a part of compatibility layer with some mod or addon. Note that the presence of the marker does not guarantee the full compatibility in terms of entity or cvar behavior, yet it means that the marked feature works (almost) the same way.

* [[images/opfor.png]] - *Opposing Force* entity, parameter or cvar.
* [[images/bshift.png]] - *Blue Shift* compatible entity or flag.
* [[images/decay.png]] - Entities from *Decay* and PS2 version of Half-Life.
* [[images/svencoop.png]] - *Sven Co-op* compatible (or implemented in similar fashion) entity, parameter, cvar or feature.
* [[images/spirit.png]] - *Spirit of Half-Life* compatible flag, parameter or entity.
* [[images/cstrike.png]] - entity, cvar or feature from *Counter Strike*.

Read [[Compatibility]] for more detailed overwiew.