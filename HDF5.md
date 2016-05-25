You are here: [[Home|Home]] > [[PIConGPU User Documentation|PIConGPU User Documentation]] > [[Post processing and Visualization|Post processing and Visualization]] > HDF5

***

**Please refer to our tool collection in [openPMD](https://github.com/openPMD/openPMD-projects) now**, this wiki page is outdated.

### Legacy Page

PIConGPU uses HDF5 as an available output format for simulation data. We use [libSplash](https://github.com/ComputationalRadiationPhysics/libSplash) for HDF5 input/output which simplifies data access for large-scale simulations. HDF5 is a hierarchical data format for large datasets stored in binary. Even though libSplash is used for writing the data, any HDF5-based tool or library is able to access the data for reading and analysis.

In PIConGPU, most simulation data is stored on disk using the [[HDF5Writer plugin|PIConGPU Plugins]].
It uses libSplash to create *parallel HDF5 files*, which means that data from all MPI processes is stored in a single file using *MPI I/O* to allow for high scalability and easy post-processing. Please note that MPI I/O primarily targets parallel file systems such as *Lustre* or *GPFS*. Thus, I/O performance may not be optimal if used on a non-parallel file system.

### File structure

The HDF5Writer plugin produces one parallel HDF5 file per timestep (depending on the notification period for this plugin which can be specified using `--hdf5.period`. File names are of the form `<prefix>_<timestep>.h5`. Each file contains a hierarchy of *HDF5 groups*, which are comparable to UNIX directories, and contain *datasets* and *attributes*. Attributes can be attached to both groups and datasets. If not specified otherwise, files will be written to the `simOutput` directory of your simulation run. The common group structure within a file looks like this:

```
/data/
--<timestep>/           <-- timestep group with global attributes of this timestep
----fields/             <-- all fields
------FieldE/           <-- group for a field (of vectors)
--------x               <-- x-dimension component of this field
--------y
------FieldB/
------EnergyDensity_e   <-- scalar field dataset
...

----particles/          <-- all particle species
------e/                <-- electrons
--------globalCellIdx/  <-- group of global cell IDs
----------x             <-- x-dimension component of cell IDs
----------y
--------momentum/
--------position/
--------weighting       <-- scalar weighting dataset for electrons
------i/                <-- ions
```

### Restarts and Moving Window

PIConGPU allows to [[restart simulations|Restarting a simulation]] from *checkpoint* data. Considering HDF5Writer, checkpoint files can contain different data than standard simulation dumps, especially if *moving window* is activated. Note that the data to be stored in dumps can be configured by the user while the checkpoint data cannot not be modified. As a result, you should not base any of your data analysis on checkpoint files but always create dumps using `--hdf5.period` if output data is required.


### Accessing HDF5 Files

There are several tools and libraries which can be used to access your simulation result files. Sophisticated tools for post-processing, analysis and data visualization are explained [[here|Post-processing and visualization]].
Additional tools are:

  - **[HDFView](http://www.hdfgroup.org/products/java/hdf-java-html/hdfview/)** is a Java application that allows to inspect HDF5 files in a graphical user interface.

  - **splash2txt** comes with PIConGPU and uses `libSplash` to convert PIConGPU output files to ASCII text. It can be used when simple text conversion is necessary but does not allow scalable analysis for very large datasets.

  - **[H5py](http://docs.h5py.org/en/latest/index.html)** is a python module allowing access to hdf5 files. May also not be suited for very large data sets.

  - **[pyDive](https://github.com/ComputationalRadiationPhysics/pyDive)** a framework based on `H5py` and [ipython notebook](http://ipython.org/notebook.html) for non-linear, parallel post-processing of large data sets

  - the official list of **[hdf5 tools](http://www.hdfgroup.org/HDF5/doc/RM/Tools.html)** such as:
    - output analysis: `h5ls`, `h5dump`, `h5repack`
    - input profiles: `gif2h5`

  - **png2gas** comes with PIConGPU and uses [pngwriter](https://github.com/pngwriter/pngwriter) and `libSplash` to create input profiles from pictures

Please be aware, that most of widespread commercial software such as [Matlab](http://mathworks.com) provides HDF5 routines, too.