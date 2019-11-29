A profile can return anything. It's a small building block with a single responsibility. The Generic scatter logic uses three of them to get a position, rotation and scale. But the Wall scatter logic (used to make a cliff in the demo video) uses an extra profile called Jitter, that adds a small offset to the generated positions.


``` gdscript
tool

# Extends the ScatterProfile. It defines the interface to implement
extends ScatterProfile

# Give it an unique name, preferably starting with Profile to make it easier
# to find in the huge list of Godot resources
class_name ProfileJitterSimple

# Here, we're going to write a simple profile that returns a random vector3.
# The parent logic will add it to the transform to give it a jiterring effect.

# You can export any variables you want. Here we will define how strong the
# jitter should be. It default at zero, which means not jitter.
export(Vector3) var jitter : Vector3 = Vector3.ZERO setget set_jitter

# We will also use a new distribution instead of using Godot's built in RNG
# so we can have repeatable results each run. Notice how we define a setget
# for both exported parameters.
export(Resource) var distribution setget set_distribution

# This function is called every time the user change its value from the inspector
# or every time another script changes the jitter value.
func set_jitter(val) -> void:
	# We assign jitter with its new value
	jitter = val

	# This method comes from the ScatterResource base class. It simply emits a
	# signal to notify the owner that a parameter changed and it should probably
	# regenerate the item scattering. If you don't want to trigger the item
	# scattering, dont call this method.
	notify_update()

# The distribution setter. Here we only process the new value if it actually
# inherits from the ScatterDistribution base class
func set_distribution(val) -> void:
	if val is ScatterDistribution:
		distribution = val

		# You can check safe_connect implementation in src/common.gd.
		# It's simply another way to call node.connect(args), but with an extra check
		# Because the Distribution is another resource, we want to listen to its updates
		# If the user changes the seed, we want to regenerate the scattering.
		# Also I'm not sure if this is actually the best way so if you know better
		# than me, plese tell me!
		ScatterCommon.safe_connect(distribution, "parameter_updated", self, "notify_update")

		# Then regenerate everything because we got a new distribution
		notify_update()

# Called once before scattering everything. It's a good idea to reset your distribution
# as well to get repeatable results for a given seed.
func reset() -> void:
	# Create a default distribution if there isn't any
	if not distribution:
		self.distribution = DistributionUniform.new()

	# Reset the distribution RNG
	distribution.reset()

	# Set the distribution range to only returns numbers between -1 and 1
	distribution.set_range(Vector2(-1.0, 1.0))

# This function is called by the ScatterLogic. It can return anything. Here
# it returns the jitter offset.
func get_result(item : ScatterItem) -> Vector3:
	return distribution.get_vector3() * jitter
```