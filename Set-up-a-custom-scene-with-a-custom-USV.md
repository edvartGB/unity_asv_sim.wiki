In this tutorial, we walk through the process of setting up a custom ocean scene with a custom USV!

### Create a new scene
In the project viewer, add a new scene in a directory of your choice:

![image](https://github.com/edvart-ros/unity_asv_sim/assets/94528774/ea34decc-49b8-4139-933f-9b2bb6c34bca)
### Add and customize the ocean
After opening your new scene, add an HDRP ocean in the scene Hierarchy:

![image](https://github.com/edvart-ros/unity_asv_sim/assets/94528774/b568dbba-420d-4826-844a-d9910c9398f4)

Your scene should now contain a beautiful, vast ocean:

<p align="center">
  <img src="https://github.com/edvart-ros/unity_asv_sim/assets/94528774/5f887bf3-b919-4b3c-9163-cff1af88c447" />
</p>

Add a Mesh Collider to the object, assign the physics mesh to it and enable Gizmos to visualize it in Unity:

![image](https://github.com/edvart-ros/unity_asv_sim/assets/94528774/b3f46746-c315-4629-adbb-ff0bc6951cb6)




Customize the ocean by changing the colors, distant wind speed etc. It's a good idea to turn the distant wind speed down.

Make sure *Script Interactions* is ticked in the object inspector. This is required for the Submersion and Buyoancy scripts to work, which will allow our custom USV to float in the water:

![image](https://github.com/edvart-ros/unity_asv_sim/assets/94528774/32efaa7e-35f2-40b2-b55a-a511c61868ed)

Next, add a "Sky and Fog Global Volume" to the scene. This is not required, but is a key feature in the High Definition Rendering Pipeline which allows for fine-tuning of the physically-based visual environment. It also lets u add things like volumetric clouds, fog, bloom and other post-processing. Read more about it [here](https://docs.unity3d.com/Packages/com.unity.render-pipelines.high-definition@17.0/manual/understand-volumes.html).

In this scene, I added some volumetric clouds and fog:
<p align="center">
  <img src="https://github.com/edvart-ros/unity_asv_sim/assets/94528774/adccc935-3393-4afb-bdfc-145cdc0ffb57" />
</p>

### Add your custom USV model
It's time to add our custom vehicle. For this section, you need a 3D mesh which represents the geometry of your vessel. The format of this mesh must be one that is supported by Unity, like .dae (Collada), .fbx or .obj. In most cases, meshes can be exported to one of these formats through CAD software or other 3D modelling software like Blender.

#### Setting up the visual mesh

In this case, I'm using a boat mesh from [free3d](https://free3d.com/3d-model/wakeboard-boat-v1--979173.html). Place the mesh file somewhere in your project and create a new Empty game object in the scene hierarchy.

![image](https://github.com/edvart-ros/unity_asv_sim/assets/94528774/c599435b-ccc7-4553-b664-ce0d28366ee9)


Next, add a Mesh Filter and a Mesh Renderer component to your custom USV game object. Set the mesh filter Mesh to your custom vehicle mesh and select a suitable material for the Mesh Renderer component. In this case, I am just using a default unity material, but you could create your own custom material in third party modelling software.

![image](https://github.com/edvart-ros/unity_asv_sim/assets/94528774/7e28d9f7-bdbd-4ab1-8377-ead192f99533)

Clearly, the orientation of the mesh is not what we expect. The Transform of the object is set to the world origin, but the mesh is not aligned with the world axes (x-right, y-up, z-forward). This can happen when exporting meshes between software with different conventions. These issues can cause headaches in the future, and there are hacky ways to fix it, like using dummy gameobjects to "undo" the conversion error.

![image](https://github.com/edvart-ros/unity_asv_sim/assets/94528774/ceff81c2-5f6e-4e9d-87a1-7377fd4c0a17)


By inspecting the mesh file, we can see that the model consists of 69 332 vertices. This is okay for real-time rendering, but its not something we want to iterate over on the CPU, which handles physics. For this reason, it's a good idea to prepare a secondary, low-resolution physics mesh.

### Fixing the mesh orientation and preparing the physics mesh
To align the orientation of the mesh with the Unity coordinate system convention, we can use [Blender](https://www.blender.org/download/).

After importing your mesh into blender, rotate the object such that it aligns with **Blender's** coordinate convention (X-right, Y-forward, Z-up):
![image](https://github.com/edvart-ros/unity_asv_sim/assets/94528774/2e92a9ef-f41e-4c2a-bbfe-bc03f9d2db99)

This will be our new visual mesh. Export the object, and make sure to set the forward and up axes to Unity's convention (Y-up, Z-forward):

![image](https://github.com/edvart-ros/unity_asv_sim/assets/94528774/95c10984-34a6-429a-932d-0408341a9935)

Place your new visual mesh somewhere in the unity project, and assign it to your game object. It should now be correctly aligned with the world axes:
![image](https://github.com/edvart-ros/unity_asv_sim/assets/94528774/6bf59613-ddcd-4cef-87ae-9fc9ecce15aa)

### Preparing the physics mesh
To calculate submersion and buoyancy, we need a simpler representation of the 3D object. This can also be done in Blender.

For this particular mesh, I chose to first take its [convex hull](https://docs.blender.org/manual/en/latest/modeling/meshes/editing/mesh/convex_hull.html):

![image](https://github.com/edvart-ros/unity_asv_sim/assets/94528774/1d3a20b1-33ed-4522-a37f-10e24e5ffeba)

We can then use the [Decimate](https://docs.blender.org/manual/en/latest/modeling/modifiers/generate/decimate.html) modifier to further simplify the geometry:

![image](https://github.com/edvart-ros/unity_asv_sim/assets/94528774/156cd48e-66c6-4e84-89c0-4e5f31ee647d)

The mesh now consists of 1 553 faces instead of 126 680! Export the mesh and store it in your Unity project. This will be the mesh used for intensive physics calculations.

In Unity, add a mesh collider and assign the custom physics mesh to it. For whatever reason, Unity recognized the mesh as *concave*, not convex. To fix this, we can check the "Convex" checkbox in the Mesh Collider component. Enable Gizmos to visualize it:

![image](https://github.com/edvart-ros/unity_asv_sim/assets/94528774/fce02b87-6103-4bbe-b3dc-553ec9032830)

If we now place a Cube with a Rigidbody component above the USV and hit Play, we should see the cube fall and collide with the USV:

https://github.com/edvart-ros/unity_asv_sim/assets/94528774/1c90d6f8-51e1-4b31-9bdb-254f794af108

This mesh is still quite complex, so unless you need very good collision checking, it's recommended that you create an even simpler mesh (if you even need collisions).

### Enabling physics
Currently, the USV acts as an immovable object. Let's enable physics by attaching a Rigidbody component to our USV game object! After adding the Rigidbody component, set some reasonable mass value and add some linear and angular damping. Also, check the "Automatic Tensor" box, unless you have informed data about the physical parameters of your custom vessel:

![image](https://github.com/edvart-ros/unity_asv_sim/assets/94528774/73b654e9-a66f-4ecd-b9d4-8c9401aa245a)

Hit play, and the vessel should start falling straight down. This is because have not added any components that take water physics into account yet.

Next, add a "Submersion" component. This is a custom script which determines which parts of the mesh are submerged in water based on the ocean state and a given triangle mesh. Assign your water surface to the "Water Surface" parameter and assign your physics mesh to the "Simplified Mesh" parameter .
The "Patch Size" parameter determines the size of the patch used to approximate the water height around the vessel. This patch will follow the boat, and it's size must be large enough such that the simplified mesh is always contained within it. The USV I'm using here is about 5 meters long, so I choose to set the patch size to 7. The "patch resolution" determines the accuracy of the submersion approximation. Here, i set it to 6, but you can play around with different values. The higher the value, the slower the simulation will run.

![image](https://github.com/edvart-ros/unity_asv_sim/assets/94528774/7693967e-f3b1-49f5-97ab-15a852edfe80)

To visualize the submersion script, check "Draw Patch" and "Draw Submerged". To temporarily stop the boat from falling, disable physics by checking "Is Kinematic" in itsrigidbody component. Also, make sure that "Read/Write" is enabled on your physics mesh. Otherwise, the submersion script wont be able to read the mesh geometry. Start the simulation and make sure Gizmos are enabled.

https://github.com/edvart-ros/unity_asv_sim/assets/94528774/ea76e2fe-8a1c-4b7e-9035-544b78aac107

As we can see, the submersion script is correctly determining the submerged parts of the vessel geometry, visualized by the green wireframe. The red grid represents the water patch used to approximate the water surface. All credit for this technique to [Jacques Kerner](https://www.gamedeveloper.com/author/jacques-kerner).


The final step is to add the Buoyancy component. This is a custom script that uses the result of the Submersion component to compute and apply a buoyancy force to the object. Simply add the buoyancy component, and start the simulation. Make sure to uncheck "Is Kinematic" in the rigidbody component.


https://github.com/edvart-ros/unity_asv_sim/assets/94528774/ce1248c6-d23c-4cda-9a08-5424f599231b



Voila! Our custom USV floats!
You might need to play with the mass, drag and center of gravity parameters to achieve an acceptable result.
For this model, I ended up with the following rigidbody parameters:
![image](https://github.com/edvart-ros/unity_asv_sim/assets/94528774/788d9186-b1f5-45fd-983e-51270d0125d4)


### What's next?

You should now have a floating vessel which reacts to the ocean state, but it's not quite ready for ASV development. What's missing is a suite of sensors, a propulsion system, and a way to communicate data to and from the simulator (with ROS!).
