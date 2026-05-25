cmake_minimum_required(VERSION 3.22)
project(LinuxAgent CXX C)

# C++17 표준 설정
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

# compile_commands.json 생성 (clangd / IDE 연동)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

# CMake 모듈 경로 추가
list(APPEND CMAKE_MODULE_PATH "${CMAKE_SOURCE_DIR}/cmake")

# 공유 패키지 (apps보다 먼저)
add_subdirectory(packages/common)
add_subdirectory(packages/proto)
add_subdirectory(packages/sdk)

# 애플리케이션
add_subdirectory(apps/agent)
add_subdirectory(apps/gateway)
add_subdirectory(apps/analyzer)