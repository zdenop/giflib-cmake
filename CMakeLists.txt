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

set(GIFLIB_PUBLIC_HEADERS
  gif_lib.h
)

set(GIFLIB_PRIVATE_HEADERS
  gif_hash.h
  gif_lib_private.h
)

add_library(giflib
  ${GIFLIB_SOURCES}
  ${GIFLIB_PUBLIC_HEADERS}
  ${GIFLIB_PRIVATE_HEADERS}
)

add_library(giflib::giflib ALIAS giflib)
add_library(giflib::gif ALIAS giflib)
add_library(GIF::GIF ALIAS giflib)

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
  OUTPUT_NAME giflib
  EXPORT_NAME GIF
  VERSION ${PROJECT_VERSION}
  SOVERSION 7
  C_EXTENSIONS OFF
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

install(TARGETS giflib
  EXPORT giflib-targets
  RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
  LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
  ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR}
  INCLUDES DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}
)

install(FILES ${GIFLIB_PUBLIC_HEADERS}
  DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}
)

install(EXPORT giflib-targets
  FILE giflib-targets.cmake
  NAMESPACE giflib::
  DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/giflib
)

file(WRITE "${CMAKE_CURRENT_BINARY_DIR}/giflib-config.cmake" [=[
include("${CMAKE_CURRENT_LIST_DIR}/giflib-targets.cmake")

# Compatibility targets used by the xbmc fork, vcpkg and CMake's FindGIF.
if(NOT TARGET giflib::gif)
  add_library(giflib::gif INTERFACE IMPORTED)
  set_property(TARGET giflib::gif PROPERTY INTERFACE_LINK_LIBRARIES giflib::giflib)
endif()

if(NOT TARGET GIF::GIF)
  add_library(GIF::GIF ALIAS gif INTERFACE IMPORTED)
  set_property(TARGET GIF::GIF PROPERTY INTERFACE_LINK_LIBRARIES giflib::giflib)
endif()
]=])

write_basic_package_version_file(
  "${CMAKE_CURRENT_BINARY_DIR}/giflib-config-version.cmake"
  VERSION ${PROJECT_VERSION}
  COMPATIBILITY AnyNewerVersion
)

install(FILES
  "${CMAKE_CURRENT_BINARY_DIR}/giflib-config.cmake"
  "${CMAKE_CURRENT_BINARY_DIR}/giflib-config-version.cmake"
  DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/giflib
)

if(MSVC AND BUILD_SHARED_LIBS)
    install(FILES $<TARGET_PDB_FILE:gif> DESTINATION ${CMAKE_INSTALL_BINDIR} OPTIONAL)
endif()
