# pop2-diagnostics

Python-xarray and dask-aware tools for analyzing Parallel Ocean Program version 2 (POP2) model output. Primarily adapted for use on the NSF National Center for Atmospheric Research (NCAR) glade filesystem, using either derecho or casper HPC clusters. 

These functions and scripts are based off code I have developed over the past ~5 years for my research in ocean and atmospheric physics, climate dynamics, and numerical climate prediction. 

~~ Currently being reworked ~~

## Features

 - (soon) grid initialization and metrics for the native POP2 high-resolution (tx0p1v3) and low-resolution (gx1v6/7) grids, both in xarray and in xgcm
 - (soon) bilinear and conservative remapping from the native curvilinear grid to a regular lat-lon grid using xesmf
 - (soon) native grid calculation of meridional overturning streamfunction and meridional ocean heat transport
 - (soon) native calculation of ocean heat budget both in xarray and in xgcm
 - convenient I/O tools for accessing MESACLIP model output scattered across the glade filesystem

## Installation

Requires Python 3.11 or newer.

```bash
git clone https://github.com/tprochko/pop2-diagnostics.git
cd pop2_diagnostics
pip install -e .
```

## Usage

Coming soon. Reworking currently. - 2026-12-31

## Author

Travis Prochko, Department of Oceanography, Texas A&M University
travpro18@outlook.com

Questions, comments and corrections are welcome.

## License

[MIT](LICENSE)
