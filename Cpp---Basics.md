### Notes from [A Tour of C++](https://www.amazon.co.uk/Tour-C-Depth/dp/0321958314)
* `const` does runtime checking while `constexpr` does compile time checking
* use error checks like `std::assert(p!=nullptr)` or `std::static_assert(speed>max_speed, "cant go that fast")`


### [unary predicate ](https://stackoverflow.com/questions/50450373/how-do-i-define-a-unary-predicate-for-copy-if-etc-in-c)

### Best resource on Modern CMake
Available [here](https://hsf-training.github.io/hsf-training-cmake-webpage/)

#### 1. Build [explanation](https://hsf-training.github.io/hsf-training-cmake-webpage/02-building/index.html)
```
cmake -S . -B build
cmake --build build
cmake --build build -t test
```
#### 2. Write first CMakeLists.txt [explanation](https://hsf-training.github.io/hsf-training-cmake-webpage/03-cmakelists/index.html)
```
cmake_minimum_required(VERSION 3.15...3.21)

project(MyProject
  VERSION
    1.0
  DESCRIPTION
    "Very nice project"
  LANGUAGES
    CXX
)

add_executable(myexample simple.cpp)
```
### install ccmake
* `sudo apt install cmake-curses-gui`

### Book references:
* [Comprehensive List From StackOverFLow](https://stackoverflow.com/questions/388242/the-definitive-c-book-guide-and-list)
* [Rule of Three/Five](https://en.wikipedia.org/wiki/Rule_of_three_%28C%2B%2B_programming%29)

### Tips on writing CMakeLists.txt
* For custom packages which are built using the command ```sudo make install```, the package name to be used in ```find_package(pkg_name REQUIRED)``` may not be obvious. It should generate a file under ```<install-path>/lib/cmake/<package-name>``` called something like ```<package-name>Config.cmake```

* ```cmake -S /path_to_src -B /path_to_build_dir ```   # -S is source directory where the CMakeLists.txt is and -B path to the build folder

### How to install C++ programs in linux

Extract the contents and change in the directory

```./configure```\
``` make```\
```sudo make install ```
```sudo ldconfig```

OR 

for example

```git clone https://gitlab.com/libeigen/eigen.git ```\
``` cd eigen ```\
``` mkdir build ```\
``` cd build ```\
``` cmake .. ```

``` make install DESTDIR=/path/to/your/destination```  OR ```sudo make install``` 


### Update cmake
##### Binary
* ``` sudo apt-get install cmake ```  # may not be the latest
##### Source
* Download the latest ```.tar.gz``` version from [here](https://cmake.org/download/)
* ```cd $CMAKE_DOWNLOAD_PATH```
* ```./configure ```
* ```make```
* ```sudo make install```
* Might have to reboot

OR
* ```wget -O - https://apt.kitware.com/keys/kitware-archive-latest.asc 2>/dev/null | gpg --dearmor - | sudo tee /etc/apt/trusted.gpg.d/kitware.gpg >/dev/null```
* ``` sudo apt-add-repository 'deb https://apt.kitware.com/ubuntu/ bionic main'```  # for ubuntu 18.04
 ``` sudo apt-add-repository 'deb https://apt.kitware.com/ubuntu/ focal main'```   # for ubuntu 20.04
* ```sudo apt update```
* ```sudo apt install kitware-archive-keyring```
* ```sudo rm /etc/apt/trusted.gpg.d/kitware.gpg```
