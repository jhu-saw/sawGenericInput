# SPDX-License-Identifier: MIT OR LicenseRef-CISST
# Copyright (c) 2026 Johns Hopkins University

cmake_minimum_required (VERSION 3.16)
project (sawGenericInputShare VERSION 1.0.0)
install (DIRECTORY ${CMAKE_CURRENT_SOURCE_DIR}/
  DESTINATION share/sawGenericInput
  COMPONENT sawGenericInput-Share
  PATTERN CMakeLists.txt EXCLUDE)
install (FILES ../../README.md
  DESTINATION share/sawGenericInput
  COMPONENT sawGenericInput-Share)
