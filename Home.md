# Modbase

**Modbase** (a working title) is a Half-Life SDK aimed at providing features the classic Half-Life mod might need. This includes entities from various mods and official addons, as well as additional entity parameters, bugfixes and new monsters' abilities and behavioral changes.

Most of the new features can be enabled or disabled. Go to [mod_features.h](https://github.com/FreeSlave/hlsdk-xash3d/blob/modbase/game_shared/mod_features.h) to select features you need.

Note that some entities and features may require additional files to be included in your mod distribution. These can be models, sounds, sprites, etc.

In case you enable new monsters or weapons don't forget to add their skill values to skill.cfg. Talking monsters will also require changes in sentences.txt. Weapons require events .sc files.

## Features from mods and addons

Throughout this wiki we use the following icons to mark if the entity, flag, parameter, cvar or some other feature is a part of compatibility layer with some mod or addon. Note that the presence of the marker does not guarantee the full compatibility in terms of entity or cvar behavior, yet it means that the marked feature works (almost) the same way.

* [[images/opfor.png]] - *Opposing Force* entity, parameter or cvar.
* [[images/bshift.png]] - *Blue Shift* compatible entity or flag.
* [[images/decay.png]] - Entities from *Decay* and PS2 version of Half-Life.
* [[images/svencoop.png]] - *Sven Co-op* compatible (or implemented in similar fashion) entity, parameter, cvar or feature.
* [[images/spirit.png]] - *Spirit of Half-Life* compatible flag, parameter or entity.

## Important note

This hlsdk version is **VGUI-less**, i.e. it does not require linking to vgui library and does not provide vgui viewports and panels. This is because this repo is based on https://github.com/FWGS/hlsdk-xash3d which is VGUI-less. If you want to bring back VGUI support, contribute to the original repo and changes will be merged into this one.
