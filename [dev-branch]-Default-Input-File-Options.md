RustBCA has implemented default options for many of the options that are likely not useful to the average user. As an example of a minimal input file, see the [0D Boron Nitride example input file](https://github.com/lcpp-org/RustBCA/blob/dev/examples/boron_nitride_0D.toml). The default options are the following:

# Default Options

* `track_trajectories`: `false` Trajectory files are very large, and usually not needed.
* `track_recoils`: `true` Recoils must be on to simulate sputtering.
* `track_recoil_trajectories`: `false`
* `write_buffer_size`: `8192` 8 KiB is double the standard write buffer size.
* `weak_collision_order`: `3` 3 is the max number of weak recoils used in other codes.
* `suppress_deep_recoils`: `false` Speedup from recoil suppression is rarely necessary.
* `high_energy_free_flight_paths`: `false` Most simulations are not high enough energy for ffps.
* `electronic_stopping_mode`: nonlocal (Lindhard-Scharff) Standard below 25 keV/nucleon.
* `mean_free_path_model`: Amorphous (Liquid/Solid) Best model for solids.
* `interaction_potential`: Kr-C; A well-performing Universal potential used in Tridyn.
* `scattering_integral`: Mendenhall-Weller; a fast and accurate quadrature.
* `root_finder`: Newton-Raphson; sufficient for any screened Coulomb potential.
* `use_hdf5`: `false`
* `track_displacements`: `false` displacements file is very large.
* `track_energy_losses`: `false` energy loss file is very large.
* `num_threads`: Defaults to 1 cpu thread.
* `num_chunks`: Defaults to 1. This parameter is only meaningful for very, very large simulations that don't fit into RAM in their entirety.

# Default Material Parameters

* `surface_binding_model`: Planar, target-averaged
* `bulk_binding_model`: Average
* `interaction_index`: Nearly all simulations will use a universal screened Coulomb potential - so by default, the interaction potential is the same for all particles in the simulation.

# Default Particle Parameters

* `interaction_index`: Nearly all simulations will use a universal screened Coulomb potential - so by default, the interaction potential is the same for all particles in the simulation.
