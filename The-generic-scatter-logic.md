## Overview
This is the default logic assigned by default when creating a Scatter node. If fills the inside of the path with instances.

## Common parameters

![scatter_logic_generic](https://user-images.githubusercontent.com/52043844/69902929-5bd49480-1393-11ea-83bf-348980d47b25.png)

+ **Polygon Resolution**
  - This one comes from **PolygonPath**. 
  - Defines the resolution of the polygon used to calculate if a point is inside a path or not.
  - You probably won't have to change it.
+ **Curve**
  - This resource holds the Curve you draw in the viewport.
+ **Copy Parent Curve**
  - If your Scatter Node is a child of another node that inherits PolygonPath (These include **ScatterDuplicates**, **ScatterMultimesh** and **PolygonMesh**, then it will use the parent's curve instead of its own curve.
+ **Continuous Update**
  - If set to true, the Scatter node with regenerate the scattering each frame. 
  - It is more of a debug tool than an actual feature.
  - Its useful when changing a parameter that can't trigger the update itself, like the Height curve for example, or if your path is animated somehow (I don't even know if its possible).
  - Do not turn this On if you have a very high amount of instances as it may slow down the entire editor.

## Generic Logic parameters

+ **Items Amount**
  - The total number of instances you want to draw on screen
  - Can't be null or negative

This resource also split position, rotation and scale parameters in three sub resources. For now, there is only one profile for each but new profiles should be introduced later to give greater control on how the instances are scattered.

### Position profile (Simple)

![position_profile_simple](https://user-images.githubusercontent.com/52043844/69903052-e8338700-1394-11ea-854b-f290ec07209c.png)

+ **Project on Floor**
  - If on, the instances are projected to the nearest surface aligned to with the grid.
+ **Ray down length**
  - The length of the raycast from the grid plane if Project on Floor is on.
  - If the raycast can't find a surface, the instance Y position default to 0.
+ **Ray up length**
  - Same but upward. 
  - That's only useful if some geometry sticks above the grid plane, like rocks, and you want your items to cover it as well.
  - The raycast is not fired upward, it's rather an offset of the raycast shot downwards.
+ **Distribution**
  - The Random Number Generator used by the position profile

### Rotation profile (Simple)

![rotation_profile_simple](https://user-images.githubusercontent.com/52043844/69903060-144f0800-1395-11ea-891d-59b7bebf3fec.png)

+ **Offset**
  - Initial rotation applied to the instance.
  - All the values are in degrees, not radians.
+ **Randomness**
  - 0 means no rotation at all, all the instances will face the same direction.
  - Each value represents a different axis.
  - The higher the value, the higher the rotation on a given axis.
+ **Distribution**
  - The Random Number Generator used by the rotation profile

### Scale profile (Simple)

![scale_profile_simple](https://user-images.githubusercontent.com/52043844/69903062-1e710680-1395-11ea-872a-5b692fa469a7.png)

+ **Global Scale**
  - The default scale for each instance.
+ **Randomness**
  - 0 means each instance have the same default scale a given axis.
  - The higher the value the higher the difference in scale between each instance.
+ **Distribution**
  - The Random Number Generator used by the scale profile
