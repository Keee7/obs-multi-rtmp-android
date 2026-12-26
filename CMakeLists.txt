cmake_minimum_required(VERSION 3.24)
project(obs-multi-rtmp VERSION 0.8.0.1 LANGUAGES C CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

find_package(OBSAndroidPlugin REQUIRED)
find_package(Qt6 REQUIRED COMPONENTS Core Gui Widgets)

set(UPSTREAM_DIR "${CMAKE_CURRENT_SOURCE_DIR}/src" CACHE PATH "Path to sorayuki/obs-multi-rtmp checkout")
if(NOT EXISTS "${UPSTREAM_DIR}/src/obs-multi-rtmp.cpp")
  message(FATAL_ERROR "Upstream source not found at UPSTREAM_DIR='${UPSTREAM_DIR}'. Clone https://github.com/sorayuki/obs-multi-rtmp.git (commit cf733de) or pass -DUPSTREAM_DIR=...")
endif()

add_library(obs-multi-rtmp MODULE
  "${CMAKE_CURRENT_SOURCE_DIR}/android-abi-note.cpp"
  "${CMAKE_CURRENT_SOURCE_DIR}/plugin-support.c"
  "${UPSTREAM_DIR}/src/pch.h"
  "${UPSTREAM_DIR}/src/obs-multi-rtmp.h"
  "${UPSTREAM_DIR}/src/obs-multi-rtmp.cpp"
  "${UPSTREAM_DIR}/src/edit-widget.h"
  "${UPSTREAM_DIR}/src/edit-widget.cpp"
  "${UPSTREAM_DIR}/src/edit-targets-dialog.h"
  "${UPSTREAM_DIR}/src/edit-targets-dialog.cpp"
  "${UPSTREAM_DIR}/src/push-widget.h"
  "${UPSTREAM_DIR}/src/push-widget.cpp"
  "${UPSTREAM_DIR}/src/json-util.hpp"
  "${UPSTREAM_DIR}/src/output-config.h"
  "${UPSTREAM_DIR}/src/output-config.cpp"
  "${UPSTREAM_DIR}/src/obs-properties-widget.h"
  "${UPSTREAM_DIR}/src/obs-properties-widget.cpp"
  "${UPSTREAM_DIR}/src/protocols.h"
  "${UPSTREAM_DIR}/src/protocols.cpp"
  "${UPSTREAM_DIR}/src/helpers.h"
  "${UPSTREAM_DIR}/src/helpers.cpp"
)

target_include_directories(obs-multi-rtmp PRIVATE
  "${CMAKE_CURRENT_SOURCE_DIR}"
  "${UPSTREAM_DIR}/src"
  "${UPSTREAM_DIR}/dep/nlohmann-json"
)

obs_android_configure_qt_plugin(obs-multi-rtmp)
