## Multimesh splitting
The `Use Instancing` tickbox in the scatter node enables the use of multimesh instances instead of instancing many individual scenes. This reduces the number of draw-calls necessary to render the scene which improves performance vastly. This option should be used whenever possible.

When large areas are scattered using instancing the produced large multimesh might not be optimal. Multimeshes are much faster to render than individual scenes but if only a single element of the multimesh is in the field of view of the camera the entire multimesh is rendered. For this reason the created multimesh can be split into multiple chunks to optimize the number of draw calls by using multimesh instances while allowing frostum and occlusion culling to skip rendering the hidden chunks.

![image](https://user-images.githubusercontent.com/36245389/187069472-5f998bee-7ac7-45c9-8eb7-7219e8c10993.png)

 - `Count XYZ` are the number of chunks the AABB of the scatter is split into for each axis. Each transform is assigned to a new multimesh instance that holds the transforms in that section of the AABB.

## Visibility range

When split multimesh is enabled the chunks' position is monitored relative to the active camera. When the distance is outside the visible range limits the chunk is hidden. This method hides each chunk entirely so it can result in large number of items being hidden at once. Consider fading out each item or vertex one by one in a shader and set the visibility range to only hide the chunk when each item is already invisible. This way the change is gradual but far away scattered items are hidden to improve performance. 

![image](https://user-images.githubusercontent.com/36245389/187069666-ff017db8-4ab3-4998-b05e-562b51922b72.png)

Hysteresis can be added to avoid the objects popping in and out of existence rapidly when the camera is on the edge of the visibility range.
When the visibility range is set to 0 the option is disabled.

#### LOD
This feature can be used as a crude LOD system. By setting up multiple scatter nodes with the same modifier stack and seed values the transforms are perfectly duplicated. Assigned a lower level of detail object to the second scatter node and set the visibility range limits to show it when the higher level of detail scatter chunks are hidden. 

## Disable Updates
Large scatter nodes can make editing the map quite slow. Depending on their setup the transforms are recalculated on each reload of the scene, each time the scene is loaded in-game or for every change to the scatter node's settings. The following options can disable these updates. To force an update manually press the `Rebuild` button in the modifier stack.

 - `Disable updates in game` This option tells the addon to skip updating the transforms during gameplay and instead use the saved transforms that were created in the editor. This should be used every time the map is not changing during gameplay.

 - `Disable Automatic Updates` This option disables updates that normally happen when the user adjusts the settings of the scatter node. Adding new modifiers, changing their settings or editing the path do not trigger an update anymore.

 - `Force update when loaded` This option updates the scatter in the editor when the scene is loaded. This can make opening a scene very slow if there are large scatters in the scene tree. Consider disabling it in that case.