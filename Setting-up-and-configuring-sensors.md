This project comes packaged with a few scripts that simulate common sensors typically used for ASV applications. In this tutorial, you will learn how to set up and configure these sensors, and how they work. As a base, we will use the scene we set up in the [Custom ASV tutorial](https://github.com/edvart-ros/unity_asv_sim/wiki/Set-up-a-custom-scene-with-a-custom-USV).

The resulting scene is included in this repository, but you are encouraged to start with a blank scene and your own USV model!

All sensors discussed in this tutorial publish ROS/ROS 2 messages. It is therefore assumed that you have verified your [ROS-Unity connection](https://github.com/edvart-ros/unity_asv_sim/wiki/Set-up-and-validate-ROS-connection). The included Demo scene has pre-configured sensors which you can use as a reference and to validate your ROS-Unity configuration.

Remember that setting `frame_id` names that correspond with the URDF representation of your vehicle is crucial for ROS integration. 

## IMU Sensor
The IMU sensor is a simple sensor which publishes [sensor_msgs/Imu](http://docs.ros.org/en/noetic/api/sensor_msgs/html/msg/Imu.html) on a given topic. It simply reads the state of the given rigidbody, converts to ROS coordinates and publishes the data onto a given topic at some desired frequency.

Add and empty "IMU" game object to your ASV, and assign the IMU component to it. Attaching sensor components to individual child game objects can be useful when you want to match the Unity representation of your ASV with a [URDF](http://wiki.ros.org/urdf) file.

Configure the topic name, frame id and publish rate.

**Note:** This sensor requires that the game object has a Rigidbody component.

![image](https://github.com/edvart-ros/unity_asv_sim/assets/94528774/8131eb90-84a7-4568-b525-4875a7b17522)

## Odometry
The Odometry component is another simple script that publishes the transform of the game object as a [nav_msgs/Odometry](http://docs.ros.org/en/noetic/api/nav_msgs/html/msg/Odometry.html) message. This can be useful when designing controllers or using navigation packages in ROS.
Add the component to the game object you would like to track.

**Note:** This sensor requires that the game object has a Rigidbody component.

![image](https://github.com/edvart-ros/unity_asv_sim/assets/94528774/bb841205-5875-4050-ae54-f03d9e32d36c)


## 2D/3D LiDAR
The project supports 2D and 3D LiDAR sensors which publish [sensor_msgs/LaserScan](http://docs.ros.org/en/noetic/api/sensor_msgs/html/msg/LaserScan.html) and [sensor_msgs/PointCloud2](http://docs.ros.org/en/noetic/api/sensor_msgs/html/msg/PointCloud2.html) messages, respectively.

Create a new "lidar" game object as a child to your custom USV object. Place the lidar where you'd like, and assign a "Lidar 2D" component to it. Here, I also added a mesh filter/renderer with a Cube mesh, to represent the physical lidar sensor.The 2D lidar parameters can be modified (FOV, resolution etc.) and the rayscan be drawn by checking the "Draw Rays" checkbox:

![image](https://github.com/edvart-ros/unity_asv_sim/assets/94528774/5df4bb9b-df28-4368-b814-4320fbb788d8)

For the LiDAR to actually hit something, place some objects around the vessel. Then, start the simulator, and enable gizmos:
![image](https://github.com/edvart-ros/unity_asv_sim/assets/94528774/ef1e9e65-bdc2-45d7-bf30-6d846469fff7)


Disable the 2D LiDAR, and try adding a "Lidar 3D" component. Your lidar game object will now act as a 3D lidar. Again, the rays can be visualized by checking "Draw Rays" and enabling gizmos:
![image](https://github.com/edvart-ros/unity_asv_sim/assets/94528774/fa6590e0-2365-412a-98c9-e138660f785b)



## RGB Camera
The RGB Camera sensor component works by using the built-in [Camera](https://docs.unity3d.com/ScriptReference/Camera.html) component. To read back and publish the data captured by this camera sensor, the camera must be configured to render to a [RenderTexture](https://docs.unity3d.com/ScriptReference/RenderTexture.html). The custom RGB camera sensor component will then read this texture (image) from the GPU and publish it onto the ROS network.

First, add a new empty game object to your USV. This will be the geometric position of the camera sensor. Next add a "Camera" component to the object:

![image](https://github.com/edvart-ros/unity_asv_sim/assets/94528774/a3e69f7e-43a8-49d7-9f27-378fa335a899)

As mentioned, we need to configure this camera to render to a RenderTexture. Create a new RenderTexture somewhere in your project. This asset will store the RGB images captured by the sensor camera. Set the Color format to R8G8B8A8_SRGB:

![image](https://github.com/edvart-ros/unity_asv_sim/assets/94528774/4da4c3ef-b685-4295-a691-0e3e1822ed87)

 Cameras in HDRP are highly configurable, so feel free to play around with the settings! Read more about the capabilities of HDRP cameras [here](https://docs.unity3d.com/Packages/com.unity.render-pipelines.high-definition@14.0/manual/HDRP-Camera.html#PhysicalCamera).

Finally, add a "Ros Camera Async" component to your object. Set the "Rgb Render Texture" to the render texture you created earlier, and configure the topic name, frame ID and publishing frequency as you wish:

![image](https://github.com/edvart-ros/unity_asv_sim/assets/94528774/949a855e-c204-40e1-af5c-3213b0941001)

This component tells Unity that the Camera component should render to the texture you created. Running the simulator, you should see that the render texture is populated with an image from the perspective of the camera:

![image](https://github.com/edvart-ros/unity_asv_sim/assets/94528774/3b2e9b5f-3652-4ee4-bdea-76aa36e3f8ac)

This component will also publish the image contents of the render texture onto the ROS network as [sensor_msgs/Image](http://docs.ros.org/en/noetic/api/sensor_msgs/html/msg/Image.html) messages.


## Depth Camera
The Depth Camera script works similarly to the RGB Camera. Again, we need to create a new render texture to hold the depth image data. This texture will store the "eye space depth" as float32 values, in meters. Therefore, we need to set the format of the render texture to "R32_SFloat", a single-channel, 32-bit signed float texture:
![image](https://github.com/edvart-ros/unity_asv_sim/assets/94528774/835c32b4-1116-46ff-ae51-90fb2d762d9e)

Add the "Ros Depth Camera Async" component to your camera game object. Set the "Depth Render Texture" to your newly created single-channel render texture and start the simulator. If your scene has any solid geometry in it, you should see the render texture now populated with a depth image:

![image](https://github.com/edvart-ros/unity_asv_sim/assets/94528774/99abdb58-c46f-44da-9745-7f13274a9f20)

Behind the scenes, this script sets up a [Custom Pass Volume](https://docs.unity3d.com/Packages/com.unity.render-pipelines.high-definition@10.5/manual/Custom-Pass-Volume-Workflow.html) with a "custom pass" that renders a depth texture from the perspective of the camera into the "color buffer" of the render texture we created. This color buffer is read out from the GPU by the custom script, and published onto the ROS network as [sensor_msgs/Image](http://docs.ros.org/en/noetic/api/sensor_msgs/html/msg/Image.html) messages.

## Camera Info
To publish camera info (used for depth clouds, rectification, visualization), add the "Camera Info" component:

![image](https://github.com/edvart-ros/unity_asv_sim/assets/94528774/b1eac9f8-96fa-4657-a7ab-31c2d667a893)

This script extracts camera parameters and publishes [sensor_msgs/CameraInfo](http://docs.ros.org/en/noetic/api/sensor_msgs/html/msg/CameraInfo.html) messages.

## Clock
To keep track of and inform ROS about the simulation time, add a "ROS Clock" component to some object in the scene. This will publish the unity simulation time onto the clock topic. By setting `use_sim_time` to `true` when launching your ROS nodes, they will use this time instead of the system time.

## Visualizing the sensor data in RViz
We can now visualize the sensor data published by the simulator in RViz. For RViz to correctly interpret the data being published by the simulator, a description of the robot and its links is required. This is usually provided by writing a URDF file and using `robot_state_publisher` to publish the robot description. Read more about how to do this [here](https://docs.ros.org/en/iron/Tutorials/Intermediate/URDF/Using-URDF-with-Robot-State-Publisher.html).

For this simple demonstration, I wrote the following URDF file:

```xml
<?xml version="1.0" ?>
<robot name="my-custom-usv">

  <link name="base_link"/>
  <link name="imu_link"/>
  <link name="lidar_link"/>
  <link name="camera_link"/>
  <link name="camera_link_optical_frame"/>

  <joint name="imu_joint" type="fixed">
    <parent link="base_link"/>
    <child link="imu_link"/>
    <origin rpy="0 0 0" xyz="0 0 0"/>
  </joint>

  <joint name="lidar_joint" type="fixed">
    <parent link="base_link"/>
    <child link="lidar_link"/>
    <origin rpy="0 0 0" xyz="2.3 0 0.6"/>
  </joint>

  <joint name="camera_joint" type="fixed">
    <parent link="base_link"/>
    <child link="camera_link"/>
    <origin rpy="0 0 0" xyz="0.7 0 0.8"/>
  </joint>
  
  <joint name="camera_optical_joint" type="fixed">
    <parent link="camera_link"/>
    <child link="camera_link_optical_frame"/>
    <origin rpy="-1.5708 0 -1.5708" xyz="0 0 0"/>
  </joint>

</robot>
```

It only contains the basic links that we set as our `frame_id`s in our Unity sensor components. I also defined their positions and rotations such that they align with how they are placed in the simulator. This was done by hand, keeping in mind the different coordinate conventions of ROS and Unity. Since we defined our sensor objects as children of the USV object, this conversion is simple. 

For example, the transform of my lidar object in unity is:

![image](https://github.com/edvart-ros/unity_asv_sim/assets/94528774/1ef8634e-a8ca-40ba-bfac-c7c39cf4f6d6)

Which corresponds to the following block in the URDF:

```xml
  <joint name="lidar_joint" type="fixed">
    <parent link="base_link"/>
    <child link="lidar_link"/>
    <origin rpy="0 0 0" xyz="2.3 0 0.6"/>
  </joint>
```

Using a simple launch file, we can publish the description of our robot and open RViz2 for visualization:

```python
import os
from ament_index_python.packages import get_package_share_directory
from launch import LaunchDescription
from launch_ros.actions import Node

def generate_launch_description():
    urdf_file_name = 'urdf/my_custom_usv.urdf'
    urdf = os.path.join(
        get_package_share_directory('asv_description'),
        urdf_file_name)
    with open(urdf, 'r') as infp:
        robot_desc = infp.read()

    # Common parameters for all nodes
    common_params = [{'use_sim_time': True, 'robot_description': robot_desc}]

    return LaunchDescription([
        Node(
            package='robot_state_publisher',
            executable='robot_state_publisher',
            name='robot_state_publisher',
            output='screen',
            parameters=common_params,
            arguments=[urdf]),

        Node(
            package='rviz2',
            executable='rviz2',
            name='rviz2',
            output='screen',
            parameters=common_params),
    ])
```

Finally, we can add some of our sensor topics in RViz and visualize their output:

![image](https://github.com/edvart-ros/unity_asv_sim/assets/94528774/7de39d63-545e-4dfd-81be-5ac5dd92e279)

Here, I visualize the image output of the RGB/D camera sensor, the 3d pointcloud produced by our Lidar sensor, and a 3D colored depth cloud, which combines the depth and RGB output of the camera using the info provided through the camera info topic!


