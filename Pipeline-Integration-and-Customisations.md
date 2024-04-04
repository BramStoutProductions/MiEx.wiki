MiEx is written to be easily integrated into pipelines for CG animations and to have a powerful configuration system.

# Environment variables
MiEx supports a couple of environment variables which can be used to adjust where things are.
| Name | Default Value | Description
| ---- | ------------- | ------------
| `MIEX_HOME_DIR` | `./` | The folder in which to start the export file dialog.
| `MIEX_RESOURCEPACK_DIR` | `./resources` | The folder in which all of the resource packs that MiEx can use are located.
| `MIEX_RESOURCEPACK_USD_PREFIX` | Absolute path of `./resources` | The prefix given to the texture paths specified in USD. It's meant to be the USD equivalent of `MIEX_RESOURCEPACK_DIR`
| `MIEX_USDCAT_DIR` | `./usdcat` | The folder in which to look for the `usdcat.exe` command-line tool, used by MiEx to be able to export out into USD Crate files rather than USD ASCII files.

# Command-line arguments
When launching MiEx, you can specify a few command-line arguments.
| Name | Default Value | Description
| ---- | ------------- | ------------
| `-homeDir <path>` | `%MIEX_HOME_DIR%` | The folder in which to start the export file dialog.
| `-rpDir <path>` | `%MIEX_RESOURCEPACK_DIR%` | The folder in which all of the resource packs that MiEx can use are located.
| `-rpUSDPrefix <string>` | `%MIEX_RESOURCEPACK_USD_PREFIX%` | The prefix given to the texture paths specified in USD. It's meant to be the USD equivalent of `MIEX_RESOURCEPACK_DIR`
| `-usdcatDir <path>` | `%MIEX_USDCAT_DIR%` | The folder in which to look for the `usdcat.exe` command-line tool, used by MiEx to be able to export out into USD Crate files rather than USD ASCII files.
| `-resourcePack <string>` |   | The name of a resource pack in `%MIEX_RESOURCEPACK_DIR%` that should be loaded by default. This argument can be specified multiple times to have multiple resource packs loaded by default. The first resource pack specified will then be the highest priority.
| `-world <string>` |   | The name of the world to automatically load. It should either be an absolute or relative path to the world folder or the name of the world folder in the user's Minecraft saves folder.
| `-output <path>` |   | The path of the USD file where MiEx should export the world to. If this argument is specified, MiEx will not show a file dialog on export, but rather immediately start exporting.

# Configurations
MiEx also allows you to customise a lot of stuff using configuration files. Since different resource packs might require different settings, each resource pack can have a configuration file to override specific settings. This also allows you to implement a sort of profile system.

Each resource pack folder may have a file called `miex_config.json`, which contains the settings to load when that resource pack is enabled. A `miex_config.json` file only needs to specify the settings that it wants to override. There are three possible setting types: values, lists, and maps.

Value typed settings can be overridden by simply specifying a new value.

List typed settings can be overriden in three ways. Specifying the setting name itself together with a new list of items will fully override the settings. Specifying the setting name with `.add` at the end together with a list of items will append the list of items to the existing list for that setting. Specifying the setting name with `.remove` at the end together with a list of items will remove the specified items from the existing list for that setting, if they are in there. When loading in a config file, it will first remove items and then add items.

Map typed settings work the same way as list typed settings, however while a list only has values, a map has keys with values associated with those keys. Specifying `.add` will add the key/value pairs to the existing map and override any existing entries if they have the same key. Specifying `.remove` only requires a list of keys, rather than a JSON object, which are the keys to remove from the setting's map.

When Minecraft resource identifiers or names are to be specified, they normally should contain a namespace identifier. If none is given, then the default namespace identifier `minecraft` is used. So `grass_block` would be read in as `minecraft:grass_block`.

The configuration file can have the following settings:
| Name | Type | Description
| ---- | ---- | ------------
| `liquid` | List | A list of block names that should be treated as liquids.
| `waterlogged` | List | A list of block names that should have their waterlogged property default to true.
| `transparentOcclusion` | List | A list of block names that should occlude other blocks as transparent. Basically, it will occlude other transparent blocks, but it won't occlude non-transparent blocks.
| `leavesOcclusion` | List | A list of block names that should occlude other blocks as leaves. Basically, it doesn't occlude other blocks and will generate faces in between other leave blocks (just like the game), but it gets rid of double faces in between leave blocks.
| `detailedOcclusion` | List | A list of block names that are not transparent or leaves but should run a more detailed occlusion algorithm, because they use more detailed models than normal blocks. The default occlusion algorithm splits each side of a block up into four squares, allowing it to handle slabs and stairs, but for anything more detailed than that, you want to use this occlusion algorithm.
| `noOcclusion` | List | A list of block names that should not be occluded by anything.
| `bannedMaterials` | List | A list of texture resource identifiers where any polygons using that texture shouldn't be exported.
| `individualBlocks` | List | A list of block names of blocks where each occurrence of that block should be exported out as an individual instance rather than all combined into a big mesh. This allows you to hide specific instances of blocks so that you can replace them with a rig to animate them, like chests and doors.
| `caveBlocks` | List | A list of block names of blocks that should be tagged as cave blocks.
| `randomOffset` | List | A list of block names that should receive a small random offset on the x and z axis, replicating what Minecraft does for vegetation.
| `randomYOffset` | List | A list of block names that should receive a small random offset on the y axis, replicating what Minecraft does for some vegetation.
| `grassColormapBlocks` | List | A list of block names that should receive the grass biome colour.
| `foliageColormapBlocks` | List | A list of block names that should receive the foliage biome colour.
| `waterColormapBlocks` | List | A list of block names that should receive the water biome colour.
| `doubleSided` | List | A list of block names whose meshes should be tagged as double sided. By default, geometry is single sided to match Minecraft. To get double sided faces, Minecraft specifies two polygons in the block models. If a block is specified in this list, MiEx will remove one of the two polygons and tag the mesh as double sided. This reduces the polygon count by up to half for those blocks.
| `randomAnimationXZOffset` | List | A list of block names that should receive a random offset to their animated textures where the random offset is determined by the x and z axis.
| `randomAnimationYOffset` | List | A list of block names that should receive a random offset to their animated textures where the random offset is determined by the y axis. To get a block's random offset determined by all three axis, put the block name in both lists.
| `lodPriority` | Map | A map of block names as the key and an integer specifying a priority value for that block. The default priority value for a block is `1`. A value of `0` will ban that block from the LOD calculations. The higher the value, the more likely it is that block will be chosen when calculating a lower LOD for the far background.
| `lodNoUVScale` | List | A list of block names where the UVs shouldn't be scaled up on the LOD model. Level-of-Detail is implemented by replacing a group of blocks by one bigger block. In order to not make it look like a scaled up version of that block, the UVs are scaled up as well so that the texture repeats and each pixel on that texture is still the same size. However, for some block models this won't work well. For those blocks, you can specify them in this list.
| `fgFullnessThreshold` | Float Value | Specifies the fullness threshold for foreground export chunks when running the optimiser. The optimiser splits meshes up into smaller meshes where each mesh then has a bounding box with less empty space in it. Empty space in bounding boxes has a negative impact on render times. This value specifies how full a mesh's bounding box needs to be for the optimiser to accept it. Otherwise, it will split it up into smaller meshes. The value ranged from `0.0` to `1.0`. `0.0` will disable the optimiser. Keep in mind that the higher the value, the more it will split meshes up into smaller meshes, which means that the object count of the scene will increase. This can make it take longer to process the scene.
| `bgFullnessThreshold` | Float Value | Same as `fgFullnessThreshold` but then for background export chunks.
| `chunkSize` | Integer Value | The size of each export chunk in Minecraft chunks. Larger chunk sizes can be more efficient, but means less granularity when it comes to choosing which chunks to load or be visible or not. MiEx also does parallelisation based on export chunks. Each export chunk is exported on its own thread. Therefore, the more export chunks there are, the better it can scale to many cores.
| `biomeBlendRadius` | Integer Value | The blending radius in blocks for the biome colours.
| `removeCavesSearchRadius` | Integer Value | The search radius used by the remove caves algorithm to figure out whether a block is in a cave or not.
| `removeCavesSearchEnergy` | Integer Value | The search energy used by the remove caves algorithm to figure out whether a block is in a cave or not.
| `animatedTexturesFrameTimeMultiplier` | Float Value | A multiplier added to the frame times specified in `.mcmeta` files of textures. This is useful for projects with varying framerates. Minecraft by default runs texture animations at 20 FPS. If your project is for example 60 FPS, then you want each frame to last three times longer and so you should use a multiplier of `3.0`.

# Texture Atlases
Minecraft can use a lot of textures and each texture requires its own material. This can cause slowdowns, so in order to allow you to reduce material counts, MiEx has support for texture atlases. MiEx does not generate these atlases for you. Rather, you need to make them yourselves and then tell MiEx where each texture is located in the atlas.

Each resource pack can specify an atlas file called `miex_atlas.json`. Each atlas file is a JSON object where each item specifies a texture. The item's name is the Minecraft texture resource identifier (make sure to include the `minecraft:` namespace for Minecraft textures!). The item's value is a JSON object with the following values:
| Name | Type | Description
| ---- | ---- | ------------
| `atlas` | String | The Minecraft texture resource identifier of the atlas texture file.
| `x` | Integer Value | The horizontal tile coordinate in the atlas that this texture is located in. Keep in mind that this isn't a pixel coordinate, but rather a tile coordinate!
| `y` | Integer Value | The vertical tile coordinate in the atlas that this texture is located in. Keep in mind that this isn't a pixel coordinate, but rather a tile coordinate!
| `width` | Integer Value | The number of horizontal tiles in the atlas.
| `height` | Integer Value |  The number of vertical tiles in the atlas.

When having multiple resource packs enabled at the same time, the atlas information is merged together. The atlas information for a specifies texture will be determined by the highest priority resource pack that specifies atlas information for that texture. If no resource pack specifies atlas information for a given texture, then MiEx won't use the atlas for it. If a `miex_atlas.json` file specifies a JSON Null value or an empty JSON object for a specific texture, then MiEx won't use the atlas for that texture. Keep in mind, that since atlas information from all enabled resource packs are merged, if you have a lower resource pack using atlases and a higher resource pack that isn't using atlases, then the lower resource pack could cause a bunch of blocks to use atlases which then ends up using the lower resource pack's atlas, making it seem like it's not using the higher resource pack's textures.