# Installation
+ **Mandatory** : Install the
  [PolygonPath](https://github.com/HungryProton/polygon_path) addon and make
  sure it's enabled
+ Clone this repository in your addons folder
+ Navigate to **Project** -> **Project Settings** -> **Plugin** and enable the
  **Scatter** plugin

# Example
+ Add a **ScatterMultimesh** node to your tree
+ Add a **ScatterItem** node as a child of the ScatterMultimesh

Your node tree should look like this

![tree_simple_no_init](https://user-images.githubusercontent.com/52043844/69886686-7818f880-12e3-11ea-9026-712b38f4969c.png)

+ Select you **ScatterItem** node. In the inspector panel on the right, click on the folder icon and select a scene that contains a mesh

![scatter_item_inspector_empty](https://user-images.githubusercontent.com/52043844/69886734-c3cba200-12e3-11ea-9fae-4039646b39d0.png)

+ Here is an example scene tree. It doesn't matter what's in there as long as you have a MeshInstance node in it. The Scatter addon will browse the node tree and select the first mesh it can find.

![grass_node_tree](https://user-images.githubusercontent.com/52043844/69886788-fd041200-12e3-11ea-83f6-f3c1c3dbad94.png)

+ Back to the **ScatterMultimesh** node, you will notice a new panel on top of the viewport

![polygon_path_panel](https://user-images.githubusercontent.com/52043844/69886870-7865c380-12e4-11ea-818e-7cccef609341.png)

+ Click on the Add button ![add_mode](https://user-images.githubusercontent.com/52043844/69886910-b19e3380-12e4-11ea-87ea-39e8d00e2701.png). You can now click anywhere in the viewport and start drawing a path. I recommend to turn on "Show polygon" to understand how exactly the area is defined internally.

![draw_path](https://user-images.githubusercontent.com/52043844/69886950-db575a80-12e4-11ea-9ebb-b4968e5daa47.png)

+ You can move around the nodes by clicking on the Select button 
![select_mode](https://user-images.githubusercontent.com/52043844/69887066-59b3fc80-12e5-11ea-85d0-9f12d22fd7f6.png) and dragging the round and square handles in the viewport. Pressing **Shift** while moving a square handle with align them.

+ You should now have a few items scattered inside the path your drew. Let's increase their number. With the **ScatterDuplicate** node selected, look at the inspector and click on the **ScatterLogic** parameter to expand the details.

![scatter_logic_expanded](https://user-images.githubusercontent.com/52043844/69887124-b31c2b80-12e5-11ea-8043-b0d122a44221.png)

+ The parameters are separated in smaller categories. Increase the amount of items to scatter

![scatter_high_amount](https://user-images.githubusercontent.com/52043844/69887300-887ea280-12e6-11ea-9074-b0064f10ecf7.png)