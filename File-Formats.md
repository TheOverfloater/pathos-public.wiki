This is a basic list of the file formats that Pathos supports. You will be familiar with some of these if you are coming over from Half-Life 1 modding or from Source. Pathos also offers [[special tools|Tools]] that allow you to convert your models into a format Pathos can process and support.

# Models:
Models are expected to be under the pathos/models folder, but subfolders here are also supported. You need both a .mdl and .vbm file here, only having a HL1MDL file will not work, and the engine will not load your model. See [[Tools]] mentioned above on how you can convert your HL1MDL files to Pathos's formats.

# Textures:
Pathos supports TGA, DDS and WAD textures. The current level editor still requires WAD3 to be used, so textures used by levels need to be in .WAD files. However, this does not mean you can't use your own external, hi-res file and have Pathos not load the texture from the WAD file.

World textures will be searched under the following path:
>"pathos/textures/world/*wad filename*

Model textures will always be searched under this path:
>"pathos/textures/models/*model filename*
 
# Sprites:
Sprites will be located under "pathos/sprites", and are expected to be the same format as Half-Life 1 sprites.
 
# PMF files:
PMF(Pathos Material File) files will be located in the specified folers. These script define the basic properties of textures loaded by the engine. They can specify multiple textures. All world/model resources look for PMF files that specify the path to the individual images that need to be loaded. See [[Pathos Material File Format]] for details.
 
# Level formats:
Pathos's compilers are a modified version of VLuzacn's HL tools, which were based on Zoner's HL tools. These output a BSP with the modified Pathos BSP V2 format, which enables larger map sizes and more resources to be used. For this purpose, I have a number of compile scripts, located under the pathos/sources folder. The best way  to compile levels is to export the .map files into the pathos/sources/compile folder, and use one of the compile scripts to compile the levels.
 
### HL1BSP:
Pathos still supports HL1BSP due to legacy support reasons, but I generally don't believe you have any reason to stick to this format.

### Pathos BSP Version 1 and 2
Pathos's BSP format is an extension of the Half-Life 1 BSP format, with bigger datatypes that allow virtually unlimited maps in terms of complexity and detail. This map format also supports storing special lightmaps that enable bump mapping and specular highlights. Pathos BSP Version 1 is considered legacy, and is not actively used or supported.

> [!NOTE]
> It is generally best advised to not go too far beyond the +-4096 coordinates limit, as
> due to precision issues with the BSP format, small texture scales can cause issues that
> can make your compiles fail.
 
# Shaders:
Pathos's shader code takes BSS(Branching Shader Script) scripts, which are located under "pathos/scripts/shaders". These are the shaders on which the engine components rely for rendering. The script language used is relatively easy to understand, and is used to splice a single shader file into many permutations using what are called "Determinators". See [[Shaders]] for details.
 
# Decals:
Decal textures are stored under "textures/decals". These decals require the color that marks transperency to be an RGB value of 128, 128, 128. Alpha values on the original surface, such as gating, etc will be removed by the engine. The script that defines the decals is located under "pathos/scripts/decal_list.txt".
 
# Sky textures:
Sky textures are located under "textures/sky". These follow the same alignment as they did in Half-Life. Texture sizes are not limited, and you can use any size skybox you want.
 
# Detail textures:
Not a predefined thing or constrained to a single folder, but you'll be able to find an assortment of detail textures under "textures/detail".
 
# Caustics effects:
Water caustics textures are defined as a list of textures in the file "caustics_textures.txt" under "textures/general". You can add your own textures in any number in this file.
 
# Flashlight/projective light textures:
The textures used for projective lights are defined in the "projective_textures.txt" file located in "textures/general". The env_spotlight entity can then take an index into this list to use as it's projective texture.

# UI:
The Pathos menu UI is defined in scripts located under "pathos/scripts/ui". You can use these scripts to modify the appearence of the menu UI, but overall if you want any modifications that go beyond stylistic changes, you'll need to edit the code.