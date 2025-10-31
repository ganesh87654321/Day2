cmake_minimum_required(VERSION 3.10)
project(Calculator)
set(CMAKE_CXX_STANDARD 17)

include_directories(include)

add_executable(calculator
    src/main.cpp
    src/add.cpp
    src/sub.cpp
)
