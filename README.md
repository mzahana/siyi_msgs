# siyi_msgs

Custom ROS2 message and service definitions for SIYI gimbal-camera systems.

Used by [`siyi_ros2`](https://github.com/mzahana/siyi_ros2).

---

## Installation

```bash
cd ~/ros2_ws/src
git clone git@github.com:mzahana/siyi_msgs.git
git clone git@github.com:mzahana/siyi_ros2.git

source /opt/ros/jazzy/setup.bash
cd ~/ros2_ws
colcon build --packages-select siyi_msgs siyi_ros2 --symlink-install
source install/setup.bash
```

---

## Messages

### `siyi_msgs/GimbalAttitude`

Gimbal orientation and angular rates, published at a configurable rate (default 10 Hz).

| Field | Type | Description |
|-------|------|-------------|
| `header` | `std_msgs/Header` | Timestamp and frame ID |
| `yaw_deg` | `float32` | Yaw angle (degrees) |
| `pitch_deg` | `float32` | Pitch angle (degrees) |
| `roll_deg` | `float32` | Roll angle (degrees) |
| `yaw_rate_dps` | `float32` | Yaw rate (degrees/s) |
| `pitch_rate_dps` | `float32` | Pitch rate (degrees/s) |
| `roll_rate_dps` | `float32` | Roll rate (degrees/s) |

### `siyi_msgs/LaserDistance`

Laser rangefinder measurement.

| Field | Type | Description |
|-------|------|-------------|
| `header` | `std_msgs/Header` | Timestamp and frame ID |
| `distance_m` | `float32` | Measured distance (metres) |
| `valid` | `bool` | `true` if measurement is valid |

### `siyi_msgs/AITrackingTarget`

AI tracking target bounding box, published when tracking is active.

| Field | Type | Description |
|-------|------|-------------|
| `header` | `std_msgs/Header` | Timestamp and frame ID |
| `tracking` | `bool` | `true` if a target is being tracked |
| `target_x` | `float32` | Bounding box centre X (normalised 0–1) |
| `target_y` | `float32` | Bounding box centre Y (normalised 0–1) |
| `target_w` | `float32` | Bounding box width (normalised 0–1) |
| `target_h` | `float32` | Bounding box height (normalised 0–1) |

### `siyi_msgs/GimbalInfo`

Gimbal status snapshot.

| Field | Type | Description |
|-------|------|-------------|
| `header` | `std_msgs/Header` | Timestamp and frame ID |
| `motion_mode` | `uint8` | 0=lock, 1=follow, 2=fpv |
| `mounting_dir` | `uint8` | 0=normal, 1=upside-down |
| `recording` | `bool` | Recording in progress |
| `hdr_enabled` | `bool` | HDR active |
| `zoom_level` | `float32` | Current optical zoom level |

### `siyi_msgs/ZoomInfo`

Current zoom state.

| Field | Type | Description |
|-------|------|-------------|
| `header` | `std_msgs/Header` | Timestamp and frame ID |
| `zoom_level` | `float32` | Current zoom level |
| `max_zoom` | `float32` | Maximum zoom level for this camera |

### `siyi_msgs/FirmwareVersion`

Firmware version strings (used inside `GetFirmwareVersion` service response).

| Field | Type | Description |
|-------|------|-------------|
| `camera_version` | `string` | Camera firmware version string |
| `gimbal_version` | `string` | Gimbal firmware version string |
| `zoom_version` | `string` | Zoom module firmware version string |

---

## Services

### Gimbal

| Service | Request fields | Response fields |
|---------|---------------|-----------------|
| `SetGimbalAttitude` | `float32 yaw_deg`, `float32 pitch_deg` | `bool success`, `string message`, `float32 actual_yaw_deg`, `float32 actual_pitch_deg`, `float32 actual_roll_deg` |
| `SetGimbalSpeed` | `int32 yaw_speed` (−100..100), `int32 pitch_speed` (−100..100) | `bool success`, `string message` |
| `SetGimbalMode` | `uint8 mode` (0=lock, 1=follow, 2=fpv) | `bool success`, `string message` |
| `CenterGimbal` | *(empty)* | `bool success`, `string message` |

### Camera

| Service | Request fields | Response fields |
|---------|---------------|-----------------|
| `TakePhoto` | *(empty)* | `bool success`, `string message` |
| `StartRecording` | *(empty)* | `bool success`, `string message` |
| `StopRecording` | *(empty)* | `bool success`, `string message` |
| `SetAbsoluteZoom` | `float32 zoom_level` | `bool success`, `string message`, `float32 actual_zoom` |
| `ManualZoom` | `int32 direction` (1=in, −1=out, 0=stop) | `bool success`, `string message`, `float32 current_zoom` |
| `AutoFocus` | `float32 touch_x` (0–100 %), `float32 touch_y` (0–100 %) | `bool success`, `string message` |
| `ManualFocus` | `int32 direction` (1=in, −1=out, 0=stop) | `bool success`, `string message` |
| `SetOSD` | `bool enabled` | `bool success`, `string message` |
| `SetPseudoColor` | `uint8 color_mode` (0=white_hot, 1=black_hot, 2=fusion, 3=rainbow, 4=ironbow) | `bool success`, `string message`, `uint8 actual_color_mode` |

### System / Sensor

| Service | Request fields | Response fields |
|---------|---------------|-----------------|
| `GetFirmwareVersion` | *(empty)* | `bool success`, `string message`, `string camera_version`, `string gimbal_version`, `string zoom_version` |
| `GetGimbalInfo` | *(empty)* | `bool success`, `string message`, `siyi_msgs/GimbalInfo info` |
| `SetLaserRanging` | `bool enabled` | `bool success`, `string message` |
| `GetLaserDistance` | *(empty)* | `bool success`, `string message`, `float32 distance_m`, `bool valid` |

---

## License

MIT
