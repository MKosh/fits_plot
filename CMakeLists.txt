cmake_minimum_required(VERSION 3.24)

set(CMAKE_EXPORT_COMPILE_COMMANDS on)
set(CMAKE_CXX_COMPILER clang++)
set(CMAKE_C_COMPILER clang)
set(CMAKE_CXX_STANDARD 23)

project(stuff LANGUAGES C CXX)

include(FetchContent)

find_package(glfw3 REQUIRED)
find_package(OpenGL::OpenGL)

find_package(imgui QUIET)
if (NOT TARGET imgui::imgui)
  message(STATUS " ImGui not found on system. Fetching content")
  FetchContent_Declare(
    imgui
    GIT_REPOSITORY https://github.com/ocornut/imgui.git
    GIT_TAG v1.91.0-docking
  )
  FetchContent_MakeAvailable(imgui)
  set(IMGUI_SRC "${CMAKE_BINARY_DIR}/_deps/imgui-src")
endif()

find_package(implot QUIET)
if (NOT TARGET implot::implot)
  message(STATUS " ImPlot not found on system. Fetching content")
  FetchContent_Declare(
    implot
    GIT_REPOSITORY https://github.com/epezent/implot
    GIT_TAG f156599faefe316f7dd20fe6c783bf87c8bb6fd9
  )
  FetchContent_MakeAvailable(implot)
  set(IMPLOT_SRC "${CMAKE_BINARY_DIR}/_deps/implot-src")
endif()

find_package(cfitsio QUIET)
if (NOT TARGET cfitsio)
  message(STATUS " cfitsio not found on system. Fetching content")
  FetchContent_Declare(
    cfitsio
    GIT_REPOSITORY https://github.com/HEASARC/cfitsio
    GIT_TAG 6bce5691d8131df5023f0534c7f76d5388c4ff2a
  )
  FetchContent_MakeAvailable(cfitsio)
  set(CFITSIO_SRC "${CMAKE_BINARY_DIR}/_deps/cfitsio-src")
endif()



add_subdirectory(external)
add_subdirectory(src)
