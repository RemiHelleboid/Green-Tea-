cmake_minimum_required(VERSION 3.20 FATAL_ERROR)
project(GreenTea LANGUAGES Fortran)
# Version
set(GREEN_TEA_VERSION_MAJOR 0)
set(GREEN_TEA_VERSION_MINOR 0)
set(GREEN_TEA_VERSION_PATCH 1)

set(CMAKE_RUNTIME_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/bin")
find_package(OpenMP REQUIRED COMPONENTS Fortran)

set(MKL_INTERFACE
    "lp64"
    CACHE STRING "MKL integer interface: lp64 or ilp64")
set(MKL_THREADING
    "sequential"
    CACHE STRING "MKL threading: sequential|intel_thread|gnu_thread")

# Candidate roots (first: $MKLROOT), then common oneAPI/classic install dirs
set(_MKL_ROOTS $ENV{MKLROOT} /opt/intel/oneapi/mkl/latest /opt/intel/mkl
               /opt/intel/oneapi /usr /usr/local)

#  Try a bit everywhere lol
set(_MKL_INC_CAND)
set(_MKL_LIB_CAND)
foreach(_r IN LISTS _MKL_ROOTS)
  list(APPEND _MKL_INC_CAND "${_r}/include" "${_r}/mkl/include"
       "${_r}/include/mkl")
  list(
    APPEND
    _MKL_LIB_CAND
    "${_r}/lib"
    "${_r}/lib/intel64"
    "${_r}/lib/intel64_lin"
    "${_r}/mkl/lib"
    "${_r}/mkl/lib/intel64"
    "${_r}/lib64"
    "/usr/lib/x86_64-linux-gnu")
endforeach()

if(MKL_INTERFACE STREQUAL "ilp64")
  set(_MKL_IFACE_NAME mkl_intel_ilp64)
else()
  set(_MKL_IFACE_NAME mkl_intel_lp64)
endif()

if(MKL_THREADING STREQUAL "intel_thread")
  set(_MKL_THR_NAME mkl_intel_thread)
elseif(MKL_THREADING STREQUAL "gnu_thread")
  set(_MKL_THR_NAME mkl_gnu_thread)
else()
  set(_MKL_THR_NAME mkl_sequential)
endif()

find_path(
  MKL_INCLUDE_DIR
  NAMES mkl.h
  HINTS ${_MKL_INC_CAND})

find_library(
  MKL_IFACE
  NAMES ${_MKL_IFACE_NAME}
  HINTS ${_MKL_LIB_CAND})
find_library(
  MKL_CORE
  NAMES mkl_core
  HINTS ${_MKL_LIB_CAND})
find_library(
  MKL_THR
  NAMES ${_MKL_THR_NAME}
  HINTS ${_MKL_LIB_CAND})

set(_MKL_FOUND_TRIAD OFF)
if(MKL_INCLUDE_DIR
   AND MKL_IFACE
   AND MKL_CORE
   AND MKL_THR)
  set(_MKL_FOUND_TRIAD ON)
endif()

# Fallback: single dispatcher lib
if(NOT _MKL_FOUND_TRIAD)
  find_library(
    MKL_RT
    NAMES mkl_rt
    HINTS ${_MKL_LIB_CAND})
endif()

if(NOT _MKL_FOUND_TRIAD AND NOT MKL_RT)
  message("Error, MKL not found. You can try to do > locate libmkl_rt.so to find the dir where mkl libs are and then do:
  > cmake -DMKLROOT=/dir/to/mkl ..")
  message(FATAL_ERROR "MKL not found. Set MKLROOT or install oneAPI MKL.")
endif()

add_library(MKL::MKL INTERFACE IMPORTED)
target_include_directories(MKL::MKL INTERFACE "${MKL_INCLUDE_DIR}")

if(_MKL_FOUND_TRIAD)
  if(UNIX AND NOT APPLE)
    target_link_libraries(
      MKL::MKL
      INTERFACE -Wl,--start-group
                ${MKL_IFACE}
                ${MKL_THR}
                ${MKL_CORE}
                -Wl,--end-group
                pthread
                m
                dl)
  else() # macOS
    target_link_libraries(MKL::MKL INTERFACE ${MKL_IFACE} ${MKL_THR}
                                             ${MKL_CORE} pthread m)
  endif()
else()
  # mkl_rt fallback (set MKL_THREADING_LAYER=SEQUENTIAL at runtime if you want
  # 1-thread MKL)
  if(UNIX AND NOT APPLE)
    target_link_libraries(MKL::MKL INTERFACE ${MKL_RT} pthread m dl)
  else()
    target_link_libraries(MKL::MKL INTERFACE ${MKL_RT} pthread m)
  endif()
endif()

message(
  "MKL found: ${MKL_INCLUDE_DIR} ${MKL_IFACE} ${MKL_CORE} ${MKL_THR} ${MKL_RT}")

# Construct the bins
function(add_fortran_exe tgt)
  add_executable(${tgt}.x ${ARGN})
  set_target_properties(${tgt}.x PROPERTIES Fortran_MODULE_DIRECTORY
                                            "${CMAKE_BINARY_DIR}/mod/${tgt}")
  if(CMAKE_Fortran_COMPILER_ID STREQUAL "GNU")
    target_compile_options(${tgt}.x PRIVATE -O3 -cpp -ffree-line-length-300
                                            -Wno-unused-variable)
  elseif(CMAKE_Fortran_COMPILER_ID MATCHES "Intel|IntelLLVM")
    target_compile_options(${tgt}.x PRIVATE -O3 -fpp)
  endif()
  target_link_libraries(${tgt}.x PRIVATE OpenMP::OpenMP_Fortran MKL::MKL)
endfunction()


add_fortran_exe(
  gt_h
  ${CMAKE_SOURCE_DIR}/src/gt_h/main_h.f90
  ${CMAKE_SOURCE_DIR}/src/gt_h/static_h.f90
  ${CMAKE_SOURCE_DIR}/src/gt_h/indata_h.f90
  ${CMAKE_SOURCE_DIR}/src/gt_h/pseudopot_h.f90)
add_fortran_exe(
  gt_t
  ${CMAKE_SOURCE_DIR}/src/gt_t/main_t.f90
  ${CMAKE_SOURCE_DIR}/src/gt_t/static_t.f90
  ${CMAKE_SOURCE_DIR}/src/gt_t/indata_t.f90
  ${CMAKE_SOURCE_DIR}/src/gt_t/pseudopot_t.f90
  ${CMAKE_SOURCE_DIR}/src/gt_t/fermi.f90
  ${CMAKE_SOURCE_DIR}/src/gt_t/poisson_t.f90
  ${CMAKE_SOURCE_DIR}/src/gt_t/negf_t.f90)

install(TARGETS gt_h.x gt_t.x RUNTIME DESTINATION bin)
