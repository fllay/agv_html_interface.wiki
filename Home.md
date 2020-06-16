###  &#x1F534; Global planer 
**File location:**

`pico linorobot_ws/src/linorobot/param/navigation/move_base_params.yaml`

**Detail descriptions**

<img width="836" alt="Screen Shot 2563-05-26 at 09 23 11" src="https://user-images.githubusercontent.com/3962267/82854466-b578de80-9f32-11ea-8100-40a1b8e13b74.png">


### &#x1F534;  How to tune `sim time`
**File location:**

`pico linorobot_ws/src/linorobot/param/navigation/base_local_planner_default_params.yaml`

**Detail descriptions**

<img width="819" alt="Screen Shot 2563-05-26 at 09 18 53" src="https://user-images.githubusercontent.com/3962267/82854290-2f5c9800-9f32-11ea-9eb3-46fba1bb66f1.png">

### &#x1F534;  Goal distance tolerance
**File location:**

`pico linorobot_ws/src/linorobot/param/navigation/base_local_planner_default_params.yaml`

**Detail descriptions**

<img width="818" alt="Screen Shot 2563-05-26 at 09 30 31" src="https://user-images.githubusercontent.com/3962267/82854764-9fb7e900-9f33-11ea-894e-3a88a0178237.png">

### &#x1F534;  Edit AMCL 
**File location:**

`pico linorobot_ws/src/linorobot/launch/include/amcl.launch `

**Detail descriptions**


<img width="1124" alt="Screen Shot 2563-05-26 at 09 10 22" src="https://user-images.githubusercontent.com/3962267/82853991-5ff00200-9f31-11ea-9f13-ab136d408d48.png">
<img width="818" alt="Screen Shot 2563-05-26 at 09 10 41" src="https://user-images.githubusercontent.com/3962267/82854000-641c1f80-9f31-11ea-9710-a3369f6f266b.png">
<img width="813" alt="Screen Shot 2563-05-26 at 09 26 52" src="https://user-images.githubusercontent.com/3962267/82854608-1e605680-9f33-11ea-856a-fa9e659253f9.png">
<img width="810" alt="Screen Shot 2563-05-26 at 09 26 59" src="https://user-images.githubusercontent.com/3962267/82854614-21f3dd80-9f33-11ea-8d99-552828bbb093.png">


### &#x1F534;  Laser scan location
**File location:**

`pico linorobot_ws/src/linorobot/launch/include/laser.launch` 

**Detail descriptions**

<img width="800" alt="Screen Shot 2563-05-26 at 09 42 39" src="https://user-images.githubusercontent.com/3962267/82855368-55d00280-9f35-11ea-9a44-7a2b1ba47d15.png">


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