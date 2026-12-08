cmake_minimum_required(VERSION 3.20)
project(imgui)

add_library(imgui STATIC
        imgui.cpp
        imgui_demo.cpp
        imgui_draw.cpp
        imgui_tables.cpp
        imgui_widgets.cpp
        backends/imgui_impl_glfw.cpp
        backends/imgui_impl_opengl3.cpp
)

target_include_directories(imgui PUBLIC
        .
        backends
        ../glfw/include
        ../glad/include
)

set_target_properties(imgui PROPERTIES POSITION_INDEPENDENT_CODE ON)
target_compile_options(imgui PRIVATE -fPIC)