# Boron Nitride Spherical Dust Grain

RustBCA includes a homogeneous spherical target option. One can use this as such: `./rustBCA SPHERE input_file_spherical.toml`. This example reproduces the boron nitride 2D geometry case but in 3D. Due to the homoegeneous spherical geometry being mathematically defined as opposed to mesh-based, this case runs faster than [Example: 2D Geometry](https://github.com/lcpp-org/RustBCA/wiki/Example:-2D-Geometry).

Run the example using:
`cargo run --release SPHERE examples/boron_nitride_sphere.toml`

In the figure below, trajectories of hydrogen (medium blue) in a boron nitride dust grain can be seen. In the upper right of the image, a backreflected hydrogen ion can be seen - that is, it did not have sufficient energy to escape the local surface binding potential, so it was trapped on the surface. Sputtered atoms can be seen exiting the sphere.

<img src="https://github.com/lcpp-org/RustBCA/blob/master/docs/spherical_geometry/sphere_trajectories_2.png" alt="Spherical geometry example - hydrogen on boron nitride dust grain." width="500"/>

Note that the trajectories exit the sphere from all directions, as opposed to the 2D geometry case which is effectively an infinite cylinder. Sputtered atoms leave star markers when they leave. A backreflected sputtered atom that did not have sufficient energy to leave the surface binding energy barrier is visible near the bottom of the sphere.

![Reflected, sputtered, and deposited ions/atoms in a spherical boron nitride dust grain.](https://github.com/lcpp-org/RustBCA/blob/master/docs/spherical_geometry/spherical_geometry.png)

# Input file

The input file for this simulation is located below:

[boron_nitride_sphere.toml](https://github.com/lcpp-org/RustBCA/blob/master/examples/boron_nitride_sphere.toml)

To run this input file, run `cargo run --release examples/boron_nitride_sphere.toml` in the rustbca directory.


