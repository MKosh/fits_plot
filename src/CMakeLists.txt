add_executable(main main.cc)

target_include_directories(main PUBLIC
  ${CMAKE_SOURCE_DIR}/external
  ${CMAKE_SOURCE_DIR}/external/glad/include
  ${IMGUI_SRC}
  ${IMGUI_SRC}/backends
  ${IMPLOT_SRC}
)

target_link_libraries(main PUBLIC
  glfw
  OpenGL
  glad
  imgui
  implot
)
