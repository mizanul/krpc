# ROS (Robot Operating System)

A practical reference for developing, building, running, and debugging
robot applications with **ROS 1**. This document is platform-independent
and does not describe any robot-specific API.

## Table of contents

1.  Introduction
2.  ROS architecture
3.  Core concepts
4.  Installation and workspace setup
5.  Packages
6.  Nodes
7.  Topics and messages
8.  Services
9.  Actions
10. Parameters
11. Launch files
12. Coordinate frames and TF
13. Robot description (URDF)
14. Python development (`rospy`)
15. C++ development (`roscpp`)
16. Building a catkin workspace
17. Common commands
18. Debugging and visualization
19. Recommended package structure
20. Best practices
21. ROS 1 versus ROS 2
22. Resources

------------------------------------------------------------------------

## 1. Introduction

ROS is an open-source framework and ecosystem for building robot
software. Despite its name, ROS is not an operating system. It provides
middleware, libraries, tools, and conventions that help software
components communicate and work together.

ROS is used for mobile robotics, manipulation, autonomous navigation,
perception, mapping, simulation, multi-robot systems, aerospace
research, and robotics education.

## 2. ROS architecture

A ROS application is commonly composed of independent processes called
**nodes**. Nodes communicate using topics, services, and actions.

``` text
                 ROS Application
                       |
       +---------------+---------------+
       |               |               |
    Sensor          Controller       Planner
      Node             Node            Node
       |               |               |
       +-------- ROS communication ---+
                       |
                  ROS Master
                 (ROS 1 only)
                       |
                Logger / RViz
```

In ROS 1, the ROS Master provides node registration and discovery. Topic
data normally flows directly between publishers and subscribers after
discovery; the Master is not the data path for every message.

## 3. Core concepts

  -----------------------------------------------------------------------
  Concept                             Description
  ----------------------------------- -----------------------------------
  Node                                A running ROS process with a
                                      defined responsibility

  Topic                               A named channel for asynchronous
                                      message exchange

  Message                             A typed data structure

  Publisher                           Sends messages to a topic

  Subscriber                          Receives messages from a topic

  Service                             Synchronous request/response
                                      interface

  Action                              Goal-oriented interface with
                                      feedback, result, and cancellation

  Package                             Reusable unit of ROS software

  Parameter Server                    Shared configuration storage in ROS
                                      1

  TF                                  System for tracking coordinate
                                      frames and transformations

  rosbag                              Tool for recording and replaying
                                      ROS messages

  RViz                                Tool for visualizing robot data
  -----------------------------------------------------------------------

### Topics, services, and actions

Choose the communication pattern based on the task:

-   **Topics:** continuous or asynchronous data, such as camera images,
    odometry, and velocity commands.
-   **Services:** short request/response operations, such as resetting a
    subsystem or querying a value.
-   **Actions:** longer operations that need progress feedback, a final
    result, or cancellation, such as navigation or executing a task.

## 4. Installation and workspace setup

ROS 1 distributions are tied to particular operating-system releases.
Follow the official installation instructions for a supported
combination.

Source the installed ROS environment:

``` bash
source /opt/ros/<ros-distro>/setup.bash
```

Check the installation:

``` bash
echo "$ROS_DISTRO"
rosversion -d
which roscore
```

Start the ROS 1 master and supporting processes:

``` bash
roscore
```

Create and build a catkin workspace:

``` bash
mkdir -p ~/catkin_ws/src
cd ~/catkin_ws
catkin_make
source devel/setup.bash
```

For Bash, the ROS and workspace setup commands can be added to
`~/.bashrc`. Replace `<ros-distro>` with the installed distribution.

## 5. Packages

A ROS package groups related code, dependencies, interfaces, and
configuration.

Typical contents:

  File or directory   Purpose
  ------------------- -----------------------------------
  `package.xml`       Package metadata and dependencies
  `CMakeLists.txt`    Build configuration
  `src/`              C++ source files
  `include/`          C++ headers
  `scripts/`          Executable scripts, often Python
  `launch/`           Launch files
  `msg/`              Custom message definitions
  `srv/`              Custom service definitions
  `action/`           Custom action definitions
  `config/`           Configuration files
  `urdf/`             Robot description files

Create a package:

``` bash
cd ~/catkin_ws/src
catkin_create_pkg robot_application roscpp rospy std_msgs geometry_msgs
```

Find a package and inspect its dependencies:

``` bash
rospack find robot_application
rospack depends robot_application
```

## 6. Nodes

A node is an executable ROS process.

### Python node

Create `scripts/hello_node.py`:

``` python
#!/usr/bin/env python3
import rospy

def main():
    rospy.init_node('hello_node')
    rospy.loginfo('Hello from ROS')
    rospy.spin()

if __name__ == '__main__':
    main()
```

Make it executable and run it:

``` bash
chmod +x scripts/hello_node.py
rosrun robot_application hello_node.py
```

### C++ node

Create `src/hello_node.cpp`:

``` cpp
#include <ros/ros.h>

int main(int argc, char** argv)
{
    ros::init(argc, argv, "hello_node");
    ros::NodeHandle nh;

    ROS_INFO("Hello from ROS");
    ros::spin();

    return 0;
}
```

Add it to `CMakeLists.txt`:

``` cmake
add_executable(hello_node src/hello_node.cpp)
target_link_libraries(hello_node ${catkin_LIBRARIES})
add_dependencies(hello_node ${${PROJECT_NAME}_EXPORTED_TARGETS}
                 ${catkin_EXPORTED_TARGETS})
```

Build and run:

``` bash
cd ~/catkin_ws
catkin_make
source devel/setup.bash
rosrun robot_application hello_node
```

## 7. Topics and messages

A publisher sends typed messages to a topic. Subscribers receive those
messages.

### Python publisher

``` python
#!/usr/bin/env python3
import rospy
from std_msgs.msg import String

rospy.init_node('talker')
pub = rospy.Publisher('/chatter', String, queue_size=10)
rate = rospy.Rate(1)

while not rospy.is_shutdown():
    pub.publish(String(data='Hello from ROS'))
    rate.sleep()
```

### Python subscriber

``` python
#!/usr/bin/env python3
import rospy
from std_msgs.msg import String

def callback(msg):
    rospy.loginfo('Received: %s', msg.data)

rospy.init_node('listener')
rospy.Subscriber('/chatter', String, callback, queue_size=10)
rospy.spin()
```

Run publisher and subscriber in separate terminals:

``` bash
rosrun robot_application talker.py
rosrun robot_application listener.py
```

### Common message types

  Message                       Purpose
  ----------------------------- -------------------------------
  `std_msgs/String`             Text
  `std_msgs/Bool`               Boolean
  `std_msgs/Float64`            Floating-point value
  `geometry_msgs/Point`         3D point
  `geometry_msgs/Pose`          Position and orientation
  `geometry_msgs/PoseStamped`   Pose with timestamp and frame
  `geometry_msgs/Twist`         Linear and angular velocity
  `sensor_msgs/Image`           Image data
  `sensor_msgs/LaserScan`       Laser range data
  `nav_msgs/Odometry`           Odometry data

Inspect topics:

``` bash
rostopic list
rostopic info /chatter
rostopic type /chatter
rostopic echo /chatter
rostopic hz /chatter
```

Publish a test message:

``` bash
rostopic pub -r 1 /chatter std_msgs/String "data: 'Hello'"
```

### Custom messages

Create `msg/RobotStatus.msg`:

``` text
std_msgs/Header header
bool enabled
float64 battery_percentage
string operating_mode
```

Add message-generation dependencies to `package.xml` and configure
`CMakeLists.txt`:

``` cmake
find_package(catkin REQUIRED COMPONENTS
  roscpp rospy std_msgs message_generation
)

add_message_files(FILES RobotStatus.msg)
generate_messages(DEPENDENCIES std_msgs)

catkin_package(
  CATKIN_DEPENDS roscpp rospy std_msgs message_runtime
)
```

Declare the appropriate build and runtime dependencies in `package.xml`,
rebuild, and source the workspace:

``` bash
cd ~/catkin_ws
catkin_make
source devel/setup.bash
rosmsg show robot_application/RobotStatus
```

## 8. Services

A service has a request and response separated by `---`.

Example `srv/AddTwoInts.srv`:

``` text
int64 a
int64 b
---
int64 sum
```

### Python service server

``` python
#!/usr/bin/env python3
import rospy
from robot_application.srv import AddTwoInts, AddTwoIntsResponse

def handle_add(req):
    return AddTwoIntsResponse(sum=req.a + req.b)

rospy.init_node('add_two_ints_server')
rospy.Service('/add_two_ints', AddTwoInts, handle_add)
rospy.spin()
```

### Python service client

``` python
#!/usr/bin/env python3
import rospy
from robot_application.srv import AddTwoInts

rospy.init_node('add_two_ints_client')
rospy.wait_for_service('/add_two_ints')
add = rospy.ServiceProxy('/add_two_ints', AddTwoInts)
response = add(10, 20)
rospy.loginfo('Result: %d', response.sum)
```

Inspect and call services:

``` bash
rosservice list
rosservice info /add_two_ints
rossrv show robot_application/AddTwoInts
rosservice call /add_two_ints "a: 10 b: 20"
```

## 9. Actions

Actions are intended for operations that take time and need feedback, a
result, or cancellation. ROS 1 commonly uses `actionlib`.

An action definition has three sections:

``` text
# Goal
string target
---
# Result
bool success
string message
---
# Feedback
float64 progress
```

Save this as `action/ExampleTask.action`.

Action communication:

``` text
Client                    Server
  |                         |
  |-------- Goal ---------->|
  |<------- Feedback -------|
  |<------- Feedback -------|
  |                         |
  |<-------- Result --------|
```

Actions are useful for navigation, manipulation, docking, and mission
execution. For custom actions, configure action generation in
`CMakeLists.txt` using `add_action_files()` and `generate_messages()`,
and declare the required dependencies in `package.xml`.

## 10. Parameters

The ROS 1 Parameter Server stores shared configuration values.

``` bash
rosparam list
rosparam get /
rosparam get /robot_name
rosparam set /robot_name robot1
rosparam dump robot_config.yaml
rosparam load robot_config.yaml
```

Python example:

``` python
import rospy

rospy.init_node('parameter_example')
robot_name = rospy.get_param('~robot_name', 'robot1')
rospy.loginfo('Robot: %s', robot_name)
```

Private parameters (prefixed with `~`) are useful for node-specific
configuration.

## 11. Launch files

Launch files start and configure multiple nodes.

Example `launch/robot.launch`:

``` xml
<launch>
    <arg name="robot_name" default="robot1"/>

    <node pkg="robot_application"
          type="talker.py"
          name="talker"
          output="screen">
        <param name="robot_name" value="$(arg robot_name)"/>
    </node>

    <node pkg="robot_application"
          type="listener.py"
          name="listener"
          output="screen"/>
</launch>
```

Run it:

``` bash
roslaunch robot_application robot.launch
roslaunch robot_application robot.launch robot_name:=robot2
```

Launch files can also load YAML configuration, set parameters, include
other launch files, and configure namespaces and remappings.

## 12. Coordinate frames and TF

TF tracks relationships between coordinate frames over time.

Common frame names include:

-   `map`: global map
-   `odom`: locally continuous odometry
-   `base_link`: robot body
-   `base_footprint`: ground-projected robot body
-   `camera_link`: camera frame
-   `laser`: laser scanner frame

A typical frame tree:

``` text
map
 |
odom
 |
base_link
 |       \
laser   camera_link
```

Useful commands:

``` bash
rosrun tf view_frames
rosrun tf tf_echo base_link camera_link
```

Document frame names, parent/child relationships, axis directions,
units, timestamps, and orientation conventions for each robot. ROS
commonly uses meters, seconds, radians, and quaternions, but external
interfaces must be checked.

## 13. Robot description (URDF)

URDF (Unified Robot Description Format) describes robot links, joints,
geometry, and physical properties.

Minimal example:

``` xml
<?xml version="1.0"?>
<robot name="example_robot">
  <link name="base_link">
    <visual>
      <geometry>
        <box size="0.4 0.3 0.2"/>
      </geometry>
    </visual>
  </link>
</robot>
```

URDF is commonly used with `robot_state_publisher`,
`joint_state_publisher`, RViz, and simulation tools. URDF describes the
robot model; it does not by itself implement control or simulation
physics.

Validate a URDF:

``` bash
check_urdf robot.urdf
```

## 14. Python development (`rospy`)

`rospy` is the Python client library for ROS 1.

  API                          Purpose
  ---------------------------- -------------------------
  `rospy.init_node()`          Initialize a node
  `rospy.Publisher()`          Create a publisher
  `rospy.Subscriber()`         Subscribe to a topic
  `rospy.Service()`            Advertise a service
  `rospy.ServiceProxy()`       Create a service client
  `rospy.wait_for_service()`   Wait for a service
  `rospy.Rate()`               Control loop frequency
  `rospy.get_param()`          Read a parameter
  `rospy.set_param()`          Set a parameter
  `rospy.loginfo()`            Log information
  `rospy.spin()`               Keep the node active
  `rospy.is_shutdown()`        Check shutdown state

Typical loop:

``` python
rate = rospy.Rate(10)
while not rospy.is_shutdown():
    # Read state and perform application work.
    rate.sleep()
```

## 15. C++ development (`roscpp`)

`roscpp` is the C++ client library for ROS 1.

Common APIs:

  API                    Purpose
  ---------------------- -----------------------------
  `ros::init()`          Initialize ROS
  `ros::NodeHandle`      Access ROS interfaces
  `advertise()`          Create a publisher
  `subscribe()`          Create a subscriber
  `ros::ServiceServer`   Advertise a service
  `ros::ServiceClient`   Call a service
  `ros::Rate`            Control loop frequency
  `ros::spin()`          Process callbacks
  `ros::spinOnce()`      Process available callbacks
  `ros::ok()`            Check ROS state
  `ROS_INFO()`           Informational logging
  `ROS_WARN()`           Warning logging
  `ROS_ERROR()`          Error logging

## 16. Building a catkin workspace

Build all packages:

``` bash
cd ~/catkin_ws
catkin_make
```

Build one package:

``` bash
catkin_make --pkg robot_application
```

Install package dependencies where supported:

``` bash
rosdep install --from-paths src --ignore-src -r -y
```

After building:

``` bash
source ~/catkin_ws/devel/setup.bash
```

For a clean rebuild, remove the generated `build` and `devel`
directories and run `catkin_make` again.

## 17. Common ROS commands

  Command                       Purpose
  ----------------------------- ---------------------------------------------
  `roscore`                     Start ROS 1 master and supporting processes
  `rosnode list`                List active nodes
  `rosnode info <node>`         Inspect a node
  `rostopic list`               List topics
  `rostopic echo <topic>`       Display messages
  `rostopic info <topic>`       Inspect topic connections
  `rostopic hz <topic>`         Measure publishing frequency
  `rosmsg show <type>`          Display message definition
  `rosservice list`             List services
  `rosservice call <service>`   Call a service
  `rossrv show <type>`          Display service definition
  `rosparam list`               List parameters
  `roslaunch <pkg> <file>`      Launch an application
  `rosrun <pkg> <node>`         Run a node
  `rospack find <pkg>`          Locate a package
  `rosbag record`               Record ROS data
  `rosbag play`                 Replay recorded data

## 18. Debugging and visualization

### ROS graph

``` bash
rqt_graph
```

Shows nodes and their communication connections.

### RViz

``` bash
rosrun rviz rviz
```

RViz visualizes robot models, coordinate frames, laser scans, point
clouds, paths, and poses.

### rosbag

Record selected topics:

``` bash
rosbag record -O robot_test.bag /tf /odom /scan
```

Replay:

``` bash
rosbag play robot_test.bag
```

Inspect:

``` bash
rosbag info robot_test.bag
```

### Common problems

  -----------------------------------------------------------------------
  Problem                 Possible cause          Check
  ----------------------- ----------------------- -----------------------
  Cannot contact ROS      Master not running or   Check `roscore` and
  Master                  incorrect URI           `ROS_MASTER_URI`

  Package not found       Workspace not sourced   Source
                          or package not built    `devel/setup.bash`

  Topic has no messages   Publisher absent or     `rostopic info`
                          topic name differs      

  Message type mismatch   Incompatible            `rostopic type`
                          publisher/subscriber    
                          types                   

  Service unavailable     Server absent or        `rosservice list`
                          service name incorrect  

  TF lookup failure       Missing transform or    Inspect TF tree and
                          wrong frame             timestamps

  Python import failure   Environment not sourced Rebuild and source
                          or package not built    workspace
  -----------------------------------------------------------------------

## 19. Recommended package structure

``` text
catkin_ws/
└── src/
    └── robot_application/
        ├── CMakeLists.txt
        ├── package.xml
        ├── include/
        │   └── robot_application/
        ├── src/
        │   └── controller.cpp
        ├── scripts/
        │   ├── mission_node.py
        │   └── sensor_monitor.py
        ├── msg/
        ├── srv/
        ├── action/
        ├── launch/
        │   └── robot.launch
        ├── config/
        │   └── robot.yaml
        └── README.md
```

Keep nodes focused on clear responsibilities. Separate hardware drivers,
control logic, mission logic, and visualization where practical.

## 20. Best practices

1.  Use meaningful node, topic, service, action, and frame names.
2.  Separate application responsibilities into manageable nodes.
3.  Use topics for streams, services for request/response, and actions
    for long-running tasks.
4.  Check service responses, action results, timeouts, and shutdown
    conditions.
5.  Document message fields, units, coordinate frames, and behavior.
6.  Keep configuration in parameters or configuration files.
7.  Use launch files for repeatable application startup.
8.  Record test data with rosbag to reproduce problems.
9.  Test algorithms in simulation before physical deployment.
10. Apply robot-specific safety limits and operational procedures.
11. Declare dependencies and manage them consistently.
12. Version source code, configuration, and interface changes.

## 21. ROS 1 versus ROS 2

ROS 1 and ROS 2 share concepts but differ in APIs, discovery, build
systems, and tools.

  -----------------------------------------------------------------------
  Area                    ROS 1                   ROS 2
  ----------------------- ----------------------- -----------------------
  Python library          `rospy`                 `rclpy`

  C++ library             `roscpp`                `rclcpp`

  Build system            catkin                  ament

  Build tool              `catkin_make` /         `colcon`
                          `catkin build`          

  Discovery               ROS Master              DDS-based discovery

  Parameters              ROS Master Parameter    Node-based parameter
                          Server                  interfaces

  Actions                 `actionlib`             ROS 2 action APIs
  -----------------------------------------------------------------------

ROS 1 and ROS 2 code are not automatically interchangeable. Choose the
version required by the robot, drivers, and deployment environment.

## 22. Resources

-   [ROS 1 documentation](https://wiki.ros.org/)
-   [ROS tutorials](https://wiki.ros.org/ROS/Tutorials)
-   [ROS Index](https://index.ros.org/)
-   [ROS Answers](https://answers.ros.org/)
-   [ROS Enhancement Proposals
    (REPs)](https://www.ros.org/reps/rep-0000.html)
-   [ROS 2 documentation](https://docs.ros.org/)

------------------------------------------------------------------------

## License and attribution

Add the license, copyright notice, and third-party attributions
appropriate to the repository containing this documentation. Individual
ROS packages and dependencies may have their own licenses and
requirements.
