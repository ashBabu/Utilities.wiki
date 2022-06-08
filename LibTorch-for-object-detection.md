LibTorch object detection C++ tutorial is provided [here](https://krshrimali.github.io/categories/pytorch/)

Sometimes a *very strange* error occurs when some libraries (for example `yaml-cpp`) is used together with `libtorch`. The error says `undefined reference to ...`. This [link](https://github.com/pytorch/pytorch/issues/19353) gives a solution to this. What I did was to download the `(cxx11 ABI)` version from [here](https://download.pytorch.org/libtorch/cu113/libtorch-cxx11-abi-shared-with-deps-1.11.0%2Bcu113.zip). This corresponds to `LibTorch with cuda 11.3`. The `CMakeLists.txt` then became 

```
cmake_minimum_required(VERSION 3.8.0)
set(CMAKE_CXX_STANDARD_REQUIRED TRUE)
set(CMAKE_CXX_STANDARD 14)
project(load_torchscript_example LANGUAGES CXX CUDA)
enable_language(CUDA)

find_package(yaml-cpp REQUIRED)
message(STATUS "yaml-cpp_INCLUDE_DIRS = ${YAML_CPP_INCLUDE_DIR}")
message(STATUS "yaml-cpp_LIBS = ${YAML_CPP_LIBRARIES}")


set(CMAKE_PREFIX_PATH "/home/ash/Ash/C++/test_ash/test/realsense_opencv/torchscript/libtorch/share/cmake/Torch/")
find_package(Torch REQUIRED)
set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} ${TORCH_CXX_FLAGS}")
message(STATUS "torch_LIBS = ${TORCH_LIBRARIES}")

if(NOT Torch_FOUND)
    message(FATAL_ERROR "Pytorch Not Found!")
endif(NOT Torch_FOUND)

find_package( OpenCV 3.2 REQUIRED )
#find_package( OpenCV 4.5.5 REQUIRED )
message(STATUS "OpenCV_INCLUDE_DIRS = ${OpenCV_INCLUDE_DIRS}")
message(STATUS "OpenCV_LIBS = ${OpenCV_LIBS}")

include_directories(
        ${OpenCV_INCLUDE_DIRS}
        ${YAML_CPP_INCLUDE_DIR}
)
add_executable(
    ${PROJECT_NAME}
    load_trochscript.cpp
    ../cv-helpers.hpp
)

target_link_libraries(
    ${PROJECT_NAME}
        ${YAML_CPP_LIBRARIES}
#        ${DEPENDENCIES}
        ${OpenCV_LIBS}
        ${TORCH_LIBRARIES}
)
set_property(TARGET ${PROJECT_NAME} PROPERTY CXX_STANDARD 14)


####################################
####  Gtest ##################
####################################


enable_testing()
include(FetchContent)
FetchContent_Declare(
        googletest
        URL https://github.com/google/googletest/archive/609281088cfefc76f9d0ce82e1ff6c30cc3591e5.zip
)
set(gtest_force_shared_crt ON CACHE BOOL "" FORCE)
FetchContent_MakeAvailable(googletest)

include_directories(${gtest_SOURCE_DIR}/include ${gtest_SOURCE_DIR})
add_executable(
        yaml_test
        test.cpp
)
include_directories(
        ${YAML_CPP_INCLUDE_DIR}
)
target_link_libraries(
        yaml_test
        ${YAML_CPP_LIBRARIES}
        gtest
#        gtest_main
)
add_test( yaml_test yaml_test)

```