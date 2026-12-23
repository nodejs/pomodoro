cmake_minimum_required(VERSION 3.16)
project(pomodoro VERSION 0.1.0 LANGUAGES CXX) # x-release-please-version

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)
if(NOT CMAKE_BUILD_TYPE)
  set(CMAKE_BUILD_TYPE Release)
endif()

set(POMODORO_SIMDUTF_DIR "" CACHE PATH "Directory containing simdutf.h/simdutf.cpp")
set(POMODORO_FAST_FLOAT_DIR "" CACHE PATH "Directory containing fast_float/fast_float.h")
# For the comparison in the benchmark only: a directory containing toml++/toml.hpp.
set(POMODORO_TOMLPLUSPLUS_DIR "" CACHE PATH "Directory containing toml++/toml.hpp")
set(POMODORO_TOMLLANG_TOMLTEST_SUITE_DIR "${CMAKE_SOURCE_DIR}/test/toml-test"
    CACHE PATH "Directory or archive containing the toml-test suite (empty or OFF to skip)")
set(POMODORO_USE_SIMDUTF "AUTO" CACHE STRING "Use system simdutf via find_package (AUTO, ON, OFF)")
set_property(CACHE POMODORO_USE_SIMDUTF PROPERTY STRINGS AUTO ON OFF)
set(POMODORO_USE_FAST_FLOAT "AUTO" CACHE STRING "Use system fast_float via find_package (AUTO, ON, OFF)")
set_property(CACHE POMODORO_USE_FAST_FLOAT PROPERTY STRINGS AUTO ON OFF)
option(POMODORO_SANITIZE "Build tests with ASan and UBSan" OFF)
option(POMODORO_WERROR "Treat compiler warnings as errors" OFF)

include(GNUInstallDirs)

string(COMPARE EQUAL "${CMAKE_SOURCE_DIR}" "${CMAKE_CURRENT_SOURCE_DIR}" POMODORO_IS_TOP_LEVEL)
option(POMODORO_INSTALL "Generate install target" ${POMODORO_IS_TOP_LEVEL})

add_library(pomodoro src/pomodoro.cc)
add_library(pomodoro::pomodoro ALIAS pomodoro)
set_target_properties(pomodoro PROPERTIES POSITION_INDEPENDENT_CODE ON)
target_compile_features(pomodoro PUBLIC cxx_std_20)
target_compile_definitions(pomodoro
  PUBLIC POMODORO_COMPILED
  PRIVATE POMODORO_IMPLEMENTATION)
if(BUILD_SHARED_LIBS)
  target_compile_definitions(pomodoro PUBLIC POMODORO_SHARED)
  set_target_properties(pomodoro PROPERTIES
    CXX_VISIBILITY_PRESET hidden
    VISIBILITY_INLINES_HIDDEN ON)
endif()
target_include_directories(pomodoro PUBLIC
  $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
  $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}>)

if(POMODORO_SIMDUTF_DIR)
  add_library(pomodoro_simdutf OBJECT ${POMODORO_SIMDUTF_DIR}/simdutf.cpp)
  set_target_properties(pomodoro_simdutf PROPERTIES POSITION_INDEPENDENT_CODE ON)
  target_include_directories(pomodoro_simdutf PUBLIC ${POMODORO_SIMDUTF_DIR})
  target_include_directories(pomodoro PRIVATE ${POMODORO_SIMDUTF_DIR})
  target_sources(pomodoro PRIVATE $<TARGET_OBJECTS:pomodoro_simdutf>)
  target_compile_definitions(pomodoro PRIVATE POMODORO_USE_SIMDUTF)
elseif(POMODORO_USE_SIMDUTF)
  string(TOUPPER "${POMODORO_USE_SIMDUTF}" _pomodoro_use_simdutf)
  if(_pomodoro_use_simdutf STREQUAL "AUTO")
    find_package(simdutf QUIET)
  else()
    find_package(simdutf REQUIRED)
  endif()
  if(simdutf_FOUND)
    target_link_libraries(pomodoro PRIVATE simdutf::simdutf)
    target_compile_definitions(pomodoro PRIVATE POMODORO_USE_SIMDUTF)
  endif()
endif()
if(POMODORO_FAST_FLOAT_DIR)
  target_include_directories(pomodoro PRIVATE ${POMODORO_FAST_FLOAT_DIR})
  target_compile_definitions(pomodoro PRIVATE POMODORO_USE_FAST_FLOAT)
elseif(POMODORO_USE_FAST_FLOAT)
  string(TOUPPER "${POMODORO_USE_FAST_FLOAT}" _pomodoro_use_fast_float)
  if(_pomodoro_use_fast_float STREQUAL "AUTO")
    find_package(FastFloat QUIET)
  else()
    find_package(FastFloat REQUIRED)
  endif()
  if(FastFloat_FOUND)
    target_link_libraries(pomodoro PRIVATE FastFloat::fast_float)
    target_compile_definitions(pomodoro PRIVATE POMODORO_USE_FAST_FLOAT)
  endif()
endif()

# Node.js builds without exceptions or RTTI; so do we.
if(MSVC)
  string(REGEX REPLACE "/EHsc|/GR" "" CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS}")
  set(POMODORO_FLAGS /W4 /GR- /EHs-c- /permissive- /utf-8
      /D_HAS_EXCEPTIONS=0 /D_CRT_SECURE_NO_WARNINGS)
  if(POMODORO_WERROR)
    list(APPEND POMODORO_FLAGS /WX)
  endif()
else()
  set(POMODORO_FLAGS -Wall -Wextra -Wpedantic -fno-exceptions -fno-rtti)
  if(POMODORO_WERROR)
    list(APPEND POMODORO_FLAGS -Werror)
  endif()
endif()
if(POMODORO_SANITIZE)
  list(APPEND POMODORO_FLAGS -fsanitize=address,undefined -fno-sanitize-recover=all)
  set(POMODORO_LINK -fsanitize=address,undefined)
endif()

target_compile_options(pomodoro PRIVATE ${POMODORO_FLAGS})
if(POMODORO_LINK)
  target_link_options(pomodoro PRIVATE ${POMODORO_LINK})
endif()

function(pomodoro_executable name)
  add_executable(${name} ${ARGN})
  target_link_libraries(${name} PRIVATE pomodoro ${POMODORO_LINK})
  target_compile_options(${name} PRIVATE ${POMODORO_FLAGS})
endfunction()

pomodoro_executable(pomodoro_unit test/unit.cc)
pomodoro_executable(pomodoro_emit test/emit.cc)
pomodoro_executable(pomodoro_json tools/json.cc)
pomodoro_executable(pomodoro_format tools/format.cc)
pomodoro_executable(pomodoro_bench bench/bench.cc)
if(POMODORO_TOMLPLUSPLUS_DIR)
  # toml++ needs exceptions off explicitly when they are disabled.
  target_include_directories(pomodoro_bench PRIVATE ${POMODORO_TOMLPLUSPLUS_DIR})
  target_compile_definitions(pomodoro_bench PRIVATE POMODORO_BENCH_TOMLPLUSPLUS
                             TOML_EXCEPTIONS=0)
endif()

# The fuzzer harnesses build with -fsanitize=fuzzer (clang only).
if(CMAKE_CXX_COMPILER_ID MATCHES "Clang")
  foreach(target pomodoro_fuzz pomodoro_fuzz_emit)
    string(REPLACE "pomodoro_" "" source ${target})
    add_executable(${target} test/${source}.cc)
    target_link_libraries(${target} PRIVATE pomodoro)
    target_compile_options(${target} PRIVATE
      -fsanitize=fuzzer,address,undefined -fno-exceptions -fno-rtti)
    target_link_options(${target} PRIVATE -fsanitize=fuzzer,address,undefined)
    set_target_properties(${target} PROPERTIES EXCLUDE_FROM_ALL ON)
  endforeach()
endif()

enable_testing()
add_test(NAME unit COMMAND pomodoro_unit)
if(POMODORO_TOMLLANG_TOMLTEST_SUITE_DIR)
  get_filename_component(_pomodoro_test_suite_dir
                         "${POMODORO_TOMLLANG_TOMLTEST_SUITE_DIR}" ABSOLUTE)
  if(EXISTS "${_pomodoro_test_suite_dir}" AND NOT IS_DIRECTORY "${_pomodoro_test_suite_dir}")
    set(_pomodoro_extract_dir "${CMAKE_CURRENT_BINARY_DIR}/toml-test-extracted")
    file(REMOVE_RECURSE "${_pomodoro_extract_dir}")
    file(MAKE_DIRECTORY "${_pomodoro_extract_dir}")
    execute_process(
      COMMAND ${CMAKE_COMMAND} -E tar xf "${_pomodoro_test_suite_dir}"
      WORKING_DIRECTORY "${_pomodoro_extract_dir}"
      RESULT_VARIABLE _pomodoro_tar_res
    )
    if(NOT _pomodoro_tar_res EQUAL 0)
      message(FATAL_ERROR
              "Failed to extract POMODORO_TOMLLANG_TOMLTEST_SUITE_DIR: ${_pomodoro_test_suite_dir}")
    endif()
    if(EXISTS "${_pomodoro_extract_dir}/tests")
      set(_pomodoro_test_suite_dir "${_pomodoro_extract_dir}")
    else()
      file(GLOB _pomodoro_entries LIST_DIRECTORIES true "${_pomodoro_extract_dir}/*")
      list(LENGTH _pomodoro_entries _pomodoro_entries_len)
      if(_pomodoro_entries_len EQUAL 1)
        list(GET _pomodoro_entries 0 _pomodoro_test_suite_dir)
      else()
        set(_pomodoro_test_suite_dir "${_pomodoro_extract_dir}")
      endif()
    endif()
  endif()
  add_test(NAME emit COMMAND pomodoro_emit "${_pomodoro_test_suite_dir}")
  find_package(Python3 COMPONENTS Interpreter)
  if(Python3_FOUND)
    add_test(NAME suite COMMAND ${Python3_EXECUTABLE} -I
             ${CMAKE_SOURCE_DIR}/test/check_suite.py $<TARGET_FILE:pomodoro_json>
             "${_pomodoro_test_suite_dir}")
  endif()
else()
  add_test(NAME emit COMMAND pomodoro_emit)
endif()

if(POMODORO_INSTALL)
  include(CMakePackageConfigHelpers)

  install(TARGETS pomodoro EXPORT pomodoroTargets
    ARCHIVE DESTINATION "${CMAKE_INSTALL_LIBDIR}"
    LIBRARY DESTINATION "${CMAKE_INSTALL_LIBDIR}"
    RUNTIME DESTINATION "${CMAKE_INSTALL_BINDIR}")
  install(DIRECTORY include/pomodoro DESTINATION "${CMAKE_INSTALL_INCLUDEDIR}")

  install(EXPORT pomodoroTargets
    NAMESPACE pomodoro::
    DESTINATION "${CMAKE_INSTALL_LIBDIR}/cmake/pomodoro")

  configure_package_config_file(
    cmake/pomodoroConfig.cmake.in
    "${CMAKE_CURRENT_BINARY_DIR}/pomodoroConfig.cmake"
    INSTALL_DESTINATION "${CMAKE_INSTALL_LIBDIR}/cmake/pomodoro")

  write_basic_package_version_file(
    "${CMAKE_CURRENT_BINARY_DIR}/pomodoroConfigVersion.cmake"
    VERSION "${PROJECT_VERSION}"
    COMPATIBILITY SameMajorVersion)

  install(FILES
    "${CMAKE_CURRENT_BINARY_DIR}/pomodoroConfig.cmake"
    "${CMAKE_CURRENT_BINARY_DIR}/pomodoroConfigVersion.cmake"
    DESTINATION "${CMAKE_INSTALL_LIBDIR}/cmake/pomodoro")

  if(IS_ABSOLUTE "${CMAKE_INSTALL_LIBDIR}")
    set(POMODORO_PKGCONFIG_LIBDIR "${CMAKE_INSTALL_LIBDIR}")
  else()
    set(POMODORO_PKGCONFIG_LIBDIR "\${prefix}/${CMAKE_INSTALL_LIBDIR}")
  endif()
  if(IS_ABSOLUTE "${CMAKE_INSTALL_INCLUDEDIR}")
    set(POMODORO_PKGCONFIG_INCLUDEDIR "${CMAKE_INSTALL_INCLUDEDIR}")
  else()
    set(POMODORO_PKGCONFIG_INCLUDEDIR "\${prefix}/${CMAKE_INSTALL_INCLUDEDIR}")
  endif()
  if(BUILD_SHARED_LIBS)
    set(POMODORO_PKGCONFIG_CFLAGS " -DPOMODORO_SHARED")
  else()
    set(POMODORO_PKGCONFIG_CFLAGS "")
  endif()
  configure_file(
    cmake/pomodoro.pc.in
    "${CMAKE_CURRENT_BINARY_DIR}/pomodoro.pc"
    @ONLY)
  install(FILES
    "${CMAKE_CURRENT_BINARY_DIR}/pomodoro.pc"
    DESTINATION "${CMAKE_INSTALL_LIBDIR}/pkgconfig")
endif()
