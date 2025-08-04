add_library(glad src/gl.c)
target_include_directories(glad PUBLIC
  ${CMAKE_SOURCE_DIR}/external/glad/include
)
