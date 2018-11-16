# Background
This tutorial is mostly to add some additional information for recording point cloud data from the kinect v2. The original [tutorial](http://wiki.ros.org/openni_launch/Tutorials/BagRecordingPlayback) covers most of the crucial information. Specifically, this tutorial uses the [iai_kinect2](https://github.com/code-iai/iai_kinect2) package to connect with the actual hardware and record data. 

# Required components
- [rosbag](http://wiki.ros.org/rosbag)
- [kinect v2](http://www.xbox.com/en-US/xbox-one/accessories/kinect)
- [iai_kinect2](https://github.com/code-iai/iai_kinect2)

# Kinect v2
The main differences between the previous tutorial and the kinect v2 using the `iai_kinect2` [package](https://github.com/code-iai/iai_kinect2) are the topics that are recorded and the launch files called when playing back. However, the underlying package for both remains the same [depth_image_proc](http://wiki.ros.org/depth_image_proc). This package can take in depth images and generate point clouds (as well as a plethora of other functionalities)

# Recording
As the prior [tutorial](http://wiki.ros.org/openni_launch/Tutorials/BagRecordingPlayback) indicates, recording the actual point cloud is extremely inefficient. It is currently not possible to record the raw point cloud at the full speed (30Hz) due to disk write speeds. As a result we record the depth map and information about the camera and regenerate the point clouds using this data.

For the kinect v2, there are several different point clouds that are published. Details can be found in the `iai_kinect2` wiki [page](https://github.com/code-iai/iai_kinect2/tree/master/kinect2_bridge). `iai_kinect2` publishes out three different point clouds (hd, sd, and qhd). For this tutorial, we'll just cover using qhd data. Recording/playing back data for hd and sd are identical (just add more topics and nodelets)

## Data compression
In order for `depth_image_proc` to generate point clouds, we will need the uncompressed data. However, using the compressed topics saves significant amounts of space. From some very quick tests, the difference between compressed and uncompressed for 30 seconds of data results in 2gb vs. 300mb of data. Below, this tutorial will describe how to uncompress the data for playback.

## TF
The `\tf` topic is necessary because the point clouds needs to know the relative transform between the point cloud and the camera. However, there are several ways to record this. While you can actually record the raw `tf` tree, this tutorial records the joint states and regenerates the `tf` tree.

## Topics
**This tutorial assumes the base name of the sensor is just `kinect`**. Therefore the topics you'll need to record are:

- `/kinect/qhd/camera_info`
- `/kinect/qhd/image_color_rect/compressed`
- `/kinect/qhd/image_depth_rect/compressed`
- some form of `tf` or `joint_states`

## Actual recording
1. Start the `iai_kinect2` topics using `kinect_bridge`. 
2. Record the topics using rosbag
  - `rosbag record /kinect/qhd/camera_info /kinect/qhd/image_color_rect/compressed /kinect/qhd/image_depth_rect/compressed joint_states -O kinect_data.bag`

For more details see the basic tutorial

## Playing back the data
The basic tutorial covers this pretty well, however, it calls the launch files specific to openni and is not off the bat compatible with `iai_kinect2`. For more details on the components necessary (sim flags, etc.) please see the original tutorial. Below is the raw roslaunch file that is necessary to playback the recorded bag file assuming the topics listed above in this tutorial. Also, don't forget that when playing back the bag file to use the `--clock` flag.

    <?xml version="1.0"?>
    <launch>
        <!-- Setup simulation time to use for rosbag -->
        <param name="use_sim_time" value="true"/>

        <!-- Load the robot description file onto rosparam -->
        <param name="robot_description" command="$(find xacro)/xacro.py '$(find vector_description)/urdf/vector.urdf.xacro'" />

        <!-- Start the robot state publisher -->
        <node pkg="robot_state_publisher" type="robot_state_publisher" name="robot_state_publisher">
          <param name="publish_frequency" type="double" value="100.0" />
          <param name="tf_prefix" type="string" value="" />
        </node>

        <!-- Pulled from iai_kinect2 kinect2_bridge -->
        <arg name="base_name"         default="kinect"/>
        <arg name="queue_size"        default="5"/>
        <arg name="machine"           default="localhost"/>
        <arg name="nodelet_manager"   default="$(arg base_name)"/>
        <arg name="start_manager"     default="true"/>
        <arg name="use_machine"       default="true"/>
        <arg name="respawn"           default="true"/>

        <!-- Start nodelet manager -->
        <machine name="localhost" address="localhost" if="$(arg use_machine)"/>
        <node pkg="nodelet" type="nodelet" name="$(arg nodelet_manager)" args="manager"
           if="$(arg start_manager)" machine="$(arg machine)" output="screen"/>
  
        <!-- Generate qhd point cloud (960 x 540) -->
        <node pkg="nodelet" type="nodelet" name="$(arg base_name)_points_xyzrgb_qhd" machine="$(arg machine)"
           args="load depth_image_proc/point_cloud_xyzrgb $(arg nodelet_manager)" respawn="$(arg respawn)">
          <remap from="rgb/camera_info"             to="$(arg base_name)/qhd/camera_info"/>
          <remap from="rgb/image_rect_color"        to="$(arg base_name)/qhd/image_color_rect"/>
          <remap from="depth_registered/image_rect" to="$(arg base_name)/qhd/image_depth_rect"/>
          <remap from="depth_registered/points"     to="$(arg base_name)/qhd/points"/>
          <param name="queue_size" type="int" value="$(arg queue_size)"/>
        </node>

        <!-- Republish the compressed images out -->
        <node name="republish_color" type="republish" pkg="image_transport" output="screen" args="compressed in:=/kinect/qhd/image_color_rect raw out:=/kinect/qhd/image_color_rect" />
        <node name="republish_depth" type="republish" pkg="image_transport" output="screen" args="compressed in:=/kinect/qhd/image_depth_rect raw out:=/kinect/qhd/image_depth_rect" />

    </launch>