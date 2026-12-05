# Writing CMakeLists


A **CMakeLists.txt** file is essentially a set of instructions that tells CMake how to build a C or C++ project. Instead of manually compiling every source file, linking libraries, and specifying compiler flags, you describe project in a **CMakeLists.txt** file and let CMake handle the build configuration.


```mermaid
flowchart TD
    B[CMakeLists.txt] --> U[CMake]
    U --> C[Make / Ninja / MSBuild]
    C --> F[Compiler and linker]
    F --> O[Executable or library]
```

We can consider a simple example of a project in C++ first

```text
my_project/
├── CMakeLists.txt
├── main.cpp
```


```cmake
cmake_minimum_required(VERSION 3.16)
project(MyProject LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_executables(myapp main.cpp)

```


### Understanding each line

`cmake_minimum_required(VERSION 3.16)` :  This specifies the version of CMake needed to build your project.

`project(MyProject LANGUAGES CXX` : This defines the project name and programming languages. 
* `CXX` – C++
* `C` – C
* `C CXX` – Both C and C++

`add_executable(myapp main.cpp`: Tells CMake to create an executable named `myapp` using main.cpp

 **The general syntax is:**
 `add_executable(target_name source_files...)`

	A target is something you want CMake to build, such as an 
	executable or a library.

### How to build and run the project

First, configure the project:
`cmake -S . -B build`

Here `-S` specifies the source directory and `-B` specifies the build directory.

Then, build the project:

`cmake --build build`

Finally, on linux or macOS with a typical single-configuration generator:
`./build/myapp`

### Building a project with multiple files 

```text
MyProject/
├── CMakeLists.txt
├── src/
	├── main.cpp
	├── calculator.cpp
├── include/
	├── calculator.h
```

For this project CMakeLists.txt would look like this

```cmake
cmake_minimum_required(VERSION 3.16)
project(MyProject LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_executable(myapp
	src/main.cpp
	src/calculator.cpp
)
target_include_directories(myapp PRIVATE include)
```

`target_include_directories(myapp PRIVATE include)`: Tells the compiler where to look for header files.

This allows you write:
```cpp
#include "calculator.h"
```

Instead of 

```cpp
#include "../include/calculator.h"
```


### Creating and linking libraries

Rather than compiling everything directly into your executable, you can organise your code into libraries.

```cmake
cmake_minimum_required(VERSION 3.16)

project(MyProject LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# create a library
add_library(calculator STATIC
	src/calculator.cpp
)

# set the library's header directory
target_include_directories(calculator PUBLIC 
	include
)

# create the executable
add_executable(myapp
	src/main.cpp
)

# link the library to the executable
target_link_libraries(myapp PRIVATE
	calculator
)
```

```mermaid
flowchart TD
CALC["calculator.cpp"]
MAIN["main.cpp"]
CALC --> LIB["calculator Static library"]
LIB --> LNK["Linker"]
MAIN --> LNK["Linker"]
LNK --> APP["myapp executable"]

```

The two important commands here are:

```cmake
add_library(calculator STATIC src/calculator.cpp)
```

The snippet above create a static library

```
target_link_libraries(myapp PRIVATE calculator)
```

This makes the executable depend on and link against the library. CMake automatically handles the build dependency.

### Understanding PRIVATE, PUBLIC, AND INTERFACE


| Keyword     | Applies to the target itself | Applies to target that consume it |
| ----------- | ---------------------------- | --------------------------------- |
| `PRIVATE`   | Yes                          | No                                |
| `PUBLIC`    | Yes                          | Yes                               |
| `INTERFACE` | No                           | Yes                               |
