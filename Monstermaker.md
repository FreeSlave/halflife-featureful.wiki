Monstermaker got many new parameters and capabilities in **Featureful SDK**.

### Bugfixes

* Flag `Start ON` is working now (was bugged in Half-Life).
* Dead monsters no longer block the spawn point.

### Warpball effects

A warpball is a visual teleportation effect often used in Half-Life series when the alien monster spawns. In Half-Life such effect usually was implemented as a combination of `env_sprite`, `env_beam` and a couple of `ambient_generic` entities. Featureful SDK aims at helping the mapper so it implements the `env_warpball` - a single entity that can produce all the needed effects. Then, it goes even further - providing a way to link the monstermaker to the warpball, so the effect will play automatically on each monster spawn.

1. Place an `env_warpball` entity somewhere.
2. Give it a name.
3. Put this name in the `Warpball template` parameter of the monstermaker.

The same warpball template can be reused among many monstermakers. So you can place one env_warpball that will be used, for example, by vortigaunts and bullsquids spawns. Then place another env_warpball, configure it to be smaller or a different color and use it with all monstermakers that spawn headcrabs and houndeyes.

It's also recommended to set `Delay before spawn` parameter to define the delay between the start of the warpball effect and the monster spawn. The player will have some time to react to the incoming portal before the actual monster appears. The numbers between 0.3 and 0.5 are good. While the delay is in effect the invisible hull is created to prevent other monsters and players from blocking the monster's spawn (note that other entities like doors and trains still can get in the way).

The `Warp at monster's...` allows to control the warpball effects position: at the center of the monster's body or at the monster's origin. The origin is usually at the monster's feet so it's better to leave it to be the center.

Note: technically you can also use `env_xenmaker` as a warpball template. But this entity was added only for compatibility with Sven Co-op. Always prefer using `env_warpball`.

### New flags

* [[images/svencoop.png]] `Auto size BBox` enables a more precise calculation of free area when checking if monster fits the area. This flag is ticked by default in fgd. Without this flag the monstermaker will use a rough calculation which often exaggerates the real size of the monster thus not allowing a monster to spawn even if they would have enough space to fit.
* [[images/svencoop.png]] `Cyclic backlog` - use together with `Cyclic`. Keep track of the number of monsters who could not spawn at the time of monstermaker's firing (e.g. if the spawn place was blocked). The monsters from backlog will spawn later.
* `No ground check` removes the check for unoccupied space under the monstermaker. Useful for spawning flying monsters or monsters that should fall. Without this flag the monstermaker will avoid spawning a monster if another monster is currently underneath.
* `Align to player` makes the spawned monster align towards the player. Use it together with `Max yaw deviation` parameter to randomize the angle a bit.

### Choosing the spawn point

By default monstermaker creates a monster using its own origin as a spawn point. The `Spawn position [LP]` parameter allows to set a different entity as a spawn point.

You can also randomize the spawn position:

1. Create multiple `info_target` entities
2. Give them the same name.
3. Set this name as `Spawn position [LP]` parameter prepending the name with `@` symbol (e.g. if you name info_targets *position*, set the parameter value to *@position*.

This is useful if monstermaker can spawn multiple monsters and you want them to appear in different places on each spawn.

### Configuring the spawning monster

Unlike original Half-Life, the monstermaker now can define custom health, body, skin, blood color, relationship class, gibs, model and other properties for the spawned monsters.

Even if monstermaker lacks some property specific for the monster, one can define it via custom keyvalues. In the editor toggle SmartEdit (like you do with multi_manager) and add keyvalues you want to forward to the monster prepending the key names with # symbol. This allows to set some parameters that can't be set via monstermaker otherwise (e.g. bodystate of `monster_barney`). Example:

```
#bodystate 1
```