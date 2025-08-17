An entity very similar to the one from Half-Life 1, ambient_generic is your go-to entity for playing back audio files in your level. Can be used for global sounds, for local sounds. This entity only supports using .wav files for now. The sounds played by this entity will be restored on save loads with proper offsets applied based on timings.

# Keyvalues
 - Name - Name of this entity.
 - Path/filename.wav of WAV - Path to the .wav file to play. 
 - Volume (10 = loudest) - Volume of the ambient_generic.
 - Start Volume - Initial volume when triggered on.
 - Fade in time (0-100) - Time it takes for the sound to fade in when triggered on.
 - Fade out time (0-100) - Time it takes for the sound to fade out when triggered off.
 - Pitch ( 100 = higher) - Pitch of the sound playback, can be anything from 50 to 250.
 - Start Pitch - Initial pitch value when triggered on.
 - Spin up time (0-100) - Time it takes for the pitch to reach maximum when triggered on.
 - Spin down time (0-100) - Time it takes for the pitch to reach minimum when triggered off.
 - Custom Radius - If set, this'll override the radius set in spawn flags, and use this value instead.
 - Emitter Entity - Specify a point entity which emits the sound instead of the ambient_generic.
# Spawn flags
 - Play Everywhere - If set, the sound will be played regardless of player position as a 2D sound.
 - Small Radius - The sound will have a radius of 512 units.
 - Medium Radius - The sound will have a radius of 768 units.
 - Large Radius - The sound will have a radius of 1024 units.
 - Start Silent - The ambient_generic will start in an off state. For looped ones only.
 - Not toggled - The ambient_generic is expected to be triggered to play a sound each time it is triggered, instead of being toggled on and off.
 - XXL Radius - The sound will have a radius of 4437 units.
 - XL Radius - The sound will have a radius of 3657 units.
 - XS Radius - The sound will have a radius of 102 units.
 - No reverb effects - The ambient_generic will not be affected by room type settings.
 - No occlusion dimming - The sound will not be dimmed if blocked by a wall.
 - Dim other sounds - Other sounds will be dimmer while this sound plays.
 - Mute all other sounds - If triggered to play, all other sounds will be muted off.
# Relevant Pages
[[Entity Guide]]