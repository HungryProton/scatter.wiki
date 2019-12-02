![scatter_multimesh_collapsed](https://user-images.githubusercontent.com/52043844/69903193-c5a26d80-1396-11ea-8645-7acdd1cfc26e.png)

These parameters are present on both **ScatterDuplicates** and **ScatterMultimesh**. 

+ **Polygon Resolution**
  - This one comes from **PolygonPath**. 
  - Defines the resolution of the polygon used to calculate if a point is inside a path or not.
  - You probably won't have to change it.
+ **Curve**
  - This resource holds the Curve you draw in the viewport.
  - This parameter also comes from **PolygonPath**
+ **Copy Parent Curve**
  - If your Scatter Node is a child of another node that inherits PolygonPath (These include **ScatterDuplicates**, **ScatterMultimesh** and **PolygonMesh**, then it will use the parent's curve instead of its own curve.
+ **Continuous Update**
  - If set to true, the Scatter node with regenerate the scattering each frame. 
  - It is more of a debug tool than an actual feature.
  - Its useful when changing a parameter that can't trigger the update itself, like the Height curve for example, or if your path is animated somehow (I don't even know if its possible).
  - Do not turn this On if you have a very high amount of instances as it may slow down the entire editor.
+ **Scatter Logic**
  - The positioning logic for this node. How the instances are scattered and where they end up is defined by this resource. There is two of them available by default : **ScatterLogicGeneric** and **ScatterLogicWall**
  - By default, a Generic logic is created if no resource is assigned