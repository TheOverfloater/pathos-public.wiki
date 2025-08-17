Can be used to add beam effects to the game, much the same as it was in Half-Life 1. You can have multiple entities share the start/end entity name, in which case the beam will randomly pick one of each set of targets as it's origin.

If you only specify a start entity and no end entity, then in the specified radius, the env_beam will do a trace in a random direction and pick the impact point as the end position of the beam spawned.

# Keyvalues
 - Name - Name of this entity.
 - Start Entity - Name of the beam start position marker entity.
 - Ending Entity - Name of the beam end position marker entity.
 - Brightness (1 - 255) - Controls the brightness of the beam.
 - Beam Color (R G B) - Color of the beam.
 - Radius - The radius in which the beam will find an arc position if no end entity is specified.
 - Life - Specifies how long the beam will be present after spawn. A zero value makes the beam a toggleabble effect.
 - Width of beam - Specifies the width of the beam, from 0 to 255
 - Amount of noise - The amount of noise in the beam from 0 to 255, where 0 is completely straight.
 - Sprite Name - The sprite to use for the beam.
 - Texture Scroll Rate - The scroll speed of the beam texture, from 0 to 100.
 - Frames per 10 seconds - The framerate at which the sprite cycles between frames.
 - Starting Frame - The first frame at which the beam starts.
 - Strike again time (secs) - Delay between each individual beam strike. If "Random strike" is set,  then this will be the maximum delay between beam strikes.
 - Damage / second - Damage dealt each second if an entity enters the beam's path.
 - Tesla beam? - If set, the beam will spawn multiple arcs along it's length.
# Spawn flags
 - Start On - The beam will start in the on state.
 - Toggle - Triggering the beam toggles it on and off instead of creating a new beam with each trigger.
 - Random Strike - If set, the delay between each strike is randomized with "Strike again time" being  the maximum delay, and 0 being the minimum.
 - Ring - The entity will spawn a beam ring instead of a beam line.
 - StartSparks - Sparks will randomly spawn at the start of the beam.
 - EndSparks - Sparks will randomly spawn at the end of the beam.
 - Shade Start - The beginning of the beam will fade in smoothly over several segments.
 - Shade End - The end of the beam will smooth out smoothly over several segments.
 - No start/end segment fade - Pathos by default applies a slight fade to the end/start segments of the beam, but setting this will disable that completely.