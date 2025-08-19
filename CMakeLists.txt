cmake_minimum_required(VERSION 3.31)
project(TestProject)

set(CMAKE_CXX_STANDARD 20)

set(RAYLIB_VERSION 5.5)

# Try to find raylib locally
find_package(raylib ${RAYLIB_VERSION} QUIET)

# If not found, use FetchContent to download and build it
if (NOT raylib_FOUND)
    include(FetchContent)
    FetchContent_Declare(
            raylib
            URL https://github.com/raysan5/raylib/archive/refs/tags/${RAYLIB_VERSION}.tar.gz
    )

    # Don't build raylib examples
    set(BUILD_EXAMPLES OFF CACHE BOOL "" FORCE)

    FetchContent_MakeAvailable(raylib)
endif()

# Define your executable
add_executable(TestProject main.cpp
        grid.h
        grid.cpp
        block.h
        position.h
        position.cpp
        colors.h
        colors.cpp
        block.cpp
        blocks.cpp
        game.h
        game.cpp)

# Link raylib to your project
target_link_libraries(TestProject PRIVATE raylib)

# Optional: link platform-specific dependencies for Linux
if (UNIX AND NOT APPLE)
    target_link_libraries(TestProject PRIVATE m pthread dl rt X11)
endif()

file(COPY Font DESTINATION ${CMAKE_BINARY_DIR})