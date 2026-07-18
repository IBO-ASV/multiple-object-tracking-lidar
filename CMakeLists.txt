cmake_minimum_required(VERSION 3.8)
project(multi_object_tracking_lidar)

if(NOT CMAKE_CXX_STANDARD)
  set(CMAKE_CXX_STANDARD 14)
endif()

find_package(ament_cmake REQUIRED)
find_package(geometry_msgs REQUIRED)
find_package(OpenCV REQUIRED)
find_package(PCL REQUIRED COMPONENTS common filters kdtree search segmentation)
find_package(pcl_conversions REQUIRED)
find_package(rclcpp REQUIRED)
find_package(sensor_msgs REQUIRED)
find_package(std_msgs REQUIRED)
find_package(visualization_msgs REQUIRED)

add_executable(kf_tracker src/main.cpp)
target_include_directories(kf_tracker PRIVATE
  include
  ${OpenCV_INCLUDE_DIRS}
  ${PCL_INCLUDE_DIRS}
)
target_compile_definitions(kf_tracker PRIVATE ${PCL_DEFINITIONS})
ament_target_dependencies(kf_tracker
  geometry_msgs
  pcl_conversions
  rclcpp
  sensor_msgs
  std_msgs
  visualization_msgs
)
target_link_libraries(kf_tracker ${OpenCV_LIBRARIES} ${PCL_LIBRARIES})

install(TARGETS kf_tracker
  DESTINATION lib/${PROJECT_NAME}
)

ament_package()
