cmake_minimum_required(VERSION 3.14)
project(fiveages_w2r_description)

find_package(ament_cmake REQUIRED)

install(
		DIRECTORY urdf xacro config
		DESTINATION share/${PROJECT_NAME}/
)

ament_package()