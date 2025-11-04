cmake_minimum_required(VERSION 3.20 FATAL_ERROR)
project(mini_qe LANGUAGES Fortran)

set(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/bin)

find_package(OpenMP REQUIRED COMPONENTS Fortran)

# QE "like" BLAS/LAPACK search
if(NOT DEFINED BLA_VENDOR)
  if(CMAKE_SYSTEM_PROCESSOR MATCHES "^(x86_64|AMD64)")
    set(BLA_VENDOR Intel10_64lp_seq CACHE STRING "Prefer MKL LP64 (sequential)" FORCE)
  else()
    set(BLA_VENDOR All CACHE STRING "Search any BLAS/LAPACK" FORCE)
  endif()
endif()

find_package(LAPACK)
if(NOT LAPACK_FOUND)
  set(BLA_VENDOR All CACHE STRING "" FORCE)
  find_package(LAPACK REQUIRED)
endif()
message(STATUS "Using LAPACK library: ${LAPACK_LIBRARIES}")

# To create the bin
function(add_fortran_exe tgt)
  add_executable(${tgt}.x ${ARGN})
  set_target_properties(${tgt}.x PROPERTIES
    Fortran_MODULE_DIRECTORY "${CMAKE_BINARY_DIR}/bin/${tgt}"
  )
# A vérifier avec ifort
  if(CMAKE_Fortran_COMPILER_ID STREQUAL "GNU")
    target_compile_options(${tgt}.x PRIVATE -O3 -cpp -ffree-line-length-300 -Wno-unused-variable)
  elseif(CMAKE_Fortran_COMPILER_ID MATCHES "Intel")
    target_compile_options(${tgt}.x PRIVATE -O3 -fpp)
  endif()
  target_link_libraries(${tgt}.x PRIVATE OpenMP::OpenMP_Fortran LAPACK::LAPACK)
endfunction()


add_fortran_exe(gt_h
  ${CMAKE_SOURCE_DIR}/src/gt_h/main_h.f90
  ${CMAKE_SOURCE_DIR}/src/gt_h/static_h.f90
  ${CMAKE_SOURCE_DIR}/src/gt_h/indata_h.f90
  ${CMAKE_SOURCE_DIR}/src/gt_h/pseudopot_h.f90
)

add_fortran_exe(gt_t
  ${CMAKE_SOURCE_DIR}/src/gt_t/main_t.f90
  ${CMAKE_SOURCE_DIR}/src/gt_t/static_t.f90
  ${CMAKE_SOURCE_DIR}/src/gt_t/indata_t.f90
  ${CMAKE_SOURCE_DIR}/src/gt_t/pseudopot_t.f90
  ${CMAKE_SOURCE_DIR}/src/gt_t/fermi.f90
  ${CMAKE_SOURCE_DIR}/src/gt_t/poisson_t.f90
  ${CMAKE_SOURCE_DIR}/src/gt_t/negf_t.f90
)

# A verifier root
install(TARGETS gt_h.x gt_t.x RUNTIME DESTINATION bin)
