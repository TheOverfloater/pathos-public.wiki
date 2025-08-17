This entity controls the motion blur effect for the screen. It can be toggled on and off, and you can specify the blur fade value, which controls how fast the motion blur fades as the camera moves. This also enables a gaussian blur effect across the screen.

# Keyvalues
 - Name - Name of this entity.
 - Blur fade - The fade time of the individual blur frames, set to a higher value to have a slower fade, 
   or to a low amount for a faster fade.
 - Global trigger mode - If the "Global" flag is set, then this determines how triggering this entity will affect the currently set blur effect.
   - Toggle - The global blur effect will be toggled based on current state. 
   - On - The global blur effect will be turned on regardless of it's current state. 
   - Off - The global blur effect will be turned off regardless of it's current state. 
# Spawn flags
 - Start on - The blur will be enabled by default.
 - Global - If set, the blur effect will be carried across levels instead of being present only on the level where the env_blur is present.
# Relevant Pages
[[Entity Guide]]
 