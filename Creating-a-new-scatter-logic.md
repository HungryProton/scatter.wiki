If you can't retrofit your custom logic in a profile of the Generic scatter logic, then you need to create a whole **ScatterLogic** yourself.

Your **ScatterLogic** should override the `get_next_transform()` function to return a new transform each time.


``` gdscript
tool

# Extends from the ScatterLogic base class
extends ScatterLogic

# Give it a name, I recommend starting it with "ScatterLogic" so it's easier
# to find in the resource menu
class_name ScatterLogicCustom

# Let the users set how many instances they want. You an also omit this and
# calculate the value yourself
export(int) var items_amount : int = 10 setget set_items_amount

export(Resource) var distribution setget set_distribution

# Remember to make sure that the amount variable (inherited from ScatterLogic)
# has the proper value before the init method is called.
func set_items_amount(val):
	# Ignore if the instance count is negative
	if val > 0:
		items_amount = val
		# /!\ Assign the right value to amount, this is important /!\
              # The Scatter script doesn't care about the exported variables so 
              # this one is the only one actually used
		amount = val
		# Notify the ScatterBase it should regenerate all the transforms and
              # reposition all the instances.
		notify_update()

func set_distribution(val):
	# Ignore it the value is not actually a distribution
	if val is ScatterDistribution:
		distribution = val

		# Because the distribution is a resource, we want to regenerate the
		# scattering if the user changes the seed for example. So we listen
		# to the parameter_updated signal that every ScatterResource should
		# emit when a parameter is updated.
		_listen_to_updates(distribution)

		# Ask for an update
		notify_update()

# This is called once by the ScatterBase before every update. The node parameter
# is the PolygonPath that should be used to place the items. It is stored
# by the .init method in the private variable _path
func init(node : PolygonPath):
	.init(node)
	amount = items_amount

	# Create a distribution if there is none. Calling self.distribution actually
	# triggers the setget above.
	if not distribution:
		self.distribution = DistributionUniform.new()

	# Reset the RNG to have reproducible results for a given seed
	distribution.reset()
	
	# The bounding box method is used to limit the values of get_vector2 and get_vector3
	# By providing the total size (width / height) of the path and its center, 
	# the distribution can return random values that are already within the path
	# bounding box.
	distribution.set_bounding_box(_path.size, _path.center) 

# This function is called as many times as defined by the amount variable.
# Returns a new transform each time.
func get_next_transform(item : ScatterItem, index = -1):
	# Generates a new transform
	var t = Transform()
	var position = _get_position(item)
	var rotation = _get_rotation(item)
	var scale = _get_scale(item)

	# You should apply the transforms in this order
	t = t.scaled(scale)
	t = t.rotated(Vector3.RIGHT, rotation.x)
	t = t.rotated(Vector3.UP, rotation.y)
	t = t.rotated(Vector3.BACK, rotation.z)
	# I didn't use t.translated because no matter where I put it, it always
	# gives wrong results. I ended up changing the origin instead.
	t.origin = position
	return t

# A short hand to listen to the resources updates.
func _listen_to_updates(val):
	ScatterCommon.safe_connect(val, "parameter_updated", self, "notify_update")

func _get_position(item):
	# Get a random vector in the path bounding box
	var pos = distribution.get_vector3()
	
	# If this position is outside the path, get another one until we get one that's inside
	while not _path.is_point_inside(pos):
		pos = distribution.get_vector3()
	
	# If the instance source scene has an initial position offset, check if we should apply it.
	if not item.ignore_initial_position:
		pos += item.initial_position

func _get_rotation(item):
	# Get random euler angles between -180 and 180°
	var rotation = distribution.get_vector3().normalized() * Vector3(180.0, 180.0, 180.0)

	# If the instance source scene has an initial rotation, check if we should apply it
	if not item.ignore_initial_rotation:
		rotation += item.initial_rotation

func _get_scale(item):
	# Get a random scale, use the ScatterItem scale modifier
	var scale = distribution.get_vector3().normalized() * item.scale_modifier

	# Same for the scaling
	if not item.ignore_initial_scale:
		scale *= item.initial_scale
	return scale
```
