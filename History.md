# The History of Pathos

## Trinity and Abyss Engine
The code that would end up being Pathos started in 2008 as a small coding project with the aim of adding custom world rendering to my GoldSrc mod. Heavily taking code from the Paranoia Toolkit, a basic renderer for the world and studio models was created. Eventually a particle engine was also added ontop. This code would see release in 2012 as Trinity, which was supported for about half a year. The code got more sophisticated as time went on, and was used as the renderer for the mod Abyss-048. The engine at this iteration was called as the "Abyss Engine", as it is known even today. This version of the engine saw almost full Retained Mode rendering and exclusively shader-based rendering, using ARB assembly shaders.

## Reckoning Engine and Thor Engine
The last version of the rendering engine that was still on GoldSrc was known as the "Reckoning Engine", named after my video game. This version was born from my first attempt at a custom engine. This custom engine project started around 2014 as the "Thor Engine", but due to lack of experience and knowledge in programming, it was eventually shelved, and it's salvageable components were repurposed for the Reckoning Engine. This version of the engine saw exclusively GLSL shader use and a heavy push towards adherence to C++ standards of cleanliness and code formatting. A majority of the graphical features of Pathos were already implemented in this engine version. The parts of the graphics engine code that did not feature any original Valve code were ported and heavily modified for Pathos.

## Pathos Engine
Pathos officially started in 2016 with a few classes implemented, but in 2018 progress boomed. One of the main reasons for this was my frustration with working under GoldSrc with it's increasingly narrow limits that prevented the development of truly expansive and interesting levels. Another, as mentioned on the main page, was the growing concern of Valve carelessly breaking support for mods that use custom world renderers and other miscellaneous graphical features.

## Recent Developments
Pathos saw heavy development between 2018 and 2022, where the bulk of the engine code was written, and then since 2022 it's been mostly undergoing either bugfixing or the addition of some new features that were requested by people who want to use the engine, or from contributors who added custom code. Lately since 2024 it's mostly been undergoing maintenance and a slow trickling in of new features and tools to replace any remaining Valve content. A recent new addition was that of the VBM compiler in 2025. Future planned features are a BSP viewer, and a particle editor.

# External Links
[[Developer diary videos of Pathos's development|https://www.youtube.com/playlist?list=PLQnXkjA1l7uamgh8_ZnrFPSQxm1Kr91oA]]