Specific settings below are for **NOAA/Hera**, although the basic procedure should work on other platforms.

## Build/Install HPC Stack

Setup environment for Intel:
```bash
module purge
module load intel/18.0.5.274 impi/2018.4.274 cmake/3.16.1

setenv CMAKE_C_COMPILER mpiicc
setenv CMAKE_CXX_COMPILER mpiicpc
setenv CMAKE_Fortran_COMPILER mpiifort
setenv CMAKE_Platform linux.intel
setenv CC icc
setenv CXX icpc
setenv FC ifort
```

Clone hpc-stack:
```bash
git clone https://github.com/noaa-emc/hpc-stack.git
cd hpc-stack
```

Set compiler/mpi in `config/config_custom.sh`:
```
export HPC_COMPILER=${HPC_COMPILER:-"intel/18.0.5.274"}
export HPC_MPI=${HPC_MPI:-"impi/2018.4.274"}
```

Set ESMF snapshot (and optionally debug build) in `config/stack_custom.yaml`:
```
esmf:
  build: YES
  version: 8_1_0_beta_snapshot_38
  shared: YES
  enable_pnetcdf: NO
  debug: YES
```

Build the stack:
```bash
./build_stack.sh  -p $PWD/install-intel -c config/config_custom.sh -y config/stack_custom.yaml
```

## Build/Install UFS Weather Model

Clone the code (currently on a fork):
```bash 
git clone -b jedi-ufs --recurse-submodules https://github.com/rsdunlapiv/ufs-weather-model.git
```


## Build/Install FV3-JEDI Bundle

