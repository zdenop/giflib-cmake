cmake_minimum_required(VERSION 3.16)

project(giflib VERSION 6.1.3 LANGUAGES C)

include(GNUInstallDirs)
include(CMakePackageConfigHelpers)
include(CheckSymbolExists)

option(BUILD_SHARED_LIBS "Build giflib as a shared library" OFF)

set(GIFLIB_SOURCES
  dgif_lib.c
  egif_lib.c
  gifalloc.c
  gif_err.c
  gif_font.c
  gif_hash.c
  openbsd-reallocarray.c
  quantize.c
)

if(WIN32 AND BUILD_SHARED_LIBS)
  # GifAsciiTable8x8 is a data symbol, so WINDOWS_EXPORT_ALL_SYMBOLS is not enough.
  list(APPEND GIFLIB_SOURCES "${CMAKE_CURRENT_SOURCE_DIR}/gif.def")
endif()

set(GIFLIB_PUBLIC_HEADERS gif_lib.h)
set(GIFLIB_PRIVATE_HEADERS gif_hash.h gif_lib_private.h)

add_library(giflib
  ${GIFLIB_SOURCES}
  ${GIFLIB_PUBLIC_HEADERS}
  ${GIFLIB_PRIVATE_HEADERS}
)

# Names usable when giflib is added with add_subdirectory()/FetchContent.
# The same names are provided by the installed package config (see below).
add_library(giflib::giflib ALIAS giflib)
add_library(giflib::gif    ALIAS giflib)
add_library(giflib::GIF    ALIAS giflib)
add_library(gif::gif       ALIAS giflib)
add_library(GIF::GIF       ALIAS giflib)

if(MSVC)
  # Match the debug naming convention used by the old xbmc CMake fork.
  set_target_properties(giflib PROPERTIES DEBUG_POSTFIX "d")
  target_compile_definitions(giflib PRIVATE
    _CRT_SECURE_NO_WARNINGS
    _CRT_NONSTDC_NO_DEPRECATE
  )
endif()

set_target_properties(giflib PROPERTIES
  C_STANDARD 99
  C_STANDARD_REQUIRED ON
  C_EXTENSIONS OFF
  OUTPUT_NAME giflib
  EXPORT_NAME GIF
  VERSION ${PROJECT_VERSION}
  SOVERSION 7
)

target_compile_features(giflib PRIVATE c_std_99)

target_include_directories(giflib
  PUBLIC
    $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}>
    $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}>
)

check_symbol_exists(reallocarray "stdlib.h" HAVE_REALLOCARRAY)
if(HAVE_REALLOCARRAY)
  target_compile_definitions(giflib PRIVATE HAVE_REALLOCARRAY)
endif()

# ------------------------------------------------------------------ install
install(TARGETS giflib
  EXPORT giflib-targets
  RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
  LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
  ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR}
  INCLUDES DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}
)

install(FILES ${GIFLIB_PUBLIC_HEADERS} DESTINATION ${CMAKE_INSTALL_INCLUDEDIR})

if(MSVC AND BUILD_SHARED_LIBS)
  install(FILES $<TARGET_PDB_FILE:giflib>
          DESTINATION ${CMAKE_INSTALL_BINDIR} OPTIONAL)
endif()

set(GIFLIB_CMAKE_DIR ${CMAKE_INSTALL_LIBDIR}/cmake/giflib)

# Exported target: giflib::GIF
install(EXPORT giflib-targets
  FILE giflib-targets.cmake
  NAMESPACE giflib::
  DESTINATION ${GIFLIB_CMAKE_DIR}
)

# ---- package config -------------------------------------------------------
# CMake looks for <lowercase-name>-config.cmake or <Name>Config.cmake, so:
#   find_package(giflib) -> giflib-config.cmake
#   find_package(gif)    -> gif-config.cmake
#   find_package(GIF)    -> gif-config.cmake (lower-case variant is tried too)
# Both live in <prefix>/lib/cmake/giflib, which CMake finds for all three names
# (the <name>* directory match is case-insensitive).
# Targets provided: giflib::GIF giflib::giflib giflib::gif gif::gif GIF::GIF
set(_cfg "${CMAKE_CURRENT_BINARY_DIR}/giflib-config.cmake")
file(WRITE "${_cfg}" "set(GIFLIB_VERSION \"${PROJECT_VERSION}\")\n")
file(APPEND "${_cfg}" [=[
if(NOT TARGET giflib::GIF)
  include("${CMAKE_CURRENT_LIST_DIR}/giflib-targets.cmake")
endif()

foreach(_giflib_alias giflib::giflib giflib::gif gif::gif GIF::GIF)
  if(NOT TARGET ${_giflib_alias})
    add_library(${_giflib_alias} INTERFACE IMPORTED)
    set_property(TARGET ${_giflib_alias} PROPERTY
                 INTERFACE_LINK_LIBRARIES giflib::GIF)
  endif()
endforeach()
unset(_giflib_alias)

# Variables compatible with CMake's FindGIF module.
get_target_property(GIF_INCLUDE_DIR giflib::GIF INTERFACE_INCLUDE_DIRECTORIES)
set(GIF_INCLUDE_DIRS "${GIF_INCLUDE_DIR}")
set(GIF_LIBRARIES giflib::GIF)
set(GIF_VERSION "${GIFLIB_VERSION}")
]=])

# gif-config.cmake serves find_package(gif) and find_package(GIF).
file(WRITE "${CMAKE_CURRENT_BINARY_DIR}/gif-config.cmake"
  "include(\"\${CMAKE_CURRENT_LIST_DIR}/giflib-config.cmake\")\n")

write_basic_package_version_file(
  "${CMAKE_CURRENT_BINARY_DIR}/giflib-config-version.cmake"
  VERSION ${PROJECT_VERSION}
  COMPATIBILITY SameMajorVersion
)
write_basic_package_version_file(
  "${CMAKE_CURRENT_BINARY_DIR}/gif-config-version.cmake"
  VERSION ${PROJECT_VERSION}
  COMPATIBILITY SameMajorVersion
)

install(FILES
  "${CMAKE_CURRENT_BINARY_DIR}/giflib-config.cmake"
  "${CMAKE_CURRENT_BINARY_DIR}/giflib-config-version.cmake"
  "${CMAKE_CURRENT_BINARY_DIR}/gif-config.cmake"
  "${CMAKE_CURRENT_BINARY_DIR}/gif-config-version.cmake"
  DESTINATION ${GIFLIB_CMAKE_DIR}
)
