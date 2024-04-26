This page describes various HUD features added in Half-Life Featureful SDK.

### HUD scaling

HUD scales depending on the `hud_scale` cvar. The value 1 means default rendering (no rescaling). The value 0 means autoscaling - the effective scaling will be chosen depending on the screen resolution. 

Notes:

* Rescaling is not available in Software Mode.
* Xash3D has its own engine-side `hud_scale` cvar. If the engine provides its own cvar, the game library doesn't create one and relies on the default sprite rendering.
* HUD scaling is not the same as high resolution HUD added in Half-Life anniversary update. Support for larger HUD sprite resolutions will be added to the codebase later.

### [[images/opfor.png]] [[images/cstrike.png]] Night vision

Night vision goggles can be enabled instead of standard flashlight. Comes in 2 variants:

* Classic Opposing Force night vision.
* Counter-Strike like night vision.

In order to enable NVG set `suit_light` feature in **featureful_server.cfg** to `nvg`.
You should also configure the `nvg_sound_on` and `nvg_sound_off` features - they must refer to sounds.

In **featureful_client.cfg** you can configure the NVG parameters and whether the NVG style should be configurable by cvar.

### [[images/decay.png]] Move mode

An icon that shows the current movement state of player like in PS2 version of Half-Life.
In order to enable this icon:
* Set `movemode.enabled_by_default` to true in **featureful_client.cfg** or set `movemode.configurable` to true. In the latter case whether the icon will be shown will depend on the value of the `hud_draw_movemode` client cvar.
* Add `mode_stand`, `mode_run`, `mode_crouch` and `mode_jump` sprite definitions in **sprites/hud.txt**. These should refer to the sprite file in your mod and describe the dimensions.

Example (considering the sprite is at **sprites/hud_mode.spr**)
```
mode_stand      640 hud_mode    0       0       32      32
mode_run        640 hud_mode    32      0       32      32
mode_crouch     640 hud_mode    0       32      32      32
mode_jump       640 hud_mode    32      32      32      32
```
Don't forget to increase the value at the beginning of the file by 4! (because we added 4 lines)

### Configuring HUD color

Default HUD color is set by `hud_color` feature in **featureful_client.cfg**.
There's a command `hud_color` available for a user to customize their HUD color.
E.g. `hud_color 0 160 0` sets the HUD color to green.
`hud_color default` resets the color to the default value.

There's also `hud_color_critical` feature to set the default 'critical' color (when low on health).