This project comes packaged with a few scripts that simulate common sensors typically used for ASV applications. In this tutorial, you will learn how to set up and configure these sensors, and how they work. As a base, we will use the scene we set up in the [Custom ASV tutorial](https://github.com/edvart-ros/unity_asv_sim/wiki/Set-up-a-custom-scene-with-a-custom-USV).

All sensors discussed in this tutorial publish ROS/ROS 2 messages. It is therefore assumed that you have verified your [ROS-Unity connection](https://github.com/edvart-ros/unity_asv_sim/wiki/Set-up-and-validate-ROS-connection). The included Demo scene has pre-configured sensors which you can use as a reference and to validate your ROS-Unity configuration.

## IMU Sensor
The IMU sensor is a simple sensor which publishes [sensor_msgs/Imu](http://docs.ros.org/en/noetic/api/sensor_msgs/html/msg/Imu.html) on a given topic. It simply reads the state of the given rigidbody, converts to ROS coordinates and publishes the data onto a given topic at some desired frequency.

Add and empty "IMU" game object to your ASV, and assign the IMU component to it. Attaching sensor components to individual child game objects can be useful when you want to match the Unity representation of your ASV with a [URDF](http://wiki.ros.org/urdf) file.

Configure the topic name, frame id and publish rate.

**Note:** This sensor requires that the game object has a Rigidbody component.

![image](https://github.com/edvart-ros/unity_asv_sim/assets/94528774/8131eb90-84a7-4568-b525-4875a7b17522)

## Odometry
## 2D/3D LiDAR
## RGB Camera
## Depth Camera



