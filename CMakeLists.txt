cmake_minimum_required(VERSION 3.20) #cmake version

project(web_server VERSION 0.1.0 LANGUAGES CXX) #project name, version, language

set(CMAKE_CXX_STANDARD 23) #language c++ version
set(CMAKE_CXX_STANDARD_REQUIRED ON) #enforces that the compiler uses c++23 and if it goes to older version then gives fatal configuration error
set(CMAKE_CXX_EXTENSIONS OFF) #any compiler extensions are disabled

add_executable(web_server src/main.cpp) #target source code

target_compile_options(web_server PRIVATE -Wall -Wextra -Wpedantic) #flags are applied while compiling the code, makes sure that it isnt anywhere other than the webserver(private)
