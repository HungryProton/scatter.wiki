# Be careful when you duplicate a node in Godot

In the Scatter add-on, a lot of nodes contains smaller pieces of data called **Resources**.

Imagine a node, owning a resource like this : 

![base_node_a](https://user-images.githubusercontent.com/52043844/69902593-faf78d00-138f-11ea-8eb7-55bd29b2e4fe.png)

If you want want to duplicate this node A, you may assume to end up in this scenario

![duplicate_expectations](https://user-images.githubusercontent.com/52043844/69902610-18c4f200-1390-11ea-8d33-1eff7e6d05fe.png)

**BUT THIS IS NOT THE CASE**

By default, you will end up in this situation instead:

![duplicate_reality](https://user-images.githubusercontent.com/52043844/69902618-2da18580-1390-11ea-915f-796decb37654.png)

And it may not be what you wanted. In Scatter, the Curve is a resource, the Logic is a resource, and unless you want to share these between multiple nodes (which works perfectly fine too if you need it), then you need to make sure these resources are duplicated as well. Two ways to do it

Either click on the white arrow to reset the parameter or click the down arrow and select a new resource type in the menu. This will create a new blank resource but the resources inner parameters will be reset as well.

![reset_resource](https://user-images.githubusercontent.com/52043844/69902652-7d804c80-1390-11ea-8203-a33357daca28.png)

If you have many resources though, the fastest way is to click the screwdriver icon on the top right and select **Make sub-resources unique**

![make_sub_unique](https://user-images.githubusercontent.com/52043844/69902764-70179200-1391-11ea-9292-a8321279bc34.png)

And now you should be in this situation 

![duplicate_expectations](https://user-images.githubusercontent.com/52043844/69902610-18c4f200-1390-11ea-8d33-1eff7e6d05fe.png)
