# JAXA Int-Ball2 ROS API

**STEMX365 \| Space Robotics Education and Research Platform**

This document describes the ROS 1 integration layer used by STEMX365
projects to communicate with the JAXA Int-Ball2 interface, execute
student missions, monitor mission progress, and report checkpoint
completion.

> **Implementation note:** This README documents the package and
> interface names visible in the STEMX365 Int-Ball2 application code.
> Exact message fields, service request fields, topic names, action goal
> fields, and status constants must be verified against the ROS message
> definitions installed in the target environment. Do not assume that
> illustrative placeholders below are part of the JAXA API.

------------------------------------------------------------------------

## 1. Overview

The STEMX365 Int-Ball2 ROS API provides an application-facing layer for
student-developed robot missions. A typical mission application:

1.  Initializes a ROS node.
2.  Waits for the mission-control services and action servers.
3.  Starts or confirms the mission.
4.  Sends robot-control goals through the Int-Ball2 command action
    interface.
5.  Monitors robot state and mission progress.
6.  Detects and reports checkpoint completion.
7.  Stops or finishes the student application cleanly.

The API uses ROS communication primitives:

  -----------------------------------------------------------------------
  ROS primitive                       Purpose
  ----------------------------------- -----------------------------------
  Topic                               Asynchronous publication and
                                      subscription of robot or
                                      application data

  Service                             Synchronous request/response
                                      operations

  Action                              Long-running operations with goal,
                                      feedback, and result

  Message                             Typed data exchanged through
                                      topics, services, and actions
  -----------------------------------------------------------------------

## 2. ROS packages and interfaces

The following package names appear in the STEMX365 Int-Ball2 application
integration.

  --------------------------------------------------------------------------
  Package                 Known interface            Role
  ----------------------- -------------------------- -----------------------
  `platform_msgs`         `UserLogic`                Student/user
                                                     application logic
                                                     message

  `platform_msgs`         `StopProcessingUserNode`   Service interface for
                                                     stopping user-node
                                                     processing

  `ib2_msgs`              `CtlCommandAction`         Int-Ball2 control
                                                     action

  `ib2_msgs`              `CtlCommandGoal`           Goal type associated
                                                     with the control action

  `ib2_msgs`              `CtlStatusType`            Control status
                                                     type/constants

  `krpc_ib2_msgs`         `MissionStart`             Mission-start service

  `krpc_ib2_msgs`         `MissionFinished`          Mission-finished
                                                     service

  `krpc_ib2_msgs`         `CheckPoints`              Checkpoint-related
                                                     service

  `krpc_ib2_msgs`         `CheckpointPassedAction`   Checkpoint-passed
                                                     action

  `krpc_ib2_msgs`         `CheckpointPassedGoal`     Goal type associated
                                                     with checkpoint
                                                     reporting
  --------------------------------------------------------------------------

The exact fields and constants are environment-specific. Inspect the
installed definitions before constructing requests or goals.

### 2.1 Inspect installed interfaces

Run these commands in a sourced ROS environment:

``` bash
# List available ROS packages
rospack list | grep -E '^(platform_msgs|ib2_msgs|krpc_ib2_msgs) '

# Inspect message definitions
rosmsg show platform_msgs/UserLogic
rosmsg show ib2_msgs/CtlStatusType

# Inspect service definitions
rossrv show platform_msgs/StopProcessingUserNode
rossrv show krpc_ib2_msgs/MissionStart
rossrv show krpc_ib2_msgs/MissionFinished
rossrv show krpc_ib2_msgs/CheckPoints

# Inspect action definitions
rostopic list | grep -E 'action|status|feedback|result'
```

For action definitions, locate the generated `.action` source files in
the relevant package, or inspect the package source repository. An
action is commonly exposed at runtime through goal, cancel, status,
feedback, and result topics.

## 3. ROS environment

The code examples in this document assume ROS 1 and `rospy`/`roscpp`,
consistent with the ROS 1 headers and Python imports used by the
application.

Source the ROS installation and workspace before running commands:

``` bash
source /opt/ros/<ros-distro>/setup.bash
source ~/catkin_ws/devel/setup.bash
```

Replace `<ros-distro>` and the workspace path with the values used by
the deployment.

Check the ROS environment:

``` bash
echo "$ROS_DISTRO"
echo "$ROS_MASTER_URI"
rostopic list
rosnode list
```

The ROS master, Int-Ball2 bridge, mission services, and required action
servers must be available before a student mission is started.

## 4. API communication model

### 4.1 Mission lifecycle

A mission application should follow a controlled lifecycle:

``` text
Initialize ROS node
       |
       v
Wait for required services and action servers
       |
       v
Start mission
       |
       v
Execute robot-control actions
       |
       v
Monitor state and checkpoint conditions
       |
       v
Report checkpoint completion
       |
       v
All mission objectives complete?
       |                 |
      No                Yes
       |                 |
       +--> Continue     v
                   Finish mission
                         |
                         v
                  Stop user processing
                         |
                         v
                     Exit node
```

The actual order and required calls must follow the competition/runtime
contract. In particular, verify whether mission completion and user-node
stopping are separate operations in the deployed environment.

### 4.2 Mission start service

**Interface:** `krpc_ib2_msgs/MissionStart`

Purpose:

-   Request mission initialization.
-   Notify the competition/runtime layer that the student mission is
    beginning.
-   Obtain the service response before proceeding.

Inspect the service definition:

``` bash
rossrv show krpc_ib2_msgs/MissionStart
```

Python usage pattern:

``` python
import rospy
from krpc_ib2_msgs.srv import MissionStart

rospy.wait_for_service('/<mission_start_service>')

start_mission = rospy.ServiceProxy(
    '/<mission_start_service>',
    MissionStart
)

# Construct the request using fields shown by:
# rossrv show krpc_ib2_msgs/MissionStart
# response = start_mission(...)
```

`/<mission_start_service>` is a placeholder. Use the actual service name
from the running system.

### 4.3 Mission-finished service

**Interface:** `krpc_ib2_msgs/MissionFinished`

Purpose:

-   Notify the runtime that the mission has reached its terminal state.
-   Submit any required completion information.
-   Allow the competition system to record mission completion.

Inspect the request and response fields:

``` bash
rossrv show krpc_ib2_msgs/MissionFinished
```

Call this service only after the mission's completion conditions have
been satisfied.

### 4.4 Checkpoints service

**Interface:** `krpc_ib2_msgs/CheckPoints`

Purpose:

-   Query or interact with checkpoint information, according to the
    installed service definition.
-   Support mission progress tracking.
-   Help the application determine which checkpoint objectives remain.

Inspect the service:

``` bash
rossrv show krpc_ib2_msgs/CheckPoints
```

Do not assume that the service itself marks a checkpoint as passed.
Checkpoint reporting is also represented by the `CheckpointPassedAction`
interface.

## 5. Int-Ball2 control action

**Package:** `ib2_msgs`\
**Action:** `CtlCommandAction`\
**Goal:** `CtlCommandGoal`

The control action is the application interface for sending a
robot-control command that may take time to execute.

ROS actions support:

-   Goal submission
-   Execution status
-   Feedback while the operation is running
-   Final result
-   Goal cancellation

Inspect the generated action definition and related messages in the
installed `ib2_msgs` package before populating a goal.

``` bash
rospack find ib2_msgs
rosmsg show ib2_msgs/CtlCommandGoal
rosmsg show ib2_msgs/CtlStatusType
```

### 5.1 C++ action-client pattern

The following is a structural example. The action server name and goal
fields must be replaced with the values defined by the installed
Int-Ball2 interface.

``` cpp
#include <ros/ros.h>
#include <actionlib/client/simple_action_client.h>

#include <ib2_msgs/CtlCommandAction.h>
#include <ib2_msgs/CtlCommandGoal.h>

int main(int argc, char** argv)
{
    ros::init(argc, argv, "stemx365_ib2_mission");
    ros::NodeHandle nh;

    actionlib::SimpleActionClient<ib2_msgs::CtlCommandAction>
        client("/<ctl_command_action>", true);

    ROS_INFO("Waiting for Int-Ball2 control action server...");
    client.waitForServer();

    ib2_msgs::CtlCommandGoal goal;

    // Populate goal fields using:
    // rosmsg show ib2_msgs/CtlCommandGoal
    //
    // Example:
    // goal.<field_name> = <value>;

    ROS_INFO("Sending Int-Ball2 control goal...");
    client.sendGoal(goal);

    bool finished = client.waitForResult(ros::Duration(120.0));

    if (finished)
    {
        ROS_INFO("Control action completed.");
        // Inspect client.getState() and client.getResult().
    }
    else
    {
        ROS_WARN("Control action timed out; cancelling goal.");
        client.cancelGoal();
    }

    return 0;
}
```

The timeout above is an example application timeout, not a guaranteed
Int-Ball2 execution limit.

### 5.2 Python action-client pattern

``` python
#!/usr/bin/env python3

import rospy
import actionlib

from ib2_msgs.msg import CtlCommandAction
from ib2_msgs.msg import CtlCommandGoal


def main():
    rospy.init_node('stemx365_ib2_mission')

    client = actionlib.SimpleActionClient(
        '/<ctl_command_action>',
        CtlCommandAction
    )

    rospy.loginfo('Waiting for Int-Ball2 control action server...')
    if not client.wait_for_server(rospy.Duration(30.0)):
        rospy.logerr('Control action server is unavailable.')
        return

    goal = CtlCommandGoal()

    # Populate fields after inspecting the installed definition:
    # rosmsg show ib2_msgs/CtlCommandGoal

    rospy.loginfo('Sending control goal...')
    client.send_goal(goal)

    completed = client.wait_for_result(rospy.Duration(120.0))

    if not completed:
        rospy.logwarn('Control action timed out; cancelling.')
        client.cancel_goal()
        return

    rospy.loginfo('Control action finished.')
    rospy.loginfo('Action state: %s', client.get_state())

    result = client.get_result()
    rospy.loginfo('Action result: %s', result)


if __name__ == '__main__':
    try:
        main()
    except rospy.ROSInterruptException:
        pass
```

## 6. Checkpoint reporting

**Package:** `krpc_ib2_msgs`\
**Action:** `CheckpointPassedAction`\
**Goal:** `CheckpointPassedGoal`

Checkpoint reporting allows the mission application to notify the
competition/runtime layer when a checkpoint objective has been achieved.

A typical checkpoint workflow is:

1.  Read or obtain the mission checkpoint definition.
2.  Execute the required robot behavior.
3.  Verify that the checkpoint condition is satisfied.
4.  Submit the checkpoint-passed goal.
5.  Wait for the action result.
6.  Continue to the next checkpoint.

Inspect the goal definition before constructing the request:

``` bash
rosmsg show krpc_ib2_msgs/CheckpointPassedGoal
```

### 6.1 Python checkpoint action pattern

``` python
import actionlib
import rospy

from krpc_ib2_msgs.msg import (
    CheckpointPassedAction,
    CheckpointPassedGoal
)


def report_checkpoint():
    client = actionlib.SimpleActionClient(
        '/<checkpoint_passed_action>',
        CheckpointPassedAction
    )

    if not client.wait_for_server(rospy.Duration(30.0)):
        rospy.logerr('Checkpoint action server is unavailable.')
        return False

    goal = CheckpointPassedGoal()

    # Populate the goal using:
    # rosmsg show krpc_ib2_msgs/CheckpointPassedGoal

    client.send_goal(goal)

    if not client.wait_for_result(rospy.Duration(30.0)):
        rospy.logerr('Checkpoint reporting timed out.')
        client.cancel_goal()
        return False

    rospy.loginfo('Checkpoint action state: %s', client.get_state())

    # Check the returned state/result against the installed action contract.
    return True
```

A successful action transport state alone should not be treated as proof
that the checkpoint was accepted. Validate the action result and the
competition system's response.

## 7. User application lifecycle

### 7.1 UserLogic message

**Interface:** `platform_msgs/UserLogic`

This message is part of the STEMX365 user-application integration. Its
exact purpose, fields, and publishing/subscribing contract should be
documented from the installed message definition.

``` bash
rosmsg show platform_msgs/UserLogic
```

### 7.2 StopProcessingUserNode service

**Interface:** `platform_msgs/StopProcessingUserNode`

This service is associated with stopping user-node processing.

Inspect its request and response:

``` bash
rossrv show platform_msgs/StopProcessingUserNode
```

Python usage pattern:

``` python
import rospy
from platform_msgs.srv import StopProcessingUserNode

rospy.wait_for_service('/<stop_processing_service>')

stop_processing = rospy.ServiceProxy(
    '/<stop_processing_service>',
    StopProcessingUserNode
)

# Build the request using the installed service definition.
# response = stop_processing(...)
```

Use the actual service name and request fields from the running
platform. Ensure that outstanding robot actions have been handled before
stopping the user node.

## 8. Robot pose and geometry messages

The application imports:

``` cpp
#include <geometry_msgs/PoseStamped.h>
```

`geometry_msgs/PoseStamped` is a standard ROS message containing:

-   `header`: timestamp and coordinate-frame identifier
-   `pose.position`: position (`x`, `y`, `z`)
-   `pose.orientation`: quaternion (`x`, `y`, `z`, `w`)

Message definition:

``` bash
rosmsg show geometry_msgs/PoseStamped
```

Python subscriber example:

``` python
import rospy
from geometry_msgs.msg import PoseStamped


def pose_callback(msg):
    position = msg.pose.position
    orientation = msg.pose.orientation

    rospy.loginfo(
        'Pose frame=%s position=(%.3f, %.3f, %.3f)',
        msg.header.frame_id,
        position.x,
        position.y,
        position.z
    )


rospy.init_node('stemx365_ib2_pose_monitor')

rospy.Subscriber(
    '/<pose_topic>',
    PoseStamped,
    pose_callback,
    queue_size=10
)

rospy.spin()
```

`/<pose_topic>` is a placeholder. Discover the actual pose topic and its
frame convention from the running Int-Ball2 system.

## 9. Discovering the runtime API

ROS interface names can vary by deployment, launch configuration, or
bridge version. Discover the live API rather than relying on guessed
names.

### List topics

``` bash
rostopic list
```

### Inspect a topic

``` bash
rostopic info /<topic_name>
rostopic type /<topic_name>
rostopic echo /<topic_name>
```

### List services

``` bash
rosservice list
```

### Inspect a service

``` bash
rosservice info /<service_name>
rossrv show <package>/<ServiceType>
```

### Inspect action-related topics

``` bash
rostopic list | grep -E '/(goal|cancel|status|feedback|result)$'
```

### Inspect nodes and connections

``` bash
rosnode list
rosnode info /<node_name>
rqt_graph
```

## 10. Error handling and reliability

Student mission applications should handle communication failures
explicitly.

Recommended practices:

-   Wait for required services and action servers with a finite timeout.
-   Check service responses before continuing.
-   Check action state and result, not only whether a goal was
    transmitted.
-   Handle action timeouts and cancellation.
-   Avoid sending duplicate goals after an uncertain response.
-   Log mission start, command submission, checkpoint acceptance, and
    mission completion.
-   Use ROS shutdown handlers to release application resources.
-   Do not report a checkpoint as passed until its mission condition has
    been verified.
-   Keep robot-control execution within the competition's safety and
    operational constraints.

## 11. Suggested project structure

A student mission can be organized as follows:

``` text
intball2-mission/
├── README.md
├── package.xml
├── CMakeLists.txt
├── launch/
│   └── mission.launch
├── scripts/
│   ├── mission.py
│   ├── robot_controller.py
│   └── checkpoint_manager.py
├── src/
│   └── mission_node.cpp
└── config/
    └── mission.yaml
```

Suggested responsibilities:

  Module                    Responsibility
  ------------------------- -----------------------------------------
  `mission.py`              Mission lifecycle and orchestration
  `robot_controller.py`     Robot command action client
  `checkpoint_manager.py`   Checkpoint state and reporting
  `mission_node.cpp`        Optional C++ mission implementation
  `mission.yaml`            Student-configurable mission parameters

## 12. API reference summary

  --------------------------------------------------------------------------
  Interface                  ROS type                Application
                                                     responsibility
  -------------------------- ----------------------- -----------------------
  `UserLogic`                Message                 User application
                                                     integration

  `StopProcessingUserNode`   Service                 Stop user-node
                                                     processing

  `CtlCommandAction`         Action                  Send and monitor
                                                     robot-control commands

  `CtlCommandGoal`           Action goal             Specify a control
                                                     request

  `CtlStatusType`            Message/type            Interpret control
                                                     status definitions

  `MissionStart`             Service                 Start mission

  `MissionFinished`          Service                 Report mission
                                                     completion

  `CheckPoints`              Service                 Access
                                                     checkpoint-related
                                                     functionality

  `CheckpointPassedAction`   Action                  Report checkpoint
                                                     completion

  `CheckpointPassedGoal`     Action goal             Specify checkpoint
                                                     report

  `PoseStamped`              Message                 Represent a pose with
                                                     frame and timestamp
  --------------------------------------------------------------------------

## 13. Verification checklist before publishing

Before treating this document as the definitive platform API reference,
verify and fill in:

-   [ ] ROS distribution and supported runtime version
-   [ ] Int-Ball2 bridge/package version
-   [ ] Exact topic names and message types
-   [ ] Exact service names, request fields, and response fields
-   [ ] Exact action server names and action goal/result/feedback fields
-   [ ] `CtlStatusType` constants and their meanings
-   [ ] Coordinate frames, units, and pose conventions
-   [ ] Mission start/finish ordering and failure behavior
-   [ ] Checkpoint acceptance and retry behavior
-   [ ] Required launch files, environment variables, and permissions

## 14. Contributing

When adding or changing an API integration:

1.  Confirm the interface against the deployed ROS package definitions.
2.  Update this README with the exact type, name, fields, and behavior.
3.  Include a minimal working example.
4.  Document timeout, failure, and cancellation behavior.
5.  Test against the STEMX365 Int-Ball2 simulation or approved runtime
    before release.

------------------------------------------------------------------------

**STEMX365**\
Space Robotics \| STEM Education \| Research and Workforce Development
