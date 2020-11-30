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

Create a root working directory:
```
mkdir root
setenv MYROOT /path/to/root
cd root
```

Clone hpc-stack:
```bash
git clone https://github.com/noaa-emc/hpc-stack.git
cd hpc-stack
setenv $HPCSTACK $MYROOT/hpc-stack  # set for reference later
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

Set location of ESMF mk file:
```bash
setenv ESMFMKFILE $HPCSTACK/install-intel/lib/esmf.mk
```
Clone the code (currently on a fork):
```bash 
cd $MYROOT  # go back to your root directory
git clone -b jedi-ufs --recurse-submodules https://github.com/rsdunlapiv/ufs-weather-model.git
```

Turn off UPP by editing `ufs-weather-model/cmake/configure_linux.intel.cmake`:
```
set(INLINE_POST     OFF CACHE BOOL "Enable inline post" FORCE)
```

Build:
```bash
cd ufs-weather-model
mkdir build-intel
cd build-intel
cmake -DDEBUG=TRUE -DCCPP=ON -DSUITES=FV3_GFS_v15p2,FV3_GFS_v15p2_no_nsst -DMPI=ON -DSTATIC=ON -DOPENMP=OFF -DNETCDF_DIR=$HPCSTACK/install-intel -DCMAKE_PREFIX_PATH=$HPCSTACK/install-intel -DCMAKE_INSTALL_PREFIX=$PWD/install ..
make -j12 install
```



## Build/Install FV3-JEDI Bundle

Clone:
```bash
cd $MYROOT
git clone -b feature/ufs https://github.com/rsdunlapiv/fv3-bundle.git
```

Build:
```bash
cd fv3-bundle
mkdir build-intel
cd build-intel
$HPCSTACK/install-intel/bin/ecbuild -DFV3_FORECAST_MODEL=UFS -DFV3LM_PRECISION=DOUBLE -DFV3_PRECISION=DOUBLE -DSKIP_LARGE_TESTS=FALSE -DCMAKE_BUILD_TYPE=debug -DBUNDLE_SKIP_ECKIT=OFF -DCMAKE_PREFIX_PATH="$HPCSTACK/install-intel;$MYROOT/ufs-weather-model/build-intel/install/lib/cmake" ..
make -j12
```