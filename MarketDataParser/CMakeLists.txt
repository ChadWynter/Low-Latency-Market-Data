cmake_minimum_required(VERSION 3.10)

# Name your project
project(MarketDataParser VERSION 1.0 LANGUAGES CXX)

# Require C++17 standard
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# build location 
set(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/bin)

# Define the final executable name and its source file location
add_executable(MarketDataParser cpp/main.cpp)
