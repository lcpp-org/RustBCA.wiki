# Boron Nitride Spherical Dust Grain

RustBCA includes a homogeneous spherical target option. One can use this as such: `./rustBCA SPHERE input_file_spherical.toml`. This example reproduces the boron nitride 2D geometry case but in 3D. Due to the homoegeneous spherical geometry being mathematically defined as opposed to mesh-based, this case runs faster than [Example: 2D Geometry](https://github.com/lcpp-org/RustBCA/wiki/Example:-2D-Geometry).

Run the example using:
`cargo run --release SPHERE examples/boron_nitride_sphere.toml`

Note that the trajectories exit the sphere from all directions, as opposed to the 2D geometry case which is effectively an infinite cylinder. Sputtered atoms leave star markers when they leave. A backreflected sputtered atom that did not have sufficient energy to leave the surface binding energy barrier is visible near the bottom of the sphere.

<img src="https://github.com/lcpp-org/RustBCA/blob/master/docs/spherical_geometry/sphere_trajectories_2.png" alt="Spherical geometry example - hydrogen on boron nitride dust grain." width="500"/>

In the figure below, red spheres are reflected hydrogen atoms, grey spheres are sputtered boron or nitrogen, and black spheres are deposited hydrogen. The particle data is shown only for y > 0. The red traces are hydrogen trajectories in the boron nitride dust grain. It is clear that most sputtered atoms happen at or near the point of beam impact. Reflection/transmission is biased towards the opposite side of the sphere from the impact point. 

![Reflected, sputtered, and deposited ions/atoms in a spherical boron nitride dust grain.](https://github.com/lcpp-org/RustBCA/blob/master/docs/spherical_geometry/spherical_geometry.png)

# Input file

The input file for this simulation is located below:

[boron_nitride_sphere.toml](https://github.com/lcpp-org/RustBCA/blob/master/examples/boron_nitride_sphere.toml)

To run this input file, run `cargo run --release examples/boron_nitride_sphere.toml` in the rustbca directory.


