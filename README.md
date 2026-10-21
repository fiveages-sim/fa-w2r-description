# FiveAges W2R Description

This package contains the description files for FiveAges W2R humanoid.

FiveAges W2R uses the shared W2 chassis and body from `fiveages_w2_common_description`, with a selectable dual-arm kit (`arms`).

## 1. Build

```bash
cd ~/ros2_ws
colcon build --packages-up-to fiveages_w2r_description --symlink-install
```

Platform slots (same idea as W2 `chassis:=`):

| 槽 | Launch | 取值 | 默认 |
|----|--------|------|------|
| 底盘 | `chassis:=` | `linkhou_s2` / `linkhou_s2_v2` / `linkhou_s2_sinopec` | `linkhou_s2` |
| 双臂 | `arms:=` | `ar5_ccs` / `ar5_ccs_v2` / `ar5_srs` | `ar5_ccs_v2`（FiveAges 配色） |

无参 launch 即默认 V2 臂 + FiveAges 配色。`arms:=ar5_ccs` / `ar5_srs` 仍可选，外观为原色。

```bash
ros2 launch robot_common_launch humanoid.launch.py robot:=fiveages_w2r chassis:=linkhou_s2 arms:=ar5_ccs_v2
ros2 launch ocs2_arm_controller split_body.launch.py robot:=fiveages_w2r arms:=ar5_ccs
ros2 launch ocs2_arm_controller split_body.launch.py robot:=fiveages_w2r arms:=ar5_srs
```

The same selection can be stored in `config/robot.local.yaml`:

```yaml
platform:
  chassis: linkhou_s2_v2
  arms: ar5_ccs_v2
```

W2R 没有独立的 `variant:=` 槽：选臂只用 `arms:=`，OEM 外观由底盘键带出（`chassis:=linkhou_s2_sinopec` → `sinopec`）。独立 AR5 CCS 包也使用同一个 `arms:=` 槽选择代际，见 [ar5_ccs README](../../../../manipulator/Rokae/ar5_ccs_description/README.md)。

## 2. Visualize the robot

### 2.1 Full Robot

* FiveAges W2R (Basic visualization)
  ```bash
  source ~/ros2_ws/install/setup.bash
  ros2 launch robot_common_launch humanoid.launch.py robot:=fiveages_w2r collider:=simple
  ```

<details>
<summary><strong>More Configs with End Effector</strong></summary>

* With ChangingTek AG2F90 Gripper
  ```bash
  source ~/ros2_ws/install/setup.bash
  ros2 launch robot_common_launch humanoid.launch.py robot:=fiveages_w2r collider:=simple type:=ag2f90
  ```
* With Jodell RG75 Gripper
  ```bash
  source ~/ros2_ws/install/setup.bash
  ros2 launch robot_common_launch humanoid.launch.py robot:=fiveages_w2r collider:=simple type:=rg75
  ```
* With LinkerHand O6
  ```bash
  source ~/ros2_ws/install/setup.bash
  ros2 launch robot_common_launch humanoid.launch.py robot:=fiveages_w2r collider:=simple type:=linkerhand_o6
  ```
* With LinkerHand O7
  ```bash
  source ~/ros2_ws/install/setup.bash
  ros2 launch robot_common_launch humanoid.launch.py robot:=fiveages_w2r collider:=simple type:=linkerhand_o7
  ```

</details>

### 2.2 Component

* Dual arms (default `arms:=ar5_ccs_v2`)
  ```bash
  source ~/ros2_ws/install/setup.bash
  ros2 launch robot_common_launch component.launch.py robot:=fiveages_w2r
  ros2 launch robot_common_launch component.launch.py robot:=fiveages_w2r arms:=ar5_srs
  ```

Chassis (Linkhou S2 V2), body, and head component visualization use `fiveages_w2_common_description` (`type:=linkhou_s2_v2` is default). See [fiveages_w2_common_description/README.md](../fiveages_w2_common_description/README.md).

## 3. ROS2 Control Demos

### 3.1 Mock Component

* Full Body Control
  ```bash
  source ~/ros2_ws/install/setup.bash
  ros2 launch ocs2_arm_controller full_body.launch.py robot:=fiveages_w2r
  ```
* Split Body Control
  ```bash
  source ~/ros2_ws/install/setup.bash
  ros2 launch ocs2_arm_controller split_body.launch.py robot:=fiveages_w2r
  ```
* Only Body
  ```bash
  source ~/ros2_ws/install/setup.bash
  ros2 launch basic_joint_controller demo.launch.py robot:=fiveages_w2r
  ```

<details>
<summary><strong>More Full Body Configs</strong></summary>

* With ChangingTek AG2F90 Gripper
  ```bash
  source ~/ros2_ws/install/setup.bash
  ros2 launch ocs2_arm_controller full_body.launch.py type:=ag2f90 robot:=fiveages_w2r
  ```
* With Jodell RG75 Gripper
  ```bash
  source ~/ros2_ws/install/setup.bash
  ros2 launch ocs2_arm_controller full_body.launch.py type:=rg75 robot:=fiveages_w2r
  ```
* With Jodell RG75 Gripper and Heavy Pad
  ```bash
  source ~/ros2_ws/install/setup.bash
  ros2 launch ocs2_arm_controller full_body.launch.py type:=rg75_heavy robot:=fiveages_w2r
  ```
* With LinkerHand O6
  ```bash
  source ~/ros2_ws/install/setup.bash
  ros2 launch ocs2_arm_controller full_body.launch.py type:=linkerhand_o6 robot:=fiveages_w2r
  ```
* With LinkerHand L6
  ```bash
  source ~/ros2_ws/install/setup.bash
  ros2 launch ocs2_arm_controller full_body.launch.py type:=linkerhand_l6 robot:=fiveages_w2r
  ```
* With LinkerHand O7
  ```bash
  source ~/ros2_ws/install/setup.bash
  ros2 launch ocs2_arm_controller full_body.launch.py type:=linkerhand_o7 robot:=fiveages_w2r
  ```

</details>

<details>
<summary><strong>More Split Body Configs</strong></summary>

* With ChangingTek AG2F90 Gripper
  ```bash
  source ~/ros2_ws/install/setup.bash
  ros2 launch ocs2_arm_controller split_body.launch.py type:=ag2f90 robot:=fiveages_w2r
  ```
  ```bash
  source ~/ros2_ws/install/setup.bash
  ros2 launch ocs2_arm_controller split_body.launch.py type:=ag2f90_d robot:=fiveages_w2r
  ```
* With Jodell RG75 Gripper
  ```bash
  source ~/ros2_ws/install/setup.bash
  ros2 launch ocs2_arm_controller split_body.launch.py type:=rg75 robot:=fiveages_w2r
  ```
* With Jodell RG75 Gripper and Heavy Pad
  ```bash
  source ~/ros2_ws/install/setup.bash
  ros2 launch ocs2_arm_controller split_body.launch.py type:=rg75_heavy robot:=fiveages_w2r
  ```
* With LinkerHand O6
  ```bash
  source ~/ros2_ws/install/setup.bash
  ros2 launch ocs2_arm_controller split_body.launch.py type:=linkerhand_o6 robot:=fiveages_w2r
  ```
* With LinkerHand L6
  ```bash
  source ~/ros2_ws/install/setup.bash
  ros2 launch ocs2_arm_controller split_body.launch.py type:=linkerhand_l6 robot:=fiveages_w2r
  ```
* With LinkerHand O7
  ```bash
  source ~/ros2_ws/install/setup.bash
  ros2 launch ocs2_arm_controller split_body.launch.py type:=linkerhand_o7 robot:=fiveages_w2r
  ```

</details>

### 3.2 Isaac Sim

* Empty Hand (Full Body Control)
  ```bash
  source ~/ros2_ws/install/setup.bash
  ros2 launch ocs2_arm_controller full_body.launch.py robot:=fiveages_w2r hardware:=isaac
  ```
* With Jodell RG75 Gripper
  ```bash
  source ~/ros2_ws/install/setup.bash
  ros2 launch ocs2_arm_controller split_body.launch.py type:=rg75 robot:=fiveages_w2r hardware:=isaac
  ```
* With ChangingTek AG2F90 Gripper
  ```bash
  source ~/ros2_ws/install/setup.bash
  ros2 launch ocs2_arm_controller split_body.launch.py type:=ag2f90 robot:=fiveages_w2r hardware:=isaac
  ```

### 3.3 Joint Control Commands

* Set Head Angles
  ```bash
  ros2 topic pub /head_joint_controller/target_joint_position std_msgs/msg/Float64MultiArray "{data: [0.0, 0.5]}"
  ```
  ```bash
  ros2 topic pub /head_joint_controller/target_joint_position std_msgs/msg/Float64MultiArray "{data: [0.0, 0.0]}"
  ```
* Set Body Angles (Only available on split control)
  ```bash
  ros2 topic pub /body_joint_controller/target_joint_position std_msgs/msg/Float64MultiArray "{data: [1.0145214890243484, -2.248923594021317, -1.2333776023323322, 0.0]}"
  ```
  ```bash
  ros2 topic pub /body_joint_controller/target_joint_position std_msgs/msg/Float64MultiArray "{data: [0.6810335903307411, -1.5096724218776123, -0.8279494910068607, 0.0]}"
  ```
* Set Arm Angles
  ```bash
  ros2 topic pub /ocs2_arm_controller/target_joint_position std_msgs/msg/Float64MultiArray "{data: [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0]}"
  ```

## 4. Real Robot Deploy

* Only Body
  ```bash
  source ~/ros2_ws/install/setup.bash
  ros2 launch basic_joint_controller demo.launch.py robot:=fiveages_w2r hardware:=real enable_head:=false
  ```

* Dual AR5 Arms With W2R Body
  ```bash
  source ~/ros2_ws/install/setup.bash
  ros2 launch ocs2_arm_controller split_body.launch.py robot:=fiveages_w2r hardware:=real
  ```

### 4.1 Machine profile and virtual TCP

Pass any machine profile with `robot_profile:=/path/to/robot.local.yaml`. Virtual TCP offsets use the common profile schema:

```yaml
platform:
  chassis: linkhou_s2_v2
  arms: ar5_ccs_v2
defaults:
  tcp_offset:
    xyz: "0 0 0.10"             # metres; symmetric
    rpy: "0 0 ${PI/2}"          # radians; expressions are supported
    # Or: left_xyz / left_rpy / right_xyz / right_rpy
control:
  patch:
    ocs2_arm_controller:
      ros__parameters:
        left_ee_frame: left_tcp_offset
        right_ee_frame: right_tcp_offset
    ocs2_wbc_controller:
      ros__parameters:
        left_ee_frame: left_tcp_offset
        right_ee_frame: right_tcp_offset
```

Launch arguments override the profile. Symmetric arguments are `tcp_offset_xyz` / `tcp_offset_rpy`; per-side arguments are `left_tcp_offset_xyz`, `left_tcp_offset_rpy`, `right_tcp_offset_xyz`, and `right_tcp_offset_rpy`. Precedence is CLI > profile > xacro default.

外部末端可使用 `left_ee_drive_type:=usb|usb_can` /
`right_ee_drive_type:=usb|usb_can`（`usb_rs485` 作为旧值继续兼容）。USB 串口、波特率、CAN 接口及可选读写频率在 machine profile 中配置：

```yaml
hardware:
  body_can_interface: can0
  gravity_ff_table: /path/to/w2r-gravity-table.txt  # optional; overrides the packaged W2R table
  usb_left_port: /dev/ttyUSB0
  usb_right_port: /dev/ttyUSB1
  usb_baudrate: 115200
  left_ee_can_interface: can0
  right_ee_can_interface: can1
  left_ee_rw_rate: 20
  right_ee_rw_rate: 50
  left_read_tactile: "false"
  right_read_tactile: "false"
```

The default table is installed with this package and can be overridden via `hardware.gravity_ff_table` in the robot profile. Generate it with `python3 scripts/identify_juxie_friction_gravity.py table --robot w2r`. The table applies only when the Juxie driver uses current mode.

## 5. Navigation (Isaac Sim / Point-Cloud Lidar)

The base obstacle perception uses front and rear lidar point clouds: `/fl_lidar/point_cloud` and `/rr_lidar/point_cloud`. See `config/nav2/nav2_params_isaac_gt.yaml` for the active configuration.

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch robot_common_launch navigation_isaac_gt.launch.py robot:=fiveages_w2r
```

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch robot_common_launch navigation_isaac_gt.launch.py robot:=fiveages_w2r map:=warehouse_multiple_shelfs nav2_profile:=map_only
```

### 5.1 German POC Map

This package ships with a local map directory: `config/maps/german_poc` containing `map.yaml` and the raster image.

When `robot:=fiveages_w2r` is provided, the launch flow first resolves maps under `fiveages_w2r_description/config/maps/`, then falls back to `robot_common_launch/config/maps/` if not found.

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch robot_common_launch navigation_isaac_gt.launch.py robot:=fiveages_w2r map:=german_poc nav2_profile:=map_only
```

You can also pass `map.yaml` explicitly or use an absolute path. Sub-paths may omit the suffix, for example `map:=german_poc/map` is equivalent to `german_poc/map.yaml`.
