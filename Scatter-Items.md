## Overview
Add a **ScatterItem** node as a child of a **ScatterMultimesh** or a **ScatterDuplicate** to make it work.

![scatter_multi_item_node_tree](https://user-images.githubusercontent.com/52043844/69903635-719a8780-139c-11ea-9b5f-914a4b19d9fc.png)

Just like collision shapes, a scatter node can have as many **ScatterItem** child nodes as you need. If you need to scatter three different meshes in the same spot, use three **ScatterItems** under the same Scatter node.

## Parameters

![scatter_item](https://user-images.githubusercontent.com/52043844/69903612-08b30f80-139c-11ea-9ae5-dbe581509236.png)

+ **Item Path** : The path to the scene you want to scatter.
+ **Proportion** : 
  - This is useful only if multiple ScatterItems are attached to the same node. 
  - It defines how the total amount of instances is shared across all the items. 
  - If two ScatterItems have a proportion of 50, then half the amount of instances will be of Item1 while the other half will be of Item2. 
  - Internally, the total sum of every Proportion is brought back to 100, and each value is treated like a percentage. So if you have 2 ScatterItems, the first one at 100, the second one at 50, when brought back to 100, its the same as if there where at 67 and 33 respectively. So two thirds of the instances will be made of Item1 while the remaining third will be made of Item2.
+ **Scale Modifier**
  - The global scale defined in the parent will be multiplied by this parameter so you can make it bigger or smaller than the other items.
+ **Ignore Initial Position**
  - If true, the position defined in the ItemPath source scene will be ignored. Otherwise, a random translation will be applied on top.
+ **Ignore Initial Rotation**
  - If true, the rotation defined in the ItemPath source scene will be ignored. Otherwise, a random rotation will be applied on top.
+ **Ignore Initial Scale**
  - If true, the scale defined in the ItemPath source scene will be ignored. Otherwise, a random scale will be applied on top.
