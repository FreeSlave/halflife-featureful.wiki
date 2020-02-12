This page provides an overview on compatibility of this SDK with existing mods and addons.

### [[images/opfor.png]] Opposing Force

This SDK implements all singleplayer Opposing Force features and can be compiled in Opposing Force support mode.

* All Opposing Force monsters, weapons and singleplayer entities are implemented.
* Opfor nightvision is implemented.
* The Opposing Force campaign is fully playable.
* Third-party mods may experience some quirks when running on this SDK due to small differences in entity implementations.
* CTF support is **not** implemented.
* Client and server are **not** interchangable with ones from Opposing Force.

### [[images/bshift.png]] Blue Shift

Blue Shift is fully playable. However if you want to run Blue Shift maps in your mod you need to convert them to regular bsp format with **BShiftBSPConverter**.

### [[images/spirit.png]] Spirit of Half-Life

The full compatibility is not planned. We mainly aim at support of Spirit 1.2, but some minor features from later versions are included. So far the state of compatibility looks like this:

* Move-with is **NOT** implemented (it's being worked on though)
* Locus system is implemented and some entities support it (check fgd).
* Some entities and parameters are implemented. Look at Spirit markers on [Other entities](Other-entities) and other pages.

### [[images/svencoop.png]] Sven Co-op

This SDK implements a decent layer of compatibility with Sven Co-op 3.0, specifically:

* Most (but not all) of [entities](Other-entities) are implemented, including [monsters](Monsters) and [weapons](Weapons).
* Some [cvars](Cvars) are added.
* Reading map .cfg files is implemented, but some things must be adjusted for Sven Co-op.

Sven Co-op 3.0 features that are missing:

* Model replacements for weapons.
* Support for map-specific skill configs.
* weapon_uzi_akimbo and weapon_minigun.
