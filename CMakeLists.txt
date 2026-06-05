cmake_minimum_required(VERSION 3.8)
project(siyi_msgs)

if(CMAKE_COMPILER_IS_GNUCXX OR CMAKE_CXX_COMPILER_ID MATCHES "Clang")
  add_compile_options(-Wall -Wextra -Wpedantic)
endif()

find_package(ament_cmake REQUIRED)
find_package(rosidl_default_generators REQUIRED)
find_package(std_msgs REQUIRED)
find_package(geometry_msgs REQUIRED)
find_package(builtin_interfaces REQUIRED)

set(msg_files
  "msg/GimbalAttitude.msg"
  "msg/LaserDistance.msg"
  "msg/GimbalInfo.msg"
  "msg/ZoomInfo.msg"
  "msg/AITrackingTarget.msg"
  "msg/FirmwareVersion.msg"
  "msg/GimbalRateCmd.msg"
  "msg/GimbalAttitudeCmd.msg"
  "msg/GimbalSaturation.msg"
)

set(srv_files
  "srv/SetGimbalAttitude.srv"
  "srv/SetGimbalSpeed.srv"
  "srv/CenterGimbal.srv"
  "srv/SetAbsoluteZoom.srv"
  "srv/ManualZoom.srv"
  "srv/AutoFocus.srv"
  "srv/ManualFocus.srv"
  "srv/TakePhoto.srv"
  "srv/StartRecording.srv"
  "srv/StopRecording.srv"
  "srv/GetFirmwareVersion.srv"
  "srv/GetGimbalInfo.srv"
  "srv/SetOSD.srv"
  "srv/SetLaserRanging.srv"
  "srv/GetLaserDistance.srv"
  "srv/SetPseudoColor.srv"
  "srv/SetGimbalMode.srv"
)

if(msg_files AND srv_files)
  rosidl_generate_interfaces(${PROJECT_NAME}
    ${msg_files}
    ${srv_files}
    DEPENDENCIES std_msgs geometry_msgs builtin_interfaces
  )
endif()

ament_export_dependencies(rosidl_default_runtime)
ament_package()
