
## 5. Familiarize yourself with the Unity environment
The minimal demo scene consists of a set of "Game Object" which can be seen in the project hierarchy. Each game object has a "Transform" describing their pose, and "Components" are added to game objects to make them do things. 
You can also use game objects to structure your scene. In this scene, "Boats" is an empty game object which simply groups all the boats in the scene together. Further, the WAM-V vessel has several child objects which makes development and customization more convenient:

![image](https://github.com/edvart-ros/unity_asv_sim/assets/94528774/81155646-4244-45c2-9db4-652f86a41cec)

Select the WAM-V in the scene hierarchy and have a look at its components in the inspector:

![image](https://github.com/edvart-ros/unity_asv_sim/assets/94528774/5a493aa0-ebe5-416c-87a9-66db0edefa46)

Some of these are built-in Unity components, and some are custom scripts written specifically for this project:

### Transform
This component simply holds the pose of the object, relative to the world origin or parent game object (the "Boats" game object in this case).
Keep in mind that Unity uses a left-handed, y-up coordinate system (see [docs](https://docs.unity3d.com/Manual/QuaternionAndEulerRotationsInUnity.html)), which is different from most conventions in robotics. The "scale" component of the transform mostly affects the 3d geometry of the game object, and affects all child objects.


### Mesh filter, Mesh Renderer and Mesh collider 
These are built-in Unity components that hold the object's 3D geometry, defines visual properties and enables collisions with other objects.
The Mesh Filter holds the actual 3d geometry (collada, fbx, obj ... ), while the Mesh Renderer holds the material, which defines how the object is rendered (color, lighting etc.). The mesh collider holds the mesh used for geometry, which **must be convex**. The WAM-V is non-convex, so we cannot use the visual mesh. Thankfully, the mesh collider component can automatically convexify meshes:


<p align="center">
  <a href="https://github.com/edvart-ros/unity_asv_sim/assets/94528774/f24f1baa-604f-4e78-abf6-4a54340751db">
    <img src="https://github.com/edvart-ros/unity_asv_sim/assets/94528774/f24f1baa-604f-4e78-abf6-4a54340751db" alt="wireframe" width="800"/>
  </a>
  <br>
  <em>The green wireframe shows the convexified collision mesh</em>
</p>



### RigidBody
The Rigidbody component is another built-in component which defines the basic physical characteristics of the object, used by Unity's physics backend (PhysX).

<p align="center">
  <a href="https://github.com/edvart-ros/unity_asv_sim/assets/94528774/6e969a2a-a325-4b45-8548-2ffd7aad4d34">
    <img src="https://github.com/edvart-ros/unity_asv_sim/assets/94528774/6e969a2a-a325-4b45-8548-2ffd7aad4d34" alt="rigidbody" width="800"/>
  </a>
  <br>
  <em>WAM-V Rigidbody component</em>
</p>

Here, we define the physical properties of the rigid body, such as mass and center of gravity. We can also add "Drag" and "Angular Drag" to dampen the motion of the object. In the demo scene, these are used as the **only** damping forces on the vessel. In other words, the demo scene does not include any physically-based hydrodynamics. Still, the simple damping can be good enough for many applications.

Try starting the simulator, and changing the mass of the WAM-V to something high, like 2000 (kg). You should see the WAM-V slowly sink into the ocean!

<p align="center">
  <a href="https://github.com/edvart-ros/unity_asv_sim/assets/94528774/f04cbe38-b562-45e4-9656-bdd7842bf713">
    <img src="https://github.com/edvart-ros/unity_asv_sim/assets/94528774/f04cbe38-b562-45e4-9656-bdd7842bf713" alt="sinking" width="800"/>
  </a>
  <br>
  <em></em>
</p>


The remaining components are custom scripts, written specifically for ASV simulation. `Submersion` and `Buoyancy` are required to make the WAM-V float, and `Ship Controller` enables keyboard controls of the WAM-V.

There are many more scripts set up in this scene, and in the project, and it's a good idea to have a look at what they do. Keep in mind that Unity has rich documentation on game objects, components, scripts and so on, so feel free to check the [docs](https://docs.unity.com/) if something is unclear.
