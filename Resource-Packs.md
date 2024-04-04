MiEx uses a resource pack system similar to Minecraft's. In MiEx's resource packs folder, you can have as many resource packs as you want. MiEx only supports resource packs in the form of folders and not in the form of Zip files. Then, you can specify which resource packs should be enabled and in what order. Resource packs on the top will override resource packs on the bottom of the list.

When MiEx needs to find a file (like a texture, block state, block model, or USD material template), then it will first search in the top most resource pack and work its way down the resource pack list until it finds a hit. Resource packs can therefore use this system to only override the files that they want to override. MiEx specifies one fixed resource pack called `base_resource_pack` which will always be loaded. This resource pack is automatically extracted from the latest version of Minecraft Java Edition installed on your computer. You can also manually update it to newer versions of Minecraft in MiEx's UI. In the `base_resource_pack` there is a file called `packInfo.json`, this is used by MiEx to determine what version of Minecraft the base resource pack was extracted from. If this file is missing, then MiEx will assume that the base resource pack itself is missing and will extract it from the latest Minecraft Java Edition version on start-up.

Resource packs can also specify a `miex_config.json` file in the resource pack's root folder, which can be used to specify certain settings for when that resource pack is enabled. This can also be used to create a sort of profile system. Resource packs don't need to have a `miex_config.json` file, nor any file. An empty folder is also a valid resource pack according to MiEx.

# Block models
When MiEx reads in a world, it gets a bunch of block names. These block names refer to block state files specified in the resource packs. Each block state file then specifies the block models, which is also found in the resource pack. Since MiEx uses the same block states and block models as Minecraft, it's able to export out worlds very accurately to Minecraft.

If you want to change block models or affect how specific block models are chosen (like removing random texture orientation), then you can do that with a custom resource pack where you override certain block models or block states. If it works in Minecraft, then it'll work in MiEx.

# Biomes
Minecraft figures out the biome information from the resource packs. In `data/<namespace>/worldgen/biome` there are JSON files for each biome name. MiEx then uses this together with the colour map texture to figure out the specific biome colours.

# USD Material Templates
MiEx exports out worlds into USD, but for this it also needs to export out materials. For this, it uses a custom material templating system where the templates are located in the resource packs. More about this in the USD Wiki page.

# Mod support
MiEx is able to support mods, assuming that they store world data in the same way that vanilla Minecraft does. If it specifies a block name, then MiEx will try to find the block state for it. So, all that's needed for MiEx to support custom blocks from mods, is for MiEx to have a resource pack enabled that specifies a block state (and optional custom models) for that custom block. The same is for custom biomes.