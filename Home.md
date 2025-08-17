# Pathos Engine

The Pathos Engine is a Quake-like engine developed from scratch for a video game project that I started back in 2009 as a GoldSrc mod. It is coded mostly in C++, with some C-like code kept for non-specific functionality that couldn't be organized into classes. It uses modern GLSL and Retained Mode rendering, Immediate Mode has been completely eliminated from the project. All bone transforms are done in shader code instead of being done on the CPU. Pathos offers mainly support for single-player games, as networking is only supported in a very limited fashion. The goal of Pathos is basically to offer a fast, efficient engine that is very similar to Quake 1 and GoldSrc, but without the limitations of GoldSrc that hold back some mod projects. It is also meant to make it easier to add content, modify engine behavior without the need for modifying code. Pathos features a lot of scripting options for modifying basic game attributes as the developer requires. Pathos also avoids the use of any fixed-size arrays that are usually the culprit behind certain engine limits.

## Graphical Capabilities
Pathos's graphical feature set is similar to that of Source 1, albeit some features are more basic and work differently. Cubemapping has limited support and only on world brushes. Pathos supports pre-baking lightmaps for bump-map lighting, but you can also use the standard lightmaps like those in GoldSrc and in Quake. Specular highlights are also supported, both on models and on world brushes.
The model format for Pathos is a mixture of GoldSrc's StudioModel format, and Pathos's proprietary VBM format, a format meant to house geometry data optimized for rendering by the engine. VBM supports both vertex weights and very basic facial animation scripting. It also eliminates issues with compiling models for GoldSrc such as UV-shifting problems, etc.
Pathos sports a very advanced particle engine that allows for various kinds of graphical effects, from your standard tiled particles to surface-oriented particles, rain and snow, tracers, and heat hazes. It is driven by particle scripts that allow for dynamic adjustment of the particle behavior.
Almost all graphical features from GoldSrc are implemented, such as beams, bullet tracers, and even the legacy Quake 1 particles. There is a vast set of entities that allow the level designer to make great use of all the graphical effects the engine has to offer.
Pathos allows you to build a game that can range from something as simplistic as Quake 1 graphics, all the way to nearly Source-like. The fast renderer mean that you don't need to concern yourself over any limits, as the engine can push a lot of wpolys and epolies before any serious performance issues would be encountered.

## Target Audience
One thing that must be considered here, is that Pathos was not developed initially with a release in mind. The idea for a public release came much later into the life of the project. The entire reason that Pathos exists is because back when the mod that I was working on was a GoldSrc mod, I was constantly held back and sabotaged by engine limits, as well as mounting concern over Valve introducing changes to the engine that would break mod compatibility. This fear was made true in 2023, when the 25th anniversary updates were released, and they broke almost all mods that used custom renderers, like Trinity. In this light the target audience of people who could benefit from it are modders who want to break free of GoldSrc's limits and bugs, but don't want a game developer experience that's too different from working with GoldSrc. Another goal was to avoid any copyright or license issues, so everything was reproduced from scratch to emulate the exact same behavior. From game function, player movement, entities, etc to some of the most basic functions, to provide a modding experience very similar to GoldSrc.

## Important Pages
[[Entity Guide]]

[[Pathos Model Viewer]]

[[File Formats]]

[[Shader Water Scripts]]

[[VBM Compiler]]

## Credits
Pathos was not completely written without guidance from already existing projects. Although I did not directly copy any existing code or repurpose it, I did reference several sources in order to reproduce the exact same behavior. This was required, as I had to ensure that existing content for my own game would not be broken when ported to the new engine. I would like to credit the following sources for the code I referenced:
* Id Software for Quake 1, which was my main source of reference when writing some of the engine code when it comes to server physics, the basic engine layout and some of the networking related functionality.
* Valve Software for the Half-Life SDK, whose functionality I referenced to reproduce entity behavior, as well as some of the studiomodel related code for rendering, collision with hitboxes, etc.
* s1lentq AKA Dmitry Novikov for ReHLDS, which I referenced for some GoldSrc-specific feature implementations like rotating entity physics, NPC movement, miscellaneous engine functions, etc.

I would also like to thank the following individuals, who have helped me a great deal in learning how to develop graphics code, and coding in general:
* Iriy "BUzer" Sitnikov for his help in teaching me how to do graphics programming, and for the Paranoia mod and toolkit, which helped me a lot with writing the first renderer version back in 2008-2009.
* Ryokeen for helping me back when I was learning how to do graphics programming with the first renderer version.