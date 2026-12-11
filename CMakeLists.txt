cmake_minimum_required(VERSION 3.16)
project(minisql_engine LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

add_library(minisql_core STATIC
  src/minidb.cpp
  src/sqlexpr.cpp
  src/table.cpp
  src/database.cpp
)

target_include_directories(minisql_core PRIVATE include)

if (MSVC)
  target_compile_options(minisql_core PRIVATE /W4)
else()
  target_compile_options(minisql_core PRIVATE -Wall -Wextra -pedantic)
endif()
