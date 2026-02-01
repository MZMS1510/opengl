cmake_minimum_required(VERSION 3.10.0)
project(opengl VERSION 0.1.0 LANGUAGES C CXX)

SET(CMAKE_CXX_STANDARD 17)
SET(CMAKE_CXX_STANDARD_REQUIRED ON)

set(GLFW_BUILD_EXAMPLES OFF CACHE BOOL "" FORCE)
set(GLFW_BUILD_TESTS OFF CACHE BOOL "" FORCE)
set(GLFW_BUILD_DOCS OFF CACHE BOOL "" FORCE)
set(GLFW_INSTALL OFF CACHE BOOL "" FORCE)
set(OpenGL_GL_PREFERENCE GLVND)

add_subdirectory(external/glfw)

find_package(OpenGL REQUIRED)

add_executable(opengl src/main.cpp external/glad/src/glad.c)

target_include_directories(opengl PRIVATE 
  external/glad/include 
  external/glfw/include
)

target_link_libraries(opengl glfw OpenGL::GL dl)