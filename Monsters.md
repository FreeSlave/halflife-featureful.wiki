# Monsters

This page describes new implemented monsters and new features of original monsters (comparing to Half-Life).

## New common features

* Health, relationship class, blood color, monster model and its gibs model can be customized in map editor.
* New flag `Don't Drop Gun` to disable weapon and item dropping upon death (applicable to monsters who drop a gun).
* New flag `Non-solid corpse` that makes monster's model non-solid upon dying (useful if you want to prevent blocking doors or pushables by dead bodies).

## New talkmonster features

Talkmonsters are monsters who talk to each other and a player and can follow the player upon using. This includes allies from Half-Life and Opposing Force.

* New parameter `Suspicious` to make a monster pre-provoked towards the player.
* New parameter `Refusal Sentence` to substitute the default decline following sentence (when player uses a pre-disaster monster)
* New parameter `Tolerance level` to configure how easily monster gets provoked by player hits.
* New flag `Don't greet player` that prevents a monster saying hello to the player.

## Monsters by faction

* [Black Mesa Personnel](#black-mesa-personnel)
* [Xen creatures](#xen-creatures)
* [HECU Military](#hecu-military)

### Black Mesa Personnel

#### Scientist (monster_scientist)

* Can heal allies, e.g. security guards or other scientists (originally scientists healed only players).
* Healing now plays a medshot sound.
* New flag `Don't stop following` used to prevent a scientist from stopping following a player if he could not find a path to the player at some point.
* New skill value **sk_scientist_heal_time** allows to configure a delay before scientist can heal again.

#### Security guard (monster_barney)

* New parameter 'Gun state' allowing to spawn a security guard with gun drawn.
* Checks for friendly fire when shooting.

#### Cleansuit scientist (monster_cleansuit_scientist)

Behaves the same way as scientist, but can't heal allies.

#### Otis (monster_otis)

Security guard equipped with desert eagle. Has the same behavioral changes as a regular security guard.

### Xen creatures

#### Barnacle (monster_barnacle)

#### Bullsquid (monster_bullchicken)

* Can spit an alternative projectile - the slow poisonous ball. This feature can be disabled in compile-time.

#### Houndeye (monster_houndeye)

* Squad leader can play `leaderlook` animation (a feature missing in Half-Life).
* Shut their eyes when sleeping.

### HECU military

#### Human grunt (monster_human_grunt)

* When checks for friendly fire takes into account all allies not only those who are in the same squad as him.

#### Apache helicopter (monster_apache)

* New parameter `Rotor volume` to configure rotor volume.

#### Osprey (monster_osprey)

* New parameter `Rotor volume` to configure rotor volume.
* New parameter `Grunt Type` to allow deploying Opposing Force grunts instead of Half-Life ones.

#### Opfor human grunt (monster_human_grunt_ally)![This entity is part of Opposing Force compatibility layer](images/opfor.png)![This entity is part of Sven Co-op compatibility layer](images/svencoop.png)

#### Engineer (monster_human_torch_ally)

#### Medic grunt (monster_human_medic_ally)