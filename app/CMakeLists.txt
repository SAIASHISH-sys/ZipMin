cmake_minimum_required(VERSION 3.16)
project(zipmin VERSION 1.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

set(CMAKE_AUTOMOC ON)
set(CMAKE_AUTOUIC ON)
set(CMAKE_AUTORCC ON)

# Find Qt6 components
find_package(Qt6 REQUIRED COMPONENTS Widgets)

# Define your executable using your main.cpp
add_executable(zipmin main.cpp)

# Link Qt6 to your executable
target_link_libraries(zipmin PRIVATE Qt6::Widgets)