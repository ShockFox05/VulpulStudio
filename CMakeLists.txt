cmake_minimum_required(VERSION 3.25...3.31)
project(VulpulStudio VERSION 0.0.1 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 23)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

include(FetchContent)
FetchContent_Declare(VulpulEngine SOURCE_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../VulpulEngine/")
FetchContent_MakeAvailable(VulpulEngine)

add_executable(VulpulStudio
        src/main.cpp
)

target_link_libraries(VulpulStudio PRIVATE VulpulEngine)

target_include_directories(VulpulStudio
        PRIVATE
        ${CMAKE_CURRENT_SOURCE_DIR}/src
)
