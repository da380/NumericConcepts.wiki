# Installation Guide

**NumericConcepts** is a header-only library, making it simple to integrate into any C++20 project. The recommended method is to use CMake's `FetchContent` module, which automates the process of downloading and configuring the library.

---

## Requirements

* **C++20**: A C++20 compatible compiler (e.g., GCC 10+, Clang 12+, MSVC v19.29+).
* **CMake**: CMake version 3.14 or higher.

---

## Using CMake and FetchContent

Add the following commands to your project's `CMakeLists.txt` file.

```cmake
# CMakeLists.txt

cmake_minimum_required(VERSION 3.14)
project(MyAwesomeProject CXX)

# Ensure C++20 standard is used
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# Include the FetchContent module to manage dependencies
include(FetchContent)

# 1. Declare the NumericConcepts dependency
#    (Replace with the actual repository URL)
FetchContent_Declare(
  NumericConcepts
  GIT_REPOSITORY "[https://github.com/your-org/NumericConcepts.git](https://github.com/your-org/NumericConcepts.git)"
  GIT_TAG        "main" # Or a specific release tag, e.g., v1.0.0
)

# 2. Make the dependency's targets available
FetchContent_MakeAvailable(NumericConcepts)

# 3. Link the library to your target
add_executable(MyAwesomeApp main.cpp)
target_link_libraries(MyAwesomeApp PRIVATE NumericConcepts)