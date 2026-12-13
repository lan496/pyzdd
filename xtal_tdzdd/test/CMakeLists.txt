cmake_minimum_required(VERSION 3.16)

project(test_xtal_tdzdd CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED True)
set(CMAKE_POSITION_INDEPENDENT_CODE ON)

# Fetch TdZdd and GoogleTest
include(FetchContent)
FetchContent_Declare(
  tdzdd
  GIT_REPOSITORY https://github.com/kunisura/TdZdd.git
  GIT_TAG        0073b8d2dd4b053002d17f342eb26467ad6ac2e8
)
FetchContent_Declare(
  googletest
  # v1.18.0
  URL https://github.com/google/googletest/archive/063de7e9578f82b369302001269680b4b1553359.zip
)
FetchContent_MakeAvailable(tdzdd)
FetchContent_MakeAvailable(googletest)

# Include TdZdd
include_directories(${tdzdd_SOURCE_DIR}/include)
# include(CMakePrintHelpers)
# cmake_print_variables(tdzdd_SOURCE_DIR)

include_directories(../)

add_compile_options(-O3 -Wall -Winit-self -Wlogical-op -fsanitize=address)
add_link_options(-fsanitize=address)

enable_testing()
include(GoogleTest)
foreach(TESTCASE IN ITEMS
        test_choice test_combination test_simpath test_stpath test_spanning_forest
        test_permutation test_superperiodic test_structure_enumeration
        test_induced_graph test_sro)
  add_executable(${TESTCASE} ${TESTCASE}.cpp)
  target_link_libraries(${TESTCASE} gtest_main)
  gtest_discover_tests(${TESTCASE})
endforeach()
