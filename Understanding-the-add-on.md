Scatter was designed to be easy to extend. (I mean, I tried. I'm open to suggestions)

## Classes organization

![scatter_diagram](https://user-images.githubusercontent.com/52043844/69889074-71907e00-12ef-11ea-89ff-b43f799778b6.png)

You can safely ignore the core classes, you shouldn't have to change anything there.

## How it works

### ScatterBase - The core class

Nodes that inehrits **ScatterBase** are in charge of actually setting up the Multimesh, the duplicates, limit the creation and destruction of nodes to a minimum and so on. Although they need access to enough tranforms to place all the instances, this node is **not** in charge of generating these transforms.

### ScatterLogic - The main coordinator
All this resource has to do is to provide a new **Transform** when it's being asked. All the generation code can be directly in there, or it can be split in different **ScatterProfiles**

### ScatterProfile - Smaller building blocks

**ScatterProfiles** are small, generic and replaceable blocks of code that have one single responsibility, except this responsibility is not enforced anywhere and can be anything.

![profile_scale](https://user-images.githubusercontent.com/52043844/69890361-8839d380-12f5-11ea-90b3-3d9923be59c8.png)

For example, the default logic that ship with all the scatter nodes is called **ScatterLogicGeneric**. It can hold 3 different profiles as seen in the screenshot. The generic logic then simply ask each profile to generate a position, a rotation and a scale, then combines it in a Transform and returns it to the **ScatterBase**.

### ScatterDistribution - A random number generator with extra steps
This resource returns random numbers. Anything can hold one (or more) distributions. The default one is just a wrapper around the built in random number generator. Other distributions only returns vectors3 aligned on a grid. You can do anything here as long as you override the proper methods.
