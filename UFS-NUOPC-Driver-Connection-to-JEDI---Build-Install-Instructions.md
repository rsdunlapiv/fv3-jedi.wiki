Specific settings below are for **NOAA/Hera**, although the basic procedure should work on other platforms.

## Build/Install HPC Stack

```bash
git clone https://github.com/noaa-emc/hpc-stack.git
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

## Build/Install UFS Weather Model

## Build/Install FV3-JEDI Bundle

