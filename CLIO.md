
Create a new cron-based GitHub Action that
builds and tests 3 different netCDF-4 performances using `main` branch and 

1. HDF5 `develop` branch.
2. HDF5 `develop` with clio-core `dev` VFD
3. HDF5 `develop` with clio-core `dev` VOL.

Compare performance of NetCDF-4 `main` /HDF5 `develop` branch, and netCDF-4/HDF5 `develop` with clio-core VFD, and HDF5 `develop` with clio-core VOL.

Use /home/hyoklee/netcdf-c/.github/workflows/netcdf-performance-benchmark.yml as the template.

Do not run performance tests if there's no change in clio-core, hdf5, and netcdf-c repos.

Add results to `benchmarks_nc4_clio/` directory on gh-pages branch.

Test everything locally using cloned clio-core, hdf5, and netcdf-c repos under /home/hyoklee/ directory.

Generate a sample plot page that shows 3 line graphs for 3 different netCDF-4 performances.
