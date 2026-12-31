# glade-io

A Python utility package for reading Community Earth System Model (CESM) output on NCAR's GLADE filesystem. This package focuses on easy-to-use, xarray and dask capable reading of netcdf4 datasets, specifically for data saved from the MESACLIP project (https://project.cgd.ucar.edu/projects/MESACLIP/). There are many subtle differences in different model component outputs or cases, so this package seemlessly handles these without the headache.

## Features
* **Automated I/O:** Automated path resolution for CESM history files on GLADE (slight bias to ocean model output, POP2).
* **Metadata Cleanup:** Ensures coordinate names and attributes are consistent across different model years and ensemble members.
* **Simulation Case and Ensemble Concatenation:** Concatenates historical (BHIST) and RCP (e.g. RCP8.5) datasets and their ensembles depending on user selection.
* **Xarray Integration:** Optimized for `open_mfdataset` with Dask for handling massive model outputs.

## Quick start
  ```bash
  import glade_io as gio
  
  variable = 'TEMP'
  resolution = 'HR'
  scenario = 'BHIST'
  ensemble = 'all'
  component = 'ocn'
  temporal = 'month_1'
  
  years = np.arange(1920, 2005, 1)
  start = years[0]
  end = years[-1]
  
  chunks = {'time':1,'z_t': -1, 'nlat': 600, 'nlon': 800}
  
  ds = gio.get_CESM_variable(resolution, variable, start, end, scenario, ensemble, component, temporal,
                            drop_cell=True, chunks=chunks, parallel=False, shift_time='auto')
```

## Notes
Work in progress. Be careful when using. Make sure to check results of the variable calls. 
