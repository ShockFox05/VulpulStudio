cmake_minimum_required(VERSION 3.25...3.31)
project(VulpulStudio VERSION 0.0.1 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 23)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

add_executable(VulpulStudio
        src/main.cpp
)

target_include_directories(VulpulStudio
        PRIVATE
        ${CMAKE_CURRENT_SOURCE_DIR}/src
)
