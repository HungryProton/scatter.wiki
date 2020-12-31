This addon gives you the ability to use instancing or not. By default, it is enabled.
While both modes works similarly, they have two very distinct use cases detailed below.

# Instancing disabled

**The node scatter full copies of other scenes in your node tree**

Because each duplicate is a full copy, every script, colliders and such are kept.
This is useful if you scatter rocks or other items the player might collide or interact with.

Keep in mind the cost of creating full duplicates have a greater impact on performance compared to instancing. 

# Instancing enabled

**Use this node to render thousands of simple meshes, like grass for example**

This node only cares for the `MeshInstances`. All the scripts, colliders and other nodes will be ignored.
Internally, this creates a `MultiMeshInstance` instead of duplicating every nodes.

### What are MultiMesh nodes ?

MultiMeshes are used to lower the amount of draw calls through a technique called instancing.
If you have 10.000 items to render on screen, you can either duplicate it 10.000 times, 
resulting in 10.000 draw calls, or, you can create one MultiMesh, and it will result in a 
single draw call to the GPU which is much less expensive.

Internally, this node creates one MultiMesh per mesh you want to draw. If you have two variations of grass,
it will create two MultiMesh nodes, one for each.

### How does it impact performance ?

Performance wise, you could expect from a mid/high range graphic card (like an AMD Vega 56 or a Nvidia 1060) to support around 600k instances of a simple mesh made of 24 triangles before getting significant frame drops. Without using instancing, this number drops around 4k or less.
Of course, many, many parameters could influence these numbers, these are simply there to give you a rough idea of what to expect.


### Warning about Multimesh

In 3D rendering, there is a thing called **Frustum Culling**. Everything that's outside the camera's field of view will not be rendered to save GPU resources. However, if a tiny portion of the item is visible, the renderer have no choice but to render it completely and this is important with Multimesh nodes. 

Because it's a single draw call, the whole Multimesh is treated as a single object. Which means, **every** instances will be rendered even if only a single one of them is visible. If absolutely **no instances** are visible, then nothing gets rendered.

This is important because it means that using the Scatter node to cover a very large area will likely worsen the performance instead of improving it.

### Conclusion
If your plan is to cover your large open (or infinite) world with grass, this add-on will probably not fit. However, if your levels are on the smaller side, and you are hand authoring everything, this will definitely save you some precious time.


