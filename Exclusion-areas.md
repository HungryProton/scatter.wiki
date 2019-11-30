## Overwiew

![exclude_example](https://user-images.githubusercontent.com/52043844/69903596-da353480-139b-11ea-9465-694003d1289b.png)

Draw a path to prevent instances from appearing there

## How to use

Add a **ScatterExclude** node to a Scatter node.

![scatter_exclude](https://user-images.githubusercontent.com/52043844/69903657-cdfda700-139c-11ea-98e8-222f1526d2b8.png)

+ If it's the child of the top Scatter node, it will affect every **ScatterItem**.
+ If it's the child of a single **ScatterItem**, the other ones won't be affected, only the direct parent.