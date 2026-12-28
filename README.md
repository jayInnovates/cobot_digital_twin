# 🤖 Cobot Synchro 5 Digital Twin

A Gazebo Harmonic-based digital twin simulation for the **Cobot Synchro 5** robotic arm with ROS2 Humble integration.

![Gazebo](https://img.shields.io/badge/Gazebo-Harmonic-orange)
![ROS2](https://img.shields.io/badge/ROS2-Humble-blue)
![Ubuntu](https://img.shields.io/badge/Ubuntu-22.04%2F24.04-purple)

---

## 🎯 Overview

This digital twin implements **TRUE** control modes matching the real Synchro 5 robot:

| Controller | Control Flow | Description |
|------------|--------------|-------------|
| **Position** | position → PID → effort | Joint position control with PID feedback |
| **Velocity** | velocity → direct | Direct velocity control (NO kinematics conversion) |
| **Effort** | command → JointController force mode → torque | Torque = command − joint velocity (NO gravity compensation) |

### ✨ Key Features

- ✅ **Three Control Modes** - Position, Velocity, and Effort
- ✅ **No Controller Overriding** - Separate world files for each control mode
- ✅ **Direct Velocity Control** - Not through inverse kinematics
- ✅ **Effort Control** - Torque-level commands without gravity compensation (see How Effort Mode Works below)
- ✅ **ROS2 Topic Bridging** - Standard Float64MultiArray interface
- ✅ **Same Interface as Real Robot** - Easy to switch between simulation and hardware

---

## 📁 Project Structure
```
cobot_digital_twin/
├── README.md
├── INSTALL.md
├── LICENSE
├── robots/
│   ├── heal_robot_position.sdf   # 6 JointPositionController
│   ├── heal_robot_velocity.sdf   # 6 JointController (velocity)
│   └── heal_robot_effort.sdf     # 6 JointController (force)
├── worlds/
│   ├── cobot_world_position.sdf
│   ├── cobot_world_velocity.sdf
│   └── cobot_world_effort.sdf
├── scripts/
│   ├── simple_bridge.py          # ROS2 → Gazebo command bridge
│   ├── start_position.sh         # start scripts run Gazebo headless (gz sim -s)
│   ├── start_velocity.sh
│   └── start_effort.sh
├── setup.sh                      # menu: position or velocity, starts the Gazebo server
├── meshes/                       # 17 STL mesh files
└── docs/
    ├── ARCHITECTURE.md
    └── TROUBLESHOOTING.md
```

---

## 🔧 Requirements

| Software | Version |
|----------|---------|
| Ubuntu | 22.04 or 24.04 |
| Gazebo | Harmonic (gz-sim8) |
| ROS2 | Humble Hawksbill |

### Install Dependencies
```bash
sudo apt update
sudo apt install gz-harmonic ros-humble-desktop
echo "source /opt/ros/humble/setup.bash" >> ~/.bashrc
source ~/.bashrc
```

---

## 🚀 Quick Start

### Clone Repository
```bash
cd ~
git clone https://github.com/jayInnovates/cobot_digital_twin.git
cd cobot_digital_twin
```

---

## 🎮 Position Control Mode

**Terminal 1 - Gazebo:**
```bash
cd ~/cobot_digital_twin
export GZ_SIM_RESOURCE_PATH=$(pwd):$(pwd)/meshes
gz sim worlds/cobot_world_position.sdf -r
```

**Terminal 2 - Bridge:**
```bash
cd ~/cobot_digital_twin
source /opt/ros/humble/setup.bash
python3 scripts/simple_bridge.py
```

**Terminal 3 - Commands:**
```bash
source /opt/ros/humble/setup.bash

# Move to position (radians)
ros2 topic pub --once /position_controller/commands std_msgs/msg/Float64MultiArray "{data: [0.5, -0.3, 0.2, 0.0, 0.1, 0.0]}"

# Return home
ros2 topic pub --once /position_controller/commands std_msgs/msg/Float64MultiArray "{data: [0.0, 0.0, 0.0, 0.0, 0.0, 0.0]}"
```

---

## 🎮 Velocity Control Mode

**Terminal 1 - Gazebo:**
```bash
cd ~/cobot_digital_twin
export GZ_SIM_RESOURCE_PATH=$(pwd):$(pwd)/meshes
gz sim worlds/cobot_world_velocity.sdf -r
```

**Terminal 2 - Bridge:**
```bash
cd ~/cobot_digital_twin
source /opt/ros/humble/setup.bash
python3 scripts/simple_bridge.py
```

**Terminal 3 - Commands:**
```bash
source /opt/ros/humble/setup.bash

# Rotate joint 1 at 0.3 rad/s (continuous)
ros2 topic pub /velocity_controller/commands std_msgs/msg/Float64MultiArray "{data: [0.3, 0.0, 0.0, 0.0, 0.0, 0.0]}" -r 10

# Stop (Ctrl+C then send zeros)
ros2 topic pub --once /velocity_controller/commands std_msgs/msg/Float64MultiArray "{data: [0.0, 0.0, 0.0, 0.0, 0.0, 0.0]}"
```

---

## 🎮 Effort Control Mode

⚠️ **Warning:** Robot will fall under gravity! No gravity compensation in this mode.

**Terminal 1 - Gazebo:**
```bash
cd ~/cobot_digital_twin
export GZ_SIM_RESOURCE_PATH=$(pwd):$(pwd)/meshes
gz sim worlds/cobot_world_effort.sdf -r
```

**Terminal 2 - Bridge:**
```bash
cd ~/cobot_digital_twin
source /opt/ros/humble/setup.bash
python3 scripts/simple_bridge.py
```

**Terminal 3 - Commands:**
```bash
source /opt/ros/humble/setup.bash

# Apply torque to joint 2 (Nm) - continuous
ros2 topic pub /effort_controller/commands std_msgs/msg/Float64MultiArray "{data: [0.0, 50.0, 0.0, 0.0, 0.0, 0.0]}" -r 10

# Stop
ros2 topic pub --once /effort_controller/commands std_msgs/msg/Float64MultiArray "{data: [0.0, 0.0, 0.0, 0.0, 0.0, 0.0]}"
```

---

## 🖥️ Start Scripts and Two-Machine Setup

The start scripts and `setup.sh` start Gazebo **without a window** (`gz sim -s`, server only). This lets the simulation run headless on one machine while the GUI runs somewhere else.

```bash
./scripts/start_position.sh   # or start_velocity.sh / start_effort.sh
./setup.sh                    # menu: position or velocity (use start_effort.sh for effort)
```

To see the robot, open the GUI in another terminal:
```bash
gz sim -g
```

**Server on one machine, GUI on another** (for example, Ubuntu runs Gazebo and the bridge, a laptop shows the GUI):

1. Connect both machines to the same local network.
2. In every terminal on both machines (Gazebo server, bridge and GUI), set the same partition:
   ```bash
   export GZ_PARTITION=cobot_sim
   ```
3. On the server: start a mode with a start script, then run the bridge.
4. On the GUI machine: clone this repository too and set `GZ_SIM_RESOURCE_PATH` so the meshes load, then run `gz sim -g`.

If a machine has more than one network interface, also set `GZ_IP` to its address on the shared network.

---

## ⚙️ How Effort Mode Works

Effort mode uses Gazebo's `JointController` with `<use_force_commands>true</use_force_commands>`. In this mode the plugin treats the incoming number as a **target velocity** and runs a PID on the velocity error to produce the joint torque. No gains are set in `heal_robot_effort.sdf`, so the defaults apply (P = 1, I = 0, D = 0, output limited to ±1000):

```
torque = 1 × (command − joint velocity)
```

When the joint is nearly still, the torque is close to the command, so the command behaves like a torque in Nm with 1 Nm·s/rad of damping added. Nothing cancels gravity, so the arm falls unless the command supplies the holding torque.

For a pure torque command, Gazebo's `ApplyJointForce` system applies the value directly (topic `/model/<model>/joint/<joint>/cmd_force`).

The velocity robot file sets `<use_velocity_commands>`, which `JointController` does not read; velocity mode is its default, so the joints still receive the commanded velocity directly.

---

## 🔌 ROS2 Topics

| Topic | Message Type | Description |
|-------|--------------|-------------|
| `/position_controller/commands` | `Float64MultiArray` | 6 joint positions (radians) |
| `/velocity_controller/commands` | `Float64MultiArray` | 6 joint velocities (rad/s) |
| `/effort_controller/commands` | `Float64MultiArray` | 6 effort commands (≈ Nm when the joint is slow) |

### Joint Order (Array Index)

| Index | Joint | Description |
|-------|-------|-------------|
| 0 | joint1 | Base rotation |
| 1 | joint2 | Shoulder |
| 2 | joint3 | Elbow |
| 3 | joint4 | Wrist 1 |
| 4 | joint5 | Wrist 2 |
| 5 | joint6 | Wrist 3 |

---

## 📊 Control Flow
```
Position Mode:  command → PID Controller → effort → joint
Velocity Mode:  command → direct velocity → joint
Effort Mode:    command → torque = command − joint velocity → joint (NO gravity comp)
```

---

## 🎮 Direct Gazebo Control (Without ROS2)
```bash
# Position
gz topic -t "/model/cobot/joint/joint1/cmd_pos" -m gz.msgs.Double -p "data: 1.0"

# Velocity
gz topic -t "/model/cobot/joint/joint1/cmd_vel" -m gz.msgs.Double -p "data: 0.5"

# Effort
gz topic -t "/model/cobot/joint/joint1/cmd_effort" -m gz.msgs.Double -p "data: 10.0"
```

---

## ⚠️ Known Limitations

1. **Mimic Constraint Warning** - Gripper shows mimic constraint error (harmless)
2. **Effort Mode Gravity** - Robot falls under gravity (by design, matches real robot)
3. **Gripper Visual Only** - DART physics engine doesn't support mimic constraints required by Robotiq 85 gripper. Arm controllers are fully functional.
---

## 🐛 Troubleshooting

**Robot not visible:**
```bash
export GZ_SIM_RESOURCE_PATH=$(pwd):$(pwd)/meshes
```

**Commands not working:**
- Ensure bridge is running
- Ensure correct world file is loaded

---

## 📜 License

MIT License

## 👤 Author

**Jay Vishwakarma** - [@jayInnovates](https://github.com/jayInnovates)

## 🙏 Acknowledgments

- Cobot Synchro 5 by Addverb Technologies
- Gazebo by Open Robotics
- ROS2 by Open Robotics
