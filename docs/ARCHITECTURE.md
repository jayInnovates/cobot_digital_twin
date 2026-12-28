# 🏗️ System Architecture

Detailed technical documentation of the Cobot Synchro 5 Digital Twin.

---

## 📊 High-Level Architecture
```
┌──────────────────────────────────────────────────────────────────────────────┐
│                              USER APPLICATION                                 │
│                                                                              │
│    ros2 topic pub /position_controller/commands Float64MultiArray            │
│    ros2 topic pub /velocity_controller/commands Float64MultiArray            │
│    ros2 topic pub /effort_controller/commands   Float64MultiArray            │
└─────────────────────────────────────┬────────────────────────────────────────┘
                                      │
                                      ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                               ROS2 LAYER                                      │
│                                                                              │
│   ┌────────────────────────────┐    ┌────────────────────────────┐          │
│   │ /position_controller/      │    │ /velocity_controller/      │          │
│   │        commands            │    │        commands            │          │
│   │   (Float64MultiArray)      │    │   (Float64MultiArray)      │          │
│   │   [j1, j2, j3, j4, j5, j6] │    │   [j1, j2, j3, j4, j5, j6] │          │
│   └─────────────┬──────────────┘    └─────────────┬──────────────┘          │
│                 │                                 │                          │
└─────────────────┼─────────────────────────────────┼──────────────────────────┘
                  │                                 │
                  ▼                                 ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                          BRIDGE LAYER (simple_bridge.py)                      │
│                                                                              │
│   Subscribes to ROS2 topics → Publishes to individual Gazebo topics          │
│                                                                              │
│   Position callback:                    Velocity callback:                   │
│   data[0] → /model/cobot/joint/joint1/cmd_pos    → .../cmd_vel              │
│   data[1] → /model/cobot/joint/joint2/cmd_pos    → .../cmd_vel              │
│   data[2] → /model/cobot/joint/joint3/cmd_pos    → .../cmd_vel              │
│   data[3] → /model/cobot/joint/joint4/cmd_pos    → .../cmd_vel              │
│   data[4] → /model/cobot/joint/joint5/cmd_pos    → .../cmd_vel              │
│   data[5] → /model/cobot/joint/joint6/cmd_pos    → .../cmd_vel              │
│   Effort callback: same mapping → /model/cobot/joint/jointN/cmd_effort       │
│                                                                              │
└─────────────────────────────────────┬────────────────────────────────────────┘
                                      │
                                      ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                             GAZEBO LAYER                                      │
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │                         GAZEBO TOPICS                                │    │
│  │                                                                      │    │
│  │  /model/cobot/joint/joint1/cmd_pos | cmd_vel | cmd_effort [Double]  │    │
│  │  /model/cobot/joint/joint2/cmd_pos | cmd_vel | cmd_effort [Double]  │    │
│  │  /model/cobot/joint/joint3/cmd_pos | cmd_vel | cmd_effort [Double]  │    │
│  │  /model/cobot/joint/joint4/cmd_pos | cmd_vel | cmd_effort [Double]  │    │
│  │  /model/cobot/joint/joint5/cmd_pos | cmd_vel | cmd_effort [Double]  │    │
│  │  /model/cobot/joint/joint6/cmd_pos | cmd_vel | cmd_effort [Double]  │    │
│  └──────────────────────────────────┬──────────────────────────────────┘    │
│                                     │                                        │
│                                     ▼                                        │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │                     GAZEBO PLUGINS (in Robot SDF)                    │    │
│  │                                                                      │    │
│  │  POSITION MODE (heal_robot_position.sdf):                           │    │
│  │  ┌────────────────────────────────────────────────────────────┐     │    │
│  │  │ JointPositionController (x6)                                │     │    │
│  │  │ - Subscribes to: /model/cobot/joint/jointN/cmd_pos         │     │    │
│  │  │ - Control: PID loop (position error → effort)              │     │    │
│  │  │ - Gains: P=1000/500/200, I=50/25/10, D=100/50/20          │     │    │
│  │  └────────────────────────────────────────────────────────────┘     │    │
│  │                                                                      │    │
│  │  VELOCITY MODE (heal_robot_velocity.sdf):                           │    │
│  │  ┌────────────────────────────────────────────────────────────┐     │    │
│  │  │ JointController (x6), default velocity mode                │     │    │
│  │  │ - Subscribes to: /model/cobot/joint/jointN/cmd_vel         │     │    │
│  │  │ - Control: Direct velocity (NO PID, NO kinematics)         │     │    │
│  │  └────────────────────────────────────────────────────────────┘     │    │
│  │                                                                      │    │
│  │  EFFORT MODE (heal_robot_effort.sdf):                               │    │
│  │  ┌────────────────────────────────────────────────────────────┐     │    │
│  │  │ JointController (x6) with use_force_commands=true          │     │    │
│  │  │ - Subscribes to: /model/cobot/joint/jointN/cmd_effort      │     │    │
│  │  │ - Control: torque = cmd − joint velocity (P = 1)           │     │    │
│  │  └────────────────────────────────────────────────────────────┘     │    │
│  └──────────────────────────────────┬──────────────────────────────────┘    │
│                                     │                                        │
│                                     ▼                                        │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │                      PHYSICS ENGINE (DART)                           │    │
│  │                                                                      │    │
│  │  - Timestep: 1ms (0.001s)                                           │    │
│  │  - Real-time factor: 1.0                                            │    │
│  │  - Engine: DART (Gazebo Harmonic default)                           │    │
│  └──────────────────────────────────┬──────────────────────────────────┘    │
│                                     │                                        │
│                                     ▼                                        │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │                         ROBOT MODEL                                  │    │
│  │                                                                      │    │
│  │  - 6 DOF Robotic Arm (joint1 - joint6)                              │    │
│  │  - Robotiq 85 Gripper (mimic joints, visual only)                   │    │
│  │  - 13 Links, 12 Joints                                              │    │
│  │  - 17 STL Meshes for visualization                                  │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                                                              │
└──────────────────────────────────────────────────────────────────────────────┘
```

---

## 🔄 Control Flow Diagrams

### Position Control Flow
```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Target    │     │    PID      │     │   Effort    │     │   Joint     │
│  Position   │────▶│ Controller  │────▶│  (Torque)   │────▶│  Movement   │
│  (radians)  │     │             │     │             │     │             │
└─────────────┘     └─────────────┘     └─────────────┘     └─────────────┘
                           │
                           │ Feedback
                           ▼
                    ┌─────────────┐
                    │   Current   │
                    │  Position   │
                    └─────────────┘
```

### Velocity Control Flow
```
┌─────────────┐                         ┌─────────────┐
│   Target    │                         │   Joint     │
│  Velocity   │────────────────────────▶│  Movement   │
│   (rad/s)   │     (Direct Control)    │             │
└─────────────┘                         └─────────────┘

NO PID, NO kinematics conversion - Direct velocity command!
```

---

## 📁 File Dependencies
```
World Files                    Robot Files                 Mesh Files
────────────                   ───────────                 ──────────
cobot_world_position.sdf       heal_robot_position.sdf     meshes/*.STL
        │                              │                        │
        └─── includes ────────────────▶│                        │
                                       └─── references ────────▶│

cobot_world_velocity.sdf       heal_robot_velocity.sdf     meshes/*.STL
        │                              │                        │
        └─── includes ────────────────▶│                        │
                                       └─── references ────────▶│

cobot_world_effort.sdf         heal_robot_effort.sdf       meshes/*.STL
        │                              │                        │
        └─── includes ────────────────▶│                        │
                                       └─── references ────────▶│
```

---

## ⚙️ Plugin Configurations

### JointPositionController (Position Mode)
```xml
<plugin filename="gz-sim-joint-position-controller-system" 
        name="gz::sim::systems::JointPositionController">
    <joint_name>joint1</joint_name>
    <topic>/model/cobot/joint/joint1/cmd_pos</topic>
    <p_gain>1000</p_gain>
    <i_gain>50</i_gain>
    <d_gain>100</d_gain>
</plugin>
```

### JointController (Velocity Mode)
```xml
<plugin filename="gz-sim-joint-controller-system" 
        name="gz::sim::systems::JointController">
    <joint_name>joint1</joint_name>
    <topic>/model/cobot/joint/joint1/cmd_vel</topic>
    <use_velocity_commands>true</use_velocity_commands>
</plugin>
```

`use_velocity_commands` is not a `JointController` parameter, so Gazebo ignores it. Velocity mode is the plugin's default: it sets the joint velocity to the commanded value directly.

### JointController (Effort Mode)
```xml
<plugin filename="gz-sim-joint-controller-system" 
        name="gz::sim::systems::JointController">
    <joint_name>joint1</joint_name>
    <topic>/model/cobot/joint/joint1/cmd_effort</topic>
    <use_force_commands>true</use_force_commands>
</plugin>
```

In force mode, `JointController` treats the command as a target velocity and runs a velocity PID to compute the joint torque. With the default gains (P = 1, I = 0, D = 0, output ±1000) this gives `torque = command − joint velocity`: close to a torque command when the joint is slow, plus 1 Nm·s/rad of damping. A pure torque command would use the `ApplyJointForce` system (`/model/<model>/joint/<joint>/cmd_force`).

---

## 🌍 World Configuration
```xml
<physics name="1ms" type="ode">
    <max_step_size>0.001</max_step_size>
    <real_time_factor>1.0</real_time_factor>
</physics>
```

**Physics engine:** Gazebo Harmonic uses DART by default. The `type="ode"` attribute is a Gazebo Classic setting and does not choose the engine here; the engine is chosen by the Physics system's `<engine>` tag or `gz sim --physics-engine`. These worlds set neither, so they run on DART.

### Scene Elements

| Element | Type | Position | Description |
|---------|------|----------|-------------|
| ground_plane | Static | z=0 | Visual ground |
| work_table | Static | z=0.4m | Brown table |
| cobot | Dynamic | z=0.8m | Robot on table |
| sun | Light | z=10m | Directional light |

---

## 🎯 Design Decisions

### Why Separate World Files?

**Problem:** Having more than one controller on the same joint causes overriding.

Position controller uses PID → continuously applies effort → overrides velocity or effort commands.

**Solution:** Create separate SDF files, one controller type per file:
- `heal_robot_position.sdf` - Only JointPositionController (x6)
- `heal_robot_velocity.sdf` - Only JointController (x6), velocity commands
- `heal_robot_effort.sdf` - Only JointController (x6), force commands

### Why Custom Bridge Instead of ros_gz_bridge?

**Problem:** Standard ros_gz_bridge requires complex YAML configuration for 12 topics.

**Solution:** Simple Python bridge:
- Single ROS2 array topic → 6 Gazebo topics
- Easy to understand and modify
- Matches real robot interface

### Why Is the Gripper Visual Only?

**Problem:** DART physics doesn't support mimic constraints, and the Robotiq 85 gripper's finger joints are linked with `<mimic>`.

**Current state:** The six gripper joints are still revolute joints with `<mimic>` tags. Gazebo skips the mimic constraints and prints a mimic constraint error at startup. No controller drives the gripper, so it is visual only. The arm joints are not affected.
