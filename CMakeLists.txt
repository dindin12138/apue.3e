cmake_minimum_required(VERSION 3.10)
project(apue_examples C)

set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

set(CMAKE_C_STANDARD 11)
set(CMAKE_C_STANDARD_REQUIRED ON)

set(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/bin)

include_directories(include)

file(GLOB LIB_SOURCES "src/lib/*.c")

if(LIB_SOURCES)
  add_library(apue_lib STATIC ${LIB_SOURCES})
  message(STATUS "Created static library 'apue_lib' from sources in src/lib/")
endif()

file(GLOB_RECURSE EXEC_SOURCES "src/*.c")

if(LIB_SOURCES)
  list(FILTER EXEC_SOURCES EXCLUDE REGEX ".*/lib/.*")
endif()

foreach(EXEC_SOURCE ${EXEC_SOURCES})
  get_filename_component(EXECUTABLE_NAME ${EXEC_SOURCE} NAME_WE)
  add_executable(${EXECUTABLE_NAME} ${EXEC_SOURCE})
  if(TARGET apue_lib)
    target_link_libraries(${EXECUTABLE_NAME} PRIVATE apue_lib)
  endif()
endforeach()

message(
  STATUS
    "All executables will be generated in: ${CMAKE_RUNTIME_OUTPUT_DIRECTORY}")
