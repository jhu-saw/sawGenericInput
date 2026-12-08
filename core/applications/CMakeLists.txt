# SPDX-License-Identifier: MIT OR LicenseRef-CISST
# Copyright (c) 2026 Johns Hopkins University

cmake_minimum_required (VERSION 3.16)
project (sawGenericInputApplications VERSION 1.0.0)
if (sawGenericInput_WITH_QT)
  add_subdirectory (evdev-configurator)
endif ()
