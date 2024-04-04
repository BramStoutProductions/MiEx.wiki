MiEx export out worlds into USD (Universal Scene Description). This is done as a post-process. MiEx first exports the world out into a custom intermediate file format (allowing it to keep memory usage down even when export really large worlds) and then it converts that into USD files. This also makes it possible to add in support for exporting to different file formats.

# General structure of the USD files
MiEx will generate multiple USD files in the following structure:
```
- <name>.usd
- <name>_materials.usd
- <name>_chunks
| - chunk_<chunkX>_<chunkZ>.usd
| - chunk_<chunkX>_<chunkZ>_render.usd
| - ...
```
`<name>.usd` is the main file that is to be referenced into your scene.
`<name>_materials.usd` contains all of the materials generated from the USD material templates.
`<name>_chunks` in a folder that holds all of the chunk USD files.
`chunk_<chunkX>_<chunkZ>.usd` contains the main chunk data including the proxy meshes.
`chunk_<chunkX>_<chunkZ>_render.usd` contains render data, like the optimised-for-raytracing meshes.

Each chunk is payloaded into the main USD file, so that artists can specify which chunks they want to be loaded in and which one not. This allows them to keep their applications interactive. The render USD files are payloaded in behind a variant set called `MiEx_LOD`. If no variant is selected (default), then only the proxy meshes are loaded in. If the `render` variant is selected, then the render USD files get payloaded in. There is also a `proxy` variant which does nothing and is the same as having no variant selected, but is there in case an application doesn't allow you to unselect a variant.

The structure of the composed USD stage for the exported world looks like the following:
```
def Xform "world"{
    def Scope "individualBlocksBaseMeshes"{
        class Xform "_class_<block name>"{
            Meshes
        },
        ...
    },
    def Scope "materials"{
        def Material "MAT_<texture name>"{
            Shading nodes
        },
        ...
    },
    def Xform "foreground"{
        def Xform "chunk_<chunkX>_<chunkZ>"{
            def Xform "individual_blocks"{
                Instances inheriting from the individual block base meshes classes
            },
            def Xform "meshes"{
                def Xform "<texture name>" ( purpose = "render" ){
                    Individual meshes with that texture, coming from the render USD file for the chunk.
                },
                def Mesh "<texture name>_proxy" ( purpose = "proxy" ){
                    Proxy mesh coming from the normal USD file for the chunk.
                },
                ...
            }
        },
        ...
    },
    def Xform "background"{
        Same as foreground Xform but then holding all of the background chunks.
    }
}
```
The root `world` prim contains the variant set `MiEx_LOD` that allows you to choose to bring in the render USD files.

# Material templates
MiEx also exports out USD materials for the world. It generates these materials using a custom material templating engine. The template files are located in resource packs in `materials/minecraft/templates`. Each template file is a JSON file. The names of the files does not matter, except for one reserved name `shared.json`.

A material template file has the following structure:
```
{
    "priority": <priority value>,
    "selection": [ <selection patterns> ],
    "include": [ <material template names> ],
    "shadingGroup": {
        <material terminal>: <input connection>,
        ...
    },
    "network": {
        <condition string>: {
            <node name>: {
                "type": <USD Shading Node type>,
                "attributes": {
                    <attribute name>:{
                        "type": <USD Shading Attribute type>,
                        "value": <value for the attribute>,
                        "connection": <input connection>,
                        "expression": <material template expression>
                    },
                    ...
                }
            },
            ...
        },
        ...
    }
}
```
When MiEx needs to create a material for a texture, it first checks the material templates in the top most resource pack for any hits. If no material templates accept that texture, it'll go down through the enabled resource pack list until it finds a template that does accept the texture. Material templates can specify which textures they accept using the `selection` list. It's a list of selection string where it'll accept any texture whose resource identifier name matches the selection string. Selection strings may use wild cards (`*`) in the string. Especially with wild cards, a texture may be accepted by multiple material templates. In that case, MiEx will look at the `priority` value and select the material template with the highest priority. If multiple material templates have the same priority, it will be undefined behaviour.

Each USD material consists of a `Material` node which then has a bunch of `Shader` nodes inside of it. The `Material` node should be seen as a sort of group and it contains the terminals of the material. Generally, a terminal for a `surface` material, a `volume` material, and a `displacement` material. `surface`, `volume`, and `displacement` are valid terminals. You can also specify different terminals to use in different render contexts. In that case you would use, for example, `<render context>:surface`. This could be a render context for a specific renderer (`ri` for Renderman) or `mtlx` for MaterialX materials.

Each material template specifies multiple potential network parts, where each network part is either included in the final material network or not based on a condition string. The condition string has the following syntax:
| Syntax | Description
| ------ | ------------
| `@texture@` | Checks if the texture exists
| `<Minecraft Texture resource identifier>` | Checks if a texture with that resource identifier exists. `@texture@` can be included in this and then it will replace it with the texture resource identifier for which it's making the material. `@texture@_emission` would for example check if another texture of the same name but with _emission at the end of it exists.
| `<texture identifier>.a` | Checks if the given texture has an alpha channel. `@texture@` can be included.
| `<texture identifier>.animated` | Checks if the given texture is animated, but not interpolated. `@texture@` can be included.
| `<texture identifier>.interpolated` | Checks if the given texture is animated and interpolation is turned on. `@texture@` can be included.
| `@biomeColor@` | Checks if the mesh for which this material is being created has biome colours on it (or more general vertex colours).
| `<condition string>&&<condition string>` | Checks if both condition strings are true. You can combine as many conditions strings as you want.
| | An empty condition string will always evaluate to true.

If a condition string evaluates to true, then the shading nodes specified in that network part gets added to the final network. In a network part, you can define new shading nodes, but you can also override existing shading nodes. When constructing the final network, MiEx goes from top to bottom in the material template file.

When defining a new shading node, you must give it a type that is a valid USD SDR type. It then may specify one or more attributes. Input attributes always start with `inputs:` and output attributes always start with `outputs:`. These should match the attributes available for the shading node type. If you want to connect an output into the input of another node, then you must specify that output. Each attribute that gets defined, must specify a type that is a valid USD attribute type. It can then optionally specify a value for it. There are three options to choose from for specifying a value:

The normal value option is specified with `value`, which then just gives the direct value. For values that have multiple components, use a JSON array.

The connection value option is specified with `connection`. Here you can specify an output attribute on another node that should be connected into this attribute. You specify another output attribute as follows: `<node name>.<attribute name>`. To help with composing complex networks when using multiple network parts, you can also use the following syntax: `${<node name>.<input attribute name>}`. In this case, it will copy the value (whether a normal value, connection value, or expression value) of the specified input attribute into this attribute. This makes it easy for inserting a new node in the middle of a network defined further up. Keep in mind that MiEx goes in top to bottom order when constructing the final network, so if you have a network part where you first change an attribute on a node and then later on, in the same network part, use this special syntax to get the attribute's value, then it will be the value that you changed it to in that same network part, and not the value from before that network part got evaluated.

The expression value option is specified with `expression`. Here you can choose from a few different expressions. This is useful for animated materials.
| Expression | Description
| ---------- | ------------
| `${frameId}` | The texture offset for animated textures. Can be directly put into `inputs:translation` on a `UsdTransform2D` node. Supports both float and float2 types.
| `${nextFrameId}` | The texture offset of the next frame for animated textures. This is useful for interpolated textures.
| `${frameScale}` | The value to scale the UVs by for animated textures. Can be directly put into `inputs:scale` on a `UsdTransform2D` node. Supports both float and float2 types.
| `${interpFactor}` | A value going from 0 to 1 in a sawtooth motion, which can be a mix value in order to interpolate between the two frames for interpolated textures. A value of 0 means the frame specified by `${frameId}` and a value of 1 means the frame specified by `${nextFrameId}`. Supports both float and float2 types.

Network parts don't need to only define shading nodes. They can also specify overrides on existing nodes. This is done by just specifying a node with a name that already exists. When you do that, you can override pretty much everything. If you specify a new type, it'll override it to that new type. If you specify a new attribute, it will add that new attribute to the existing attributes. If you specify an already existing attribute, it will override that new attribute. When overriding attributes, if you specify a new type, it'll override the type. If you specify a new value, connection, or expression then it'll override those. An attribute can only have a value, connection, or an expression at a given time.

Once the shading nodes have been specified, they need to be connected to the material's terminals. This is done in the `shadingGroup` map. It's a JSON object that specifies the terminal name as the key and then the shading node output attribute that you want to connect to that terminal.

Each material created by a material template contains its own set of unique nodes that aren't shared with other materials. Sometimes however, you might want certain nodes to be shared between materials. Maybe to make it easier to make changes on the fly. You can do this in the `shared.json` file. This is slightly different from normal material templates. Instead of it having a selection list and multiple network parts with condition strings, `shared.json` contains only a single network part. It's contents are one JSON object that directly contains the shared nodes. When you want to connect an input attribute to a shared node in one of your material templates, you specify an output attribute like normal but then with `shared/` before it (for example `shared/globalEffectsNode.outputs:out`). Each resource pack can specify a `shared.json` file and they will be merged together, according to normal rules, allowing you to make overrides on shared nodes of lower resource packs.

Material templates can also include other material templates, allowing you to more easily create different templates without having to copy and paste large network parts. You can include another template with the `include` key, which holds a list of material template names. A material template name is simply the file name of the material template JSON file, but without the `.json` extension. You can specify multiple templates. MiEx will then include them in order, where the next template can override the previous template. When including a material template, it'll load in the `shadingGroup` and `network` keys, but it will not include the `priority` and `selection` keys.

Resource packs higher up on the enabled resource pack list can override material templates in lower resource packs (as if the file was copy and pasted into that lower resource pack). This makes it easy to override a few attributes on some base template specified in a lower resource pack, and it all will then properly propagate throughout all of the material templates. Overriding an existing material template is as simple as just creating a material template file with the same name as the material template that you want to override. Other material templates that include that overridden material template (no matter in which resource pack they are) will now use your material template. You can then include the original material template by simply specifying its name in the `include` list. This is useful if you just want to override a couple of attributes.

When making materials, you most likely will need access to the UVs or vertex colours (for the biome colours). UVs are located in the `st` primvar which is of type `float2`/`vector2`. Vertex colours are located in the `Cd` primvar which is of type `color3f`.

# USDCAT
Because MiEx is written in Java, it does not have direct access to the USD libraries, which prevents it from exporting out into USD Crate files. USD files can be of two kinds: USD ASCII and USD Crate. USD ASCII is text based and USD Crate is binary. USD Crate is much faster than USD ASCII, but MiEx by default has to export into USD ASCII. To still be able to create USD Crate files, MiEx can use the usdcat tool found in USD to convert the exported USD ASCII to USD Crate.

Some applications with USD support (like Houdini or Maya) already provide usdcat, and all that you need to do is to tell MiEx where the usdcat executable is located. You can do this using the `MIEX_USDCAT_EXE` environment variable or the `-usdcatExe <path>` command-line argument. With these you specify the path to the executable itself. In other cases, you might need to compile USD yourself in order to get usdcat. Keep in mind that in some cases usdcat needs additional folders to be available in the `PATH` environment variable. Often usdcat will be located in a `/bin` folder, but there's also a `/lib` folder which needs to be added to the `PATH` environment variable. If all files that usdcat needs are located in the same folder as usdcat, then in theory it should be able to access them without the `PATH` environment variable needing to be edited.