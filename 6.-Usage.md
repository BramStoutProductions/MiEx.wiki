Using MiEx is really simple. The User Interface is purposely kept simple.
![image](https://github.com/BramStoutProductions/MiEx/assets/128681226/75138001-2dee-447b-9e86-9a6148c23578)
At the top you have the toolbar, in the centre you have the viewport, and on the right you have the resource pack selection system.

# Step 1: Enable any resource packs
On the right of the window, you have the resource pack selection system. This works in the same way as Minecraft's resource pack selection system. At the top you have the available resource packs. Each resource pack has a `+` button. If you click on it, then it will enable that resource pack and it will move from the top list to the bottom list, which is the list of enabled resource packs. Each enabled resource pack (except for the base resource pack, which is always enabled) has a `-` button, which will disable the resource pack and move it back to the top list. Each enabled resource pack also has two arrow buttons to change the order of the resource packs. Resource packs at the top of the lists are seen as the most important and will override resource packs lower in the list.

If the base resource pack is out-of-date or you need it to be of a different version, then you can use the `Update Base Resourcepack` button at the bottom right corner of the window. If you click it, you can specify from which version of Minecraft it should extract the base resource pack. MiEx will look at the installed versions of Minecraft Java Edition for this.

# Step 2: Open up a world
Click on the `load` button in the left of the toolbar. A dialog opens up where you can choose the world folder that you want to open. Once you've opened up a world, the dropdown to the right of the `load` button will allow you to select which dimension you want to load in.

You can navigate around in the viewport by dragging the right mouse button. In the toolbar, you have a section called "Zoom". Click on the `-` button to zoom out and on the `+` button to zoom in. If you click on the `TP` button, you can specify the x and z block coordinates to move the centre of the viewport to.

# Step 3: Specify the export region
You can left mouse button drag in the viewport in order to create an export region. You can left mouse button drag inside of the export region to drag the region around, and you can left mouse button drag on the edges and corners to move those around. You can also specify the export region in the toolbar under the `Selection` section. Here you can also specify the export region bounds on the y axis. Keeping the export bounds as small as possible, will help keep export times low. For example, if you are exporting out the surface of the overworld, then the minimum y bound doesn't need to be -64. It can easily be 48.

The selection shown in the viewport, shows the grid of export chunks that it'll create.

# Step 4 (Optional): Specify a Level-of-Detail region
If you want to make use of the Level-of-Detail system in MiEx, then you can enable it by enabling the `LOD` checkbox in the toolbar. When you enable it, it will place the LOD region in the centre of the export region. You can change the centre and size of the LOD region using the number inputs in the toolbar under the LOD section. In this section you also have a number input called `Y Detail` which increase the LOD resolution on the Y axis, to give more control over how MiEx does the Level-of-Detail.

# Step 5: Specify export specific settings
Next to the "Zoom" section, you have a couple of checkboxes where you can specify export specific settings. You can enable the cave removal algorithm (and its accompanying algorithm to fill in any holes created by the remove caves algorithm), and you can enable whether it should export every single block out as an individual block. 

# Step 6: Specify foreground chunks
By default every chunk is tagged as a foreground chunk, but for large exports it can be useful to specify which chunks should be tagged as foreground chunks and which ones should be tagged as background chunks. In the toolbar there is a button called `Edit FG`, when you click it, it'll toggle on. Now, you can click in the viewport on the export chunks to toggle specific export chunks between foreground and background chunks. Once you're done, you can click on `Edit FG` to toggle it back off.

If an export chunk is a foreground chunk, then it'll have `FG` written in it in green. Otherwise, it's a background chunk. If no chunks are tagged as foreground chunks, then when you turn `Edit FG` back off, every chunk will get tagged as foreground chunk.

# Step 7: Hit export
Everything should now be ready for exporting! Click on the `Export` button and MiEx will show a file dialog where you can specify the USD file to which it should export. Once you hit `Save` in the file dialog, MiEx will start the export. At the bottom of the window, there is a progress bar that shows you how far along MiEx is with exporting. MiEx will first export the world out into an intermediate file format, which helps keep memory usage down. After that, the progress bar resets to 0 and MiEx will convert the world from that intermediate file format into USD. After that, it's done.

MiEx will show a popup letting you know that it's done exporting. It will also print out into the standard output a message with the following format: `Exported:<file path to exported USD file>`. This is useful for pipeline integrations so that it knows where the world was exported to.