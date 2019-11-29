Imagine you are perfectly happy with this add-on except you would prefer your instances to be scatter along a grid, or concentric hexagonal circles or anything you may think of. The fastest way is to create a new distribution and then replace the default one in the **PositionProfile** with your own.

The distribution should simply return random numbers and at least override the `get_float()` function

You can take a look at the [other distributions](https://github.com/HungryProton/scatter/tree/master/src/distributions) already included in the add-on, or at the commented example below.

## Example

``` gdscript
tool

# Extends the base class to access common variables like random_seed. But if you
# know what you are doing, you don't have to thanks to GDscript's duck typing.
extends ScatterDistribution

# Give it a unique name, preferably starting with 'Distribution' so you can find
# it more easily in the Godot menu
class_name DistributionExample

# Store a private random number generator. The base class doesn't ship any so
# you're free to use exactly what you want
var _rand = RandomNumberGenerator.new()

# This is called only once every time the ScatterBase node decides to generate
# everything. It's a good idea to reset you RNG here so the results stay the
# same at each generation for a given seed
func reset():
	_rand.set_seed(random_seed)

# This function should return a random float, feel free to add your own logic
func get_float():
	return _rand.randf()

# In the ScatterDistribution base class, there is a few base variables like
# range_1d that are initialized by the Logic class. You are free to take them
# in consideration, or to ignore them completely.
#
# range_1d are used for get_int and get_float
# range_x, range_y, range_z are used for Vectors.
# The min value is stored in the x member, max value in y
func get_int():
	return _rand.randi_range(range_1d.x, range_1d.y)

# This function should return a random Vector3
func get_vector3():
	var v = Vector3.ZERO
	v.x = get_float()
	v.y = get_float()
	v.z = get_float()
	return v

# Other functions can be overrided as well
# get_int_range(min, max)
# get_float_range(min, max)

```