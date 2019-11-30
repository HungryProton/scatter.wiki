## Overview

Scatter items along not path, not inside. Use it to get results like this

![wall_example](https://user-images.githubusercontent.com/52043844/69903164-70fef280-1396-11ea-94e8-0fab7c7c235d.png)

## Parameters

![scatter_wall_parameters](https://user-images.githubusercontent.com/52043844/69903279-9ccea800-1397-11ea-8ddf-e7d268765291.png)

**Important note** : The instances count is not exposed, it is automatically calculated based on the path length and resolution.

+ **Distribution**
  - The random number generator used by the positioning logic
  - Default type is **DistributionUnique**
+ **Min Resolution**
  - The lowest value that **Resolution** can go
  - This is only useful to prevent you accidentally putting a value really close to 0, creating a really huge amount of instance that would slow down the editor.
+ **Resolution**
  - The smaller the value, the higher the instance count on a given axis.
  - This value can be interpreted like this : Put one instance every [resolution] unit. (By default in most game engines, one unit is one meter).
  - X corresponds to the spacing along the curve.
  - Y corresponds to the vertical spacing.
+ **Height**
  - How many units up the instances can go.
+ **Height curve**
  - With a flat curve

![flat_height_curve](https://user-images.githubusercontent.com/52043844/69903480-27b0a200-139a-11ea-9ec2-6c7a80d72bdf.png)

  - With an ease in out curve

![wall_curve_example](https://user-images.githubusercontent.com/52043844/69903478-018b0200-139a-11ea-9b81-bd1856bc5b10.png)

  - Right click on the curve in the inspector, click on add point or load a preset to start editing the curve

Similar to the generic logic, the wall logic also have three profiles to further customize the scattering

### Jitter profile (Simple)

![jitter_profile_simple](https://user-images.githubusercontent.com/52043844/69903504-81b16780-139a-11ea-84c7-41708cbc6d5f.png)

+ **Jitter**
  - The higher the value, the higher the offset on a given axis.
  - If everything is set to 0, the instances will stay in their current position
+ **Distribution**
  - Distribution used by the jitter profile
  - Default type is **DistributionUniform**

### Other profiles

For rotation and scaling, these are the same used by the Generic logic, see [the relevant page](https://github.com/HungryProton/scatter/wiki/The-generic-scatter-logic) for more information.