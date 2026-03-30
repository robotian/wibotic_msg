cmake_minimum_required(VERSION 3.8)
project(wibotic_msg)

# Default to C++17 (Standard for modern ROS 2)
if(NOT CMAKE_CXX_STANDARD)
  set(CMAKE_CXX_STANDARD 17)
endif()

if(CMAKE_COMPILER_IS_GNUCXX OR CMAKE_CXX_COMPILER_ID MATCHES "Clang")
  add_compile_options(-Wall -Wextra -Wpedantic)
endif()

# 1. Find ROS 2 Build dependencies
find_package(ament_cmake REQUIRED)
find_package(rosidl_default_generators REQUIRED)
find_package(std_msgs REQUIRED)

# 2. Define the messages and services
set(msg_files
  "msg/WiBoticInfo.msg"
)

set(srv_files
  "srv/ReadParameter.srv"
  "srv/WriteParameter.srv"
  "srv/ListParameters.srv"
  "srv/SaveParameters.srv"
)

# 3. Generate the interfaces (This replaces add_message_files and generate_messages)
rosidl_generate_interfaces(${PROJECT_NAME}
  ${msg_files}
  ${srv_files}
  DEPENDENCIES std_msgs
)

# 4. Export the package
ament_package()