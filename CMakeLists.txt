cmake_minimum_required(VERSION 3.20)
project(viewer LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

find_package(glfw3 REQUIRED)     # GLFW は pacman のまま
find_package(OpenGL REQUIRED)

set(IMGUI  ${CMAKE_CURRENT_SOURCE_DIR}/libs/third_party/imgui)
set(IMPLOT ${CMAKE_CURRENT_SOURCE_DIR}/libs/third_party/implot)
add_library(gui STATIC
  ${IMGUI}/imgui.cpp ${IMGUI}/imgui_draw.cpp ${IMGUI}/imgui_tables.cpp ${IMGUI}/imgui_widgets.cpp
  ${IMGUI}/backends/imgui_impl_glfw.cpp ${IMGUI}/backends/imgui_impl_opengl3.cpp
  ${IMPLOT}/implot.cpp ${IMPLOT}/implot_items.cpp)
target_include_directories(gui PUBLIC ${IMGUI} ${IMGUI}/backends ${IMPLOT})
target_link_libraries(gui PUBLIC glfw OpenGL::GL)