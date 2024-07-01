Featureful SDK borrows the locus concept from Spirit of Half-Life.

* Each entity has three values associated with them: `Position`, `Velocity` (direction) and `Ratio`, the first two being vectors, and the third being a scalar.
* The `Position` is the origin for the most entities.
* The `Velocity` is the velocity for the most entities.
* The `Ratio` is 0 for the most entities, but there're [[some exceptions|Math#Calc Ratio]].
* Some entity parameters allow to make the entity behavior depend on the Position, Velocity or Ratio of another entity. These parameters are usually marked with `[LP]`, `[LV]` and `[LR]` suffixes for *Locus Position*, *Locus Velocity* and *Locus Ratio* respectively.
* Example: `env_explosion` has the `Initial position (blank = here) [LP]` parameter. Set the targetname of another entity to change where the explosion will take place. E.g. you can set the name of the monster and explosion will appear at their origin when `env_explosion` is triggered.
* Special names `*locus` and `!activator` allow to refer to the trigger activator. In most cases it's a player but it's not always so. This allows to use the activator as a position to play some effect. E.g. if you set the `Position (blank = here) [LP]` of `env_shockwave` to the `!activator` the effect will be played at the origin of the activator.
* The name `*locus` is from Spirit of Half-Life. The name `!activator` is from Sven Co-op and Source. In Featureful SDK they are synonyms.
* Instead of names the literal values are accepted as well. For Position and Velocity it must be 3 numbers separated by spaces, e.g. `0 0 0`. For Ratio it's a single number value.
* Sometimes you want to calculate position or velocity in a specific way, e.g. add some shift to the origin or multiply the velocity by scalar. That's where the `calc_` entities come in handy. They calculate their Position, Velocity and Ratio values depending on Position, Velocity and Ratio of other entities.
* E.g. `calc_position` takes the `Position` value of another entity and adds a distance to calculate a shifted position. In turn other entity can set the name of the `calc_position` entity as value for one of its `[LP]` parameters.
* You can find some Spirit of Half-Life tutorials related to the locus system online. For the most part they will be applicable to Featureful SDK as well.
