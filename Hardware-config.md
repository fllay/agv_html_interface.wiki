### &#x1F534;  Install Sick Lidar

First, git clone ROS Sick scan 

`cd /home/pi/linorobot_ws/src`

`git clone https://github.com/SICKAG/sick_scan.git`

`cd ..`

Install sick scan package

`catkin_make`

Copy the launch file to Linorobot package

`cp ~/linorobot_ws/src/sick_scan/launch/sick_tim_5xx.launch  ~/linorobot_ws/src/linorobot/launch/include/lidar/`

`cd /home/pi/linorobot_ws/src/linorobot/launch/include/lidar/`

Edit the launch file to change the IP address and frame_id

`pico sick_tim_5xx.launch`


```xml
<launch>
    <arg name="hostname" default="192.168.0.1"/>
    <arg name="cloud_topic" default="cloud"/>
    <arg name="frame_id" default="cloud"/>
    <node name="sick_tim_5xx" pkg="sick_scan" type="sick_generic_caller" respawn="false" output="screen">
        <!--<param name="robot_description" command="$(find xacro)/xacro.py '$(find sick_scan)/urdf/example.urdf.xacro'" />-->
        <param name="scanner_type" type="string" value="sick_tim_5xx"/>
        <!-- -135° -->
        <param name="min_ang" type="double" value="-2.35619449"/>
        <!-- 135° -->
        <param name="max_ang" type="double" value="2.35619449"/>
        <param name="use_binary_protocol" type="bool" value="true"/>
        <param name="range_max" type="double" value="100.0"/>
        <param name="intensity" type="bool" value="True"/>
        <param name="hostname" type="string" value="$(arg hostname)"/>
        <param name="cloud_topic" type="string" value="$(arg cloud_topic)"/>
        <param name="frame_id" type="str" value="$(arg frame_id)"/>
        <param name="port" type="string" value="2112"/>
        <param name="timelimit" type="int" value="5"/>
        <param name="sw_pll_only_publish" type="bool" value="true"/>
    </node>
</launch>
```


Change  
```xml 
<arg name="hostname" default="192.168.0.1"/>
``` 
to SICK IP address

Change 

```xml 
<arg name="frame_id" default="cloud"/> 
``` 
to 

```xml  
<arg name="frame_id" default="laser"/> 
```

Save file. Then edit laser scan launch file laser.launch

`pico /home/pi/linorobot_ws/src/linorobot/launch/include/laser.launch`

```xml
<launch>
    <!-- Run Linorobot compatible laser drivers. Takes reference from env var LINOLIDAR. ie. export LINOLIDAR=xv11 -->
    <include file="$(find linorobot)/launch/include/lidar/$(env LINOLIDAR).launch" />

    <!-- Publish static transform of the laser. Define your sensor offset here -->
    <node pkg="tf2_ros" type="static_transform_publisher" name="base_link_to_laser" args="-0.015 0 0.15 0 0 0  /base_link /laser"/>
</launch>

```

Change to 


```xml
<launch>
    <!-- Run Linorobot compatible laser drivers. Takes reference from env var LINOLIDAR. ie. export LINOLIDAR=xv11 -->
    <!--<include file="$(find linorobot)/launch/include/lidar/$(env LINOLIDAR).launch" />-->
    <include file="$(find linorobot)/launch/include/lidar/sick_tim_5xx.launch" />
    <!-- Publish static transform of the laser. Define your sensor offset here -->
    <node pkg="tf2_ros" type="static_transform_publisher" name="base_link_to_laser" args="-0.015 0 0.15 0 0 0  /base_link /laser"/>
</launch>
```

Reboot 