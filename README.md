# Green-Tea-


Citing: 
We would greatly appreciate if when using the Green Tea code you cite the following papers where the underlying theory is described in detail:

M. G. Pala, P. Giannozzi, and D. Esseni, Phys. Rev. B 102, 045410 (2020)
DOI: https://doi.org/10.1103/PhysRevB.102.045410

## Installation Instructions

### Prerequisites

* CMake >= 3.15
* A Fortran compiler (gfortran, ifort, etc)
* Intel MKL

### Building Green Tea
1. Clone the repository:
2. Create a build directory and navigate into it:
   ```bash
   mkdir build
   cd build
   ```
3. Run CMake to configure the project:
   ```bash
   cmake ..
   ```
   If MKL is not found automatically, you can specify its location using:
   ```bash
   cmake -DMKLROOT=/path/to/mkl ..
   ```
4. Build the project:
   ```bash
   make -j$(nproc)
   ```
5. Check that the executable `gt_h.x` and `gt_t.x` are created in the 'bin' directory.

### Troubleshooting
To find where MKL is installed on your system, you can try the command:
```bash
locate libmkl_rt.so
```
This will help you identify the directory where MKL libraries are located, which you can then provide to CMake if it does not find MKL automatically.

## Usage
After building, you can run the Green Tea executables located in the 'bin' directory.
