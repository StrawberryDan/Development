cmake_minimum_required(VERSION 4.0)
project(StrawberryDevelopment)


if (NOT DEFINED ENV{STRAWBERRY_DEVELOPMENT_ROOT})
  set(ENV{STRAWBERRY_DEVELOPMENT_ROOT} ${CMAKE_CURRENT_SOURCE_DIR})
endif()
list(APPEND CMAKE_MODULE_PATH $ENV{STRAWBERRY_DEVELOPMENT_ROOT}/CMake)


function(find_projects out_var)
  file(GLOB dir_contents "$ENV{STRAWBERRY_DEVELOPMENT_ROOT}/*")

  set(projects "")
  foreach(x ${dir_contents})
    if(IS_DIRECTORY "${x}" AND EXISTS "${x}/CMakeLists.txt")
      message(STATUS "Found project: ${x}")
      list(APPEND projects "${x}")
    endif()
  endforeach()

  set(${out_var} ${projects} PARENT_SCOPE)
endfunction()


find_projects(projects)
foreach(p ${projects})
  message(STATUS "Adding project: ${p}")
  add_subdirectory(${p})
endforeach()
