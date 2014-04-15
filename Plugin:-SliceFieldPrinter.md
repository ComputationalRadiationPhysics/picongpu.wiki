You are here: [[Home|Home]] > [[PIConGPU User Documentation|PIConGPU-User-Documentation]] > [[PIConGPU Plugins|PIConGPU Plugins]] > SliceFieldPrinter


### What does this plugin compute?
Outputs a 2D slice of the **electric and/or magnetic field**. The slice position and the field can be specified by the user.

### How to set it up?
The plugin workds both on **electric** and **magnetic** field. 
For the electric field, the prefix `--FieldE_` for all command line arguments is used. 
For the magnetic field, the prefix `--FieldB_` is used.

The following table will describe the setup for the electric field. 
The same applied to the magnetic field. 
Only the prefix has to be adjusted.

| PIConGPU command line option | description |
| ---------------------------- | ----------- |
| `--FieldE_frequency ` | The peridocity of the slice print out. If set to a non-zero value, e.g. to `--FieldE_frequency 100`, the slices are generated for every 100th simulation time step. |
| `--FieldE_fieldName` | Name of the output file. Setting `--FieldE_fieldName myName` will result in output files like `myName_100.dat`. |
| `--FieldE_plane` | Defines the plane that the slice will be parallel to. The plane is defined by its orthogonal axis. By using `0` for the x-axis, `1` for the y-axis and `2` for the z-axis, all standard planes can be selected. E.g. choosing the x-y-plane is done by setting the orthogonal axis to the z-axis by giving the command line argument `--FieldE_plane 2`. |
| `--FieldE_slicePoint` | Defines the position of the slice on the orthogonal axis. E.g. when the x-y-plane was selected, the slice position in z-direction has to be set. This is done using a value betwween `0.0` and `1.0`. E.g. by setting `--FieldE_slicePoint 0.5`, the slice is centered. |

This plugin **supports using multiple slices**. By setting the command line arguments multiple times, mutiple slices are printed to file. 
As an example, the following command line will create two slices:
```bash
picongpu ...  
--FieldE_frequency 100 --FieldE_fieldName slice1 --FieldE_plane 2 --FieldE_slicePoint 0.5
--FieldE_frequency  50 --FieldE_fieldName slice2 --FieldE_plane 0 --FieldE_slicePoint 0.25
```
The first slice is a cut along the x-y axis. It is printed avery 100th step. It cuts through the middle of the z-axis and the data is stored in files like `slice1_100.dat`.
The second slice is a cut along the y-z axis. It is printed avery 50th step. It cuts through the first quarter of the x-axis and the data is stored in files like `slice2_100.dat`.

### Output
> ToDo: the output is generated via a buffer dump to stream [here](https://github.com/ComputationalRadiationPhysics/picongpu/blob/fbe49c26d2c1e167d718dd8dbd49f64e076affab/src/picongpu/include/plugins/SliceFieldPrinter.tpp#L135). How does this look like?

> Is `picongpu / src / tools / bin / printField.py` a tool to show the result (absolute field values - it reads txt). If so, a `--help` and comments are missing. 
The license says, I (Richard Pausch) am the author, but I don't rember this tool. :confused: 


### Known Issues
> See [issue #348](https://github.com/ComputationalRadiationPhysics/picongpu/issues/348)


--------------------------
>All wiki entries describe the `dev` branch. Features may be different in the current `master` branch. 
