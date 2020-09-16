# Code Structure

RustBCA is structured, wherever possible, to enhance readability, especially compared to legacy codes that precede it. It is broken up into several modules: main, particle, material, mesh, bca, interactions, and test. Each of these modules is relatively self contained. Functions that can fail use the anyhow crate to return Results, so that error handling is precise and explanatory. 

# Modules

## Main

`main.rs` includes the core code loop, I/O, constants and imports, and the data structures `Vector` and `Vector4`.

## Particle

`particle.rs` includes the `Particle` struct, used for tracking ions and atoms in the code. Functions for rotation, advancement in space, and refraction of particles are also included.

## Material

`material.rs` contains the `Material` struct and associated functions. Material includes methods for determining the electronic stopping power, pulling information from the mesh, and determining whether points are inside or outside of the material.

## Mesh

`mesh.rs` contains the `Mesh2D` struct and associated data structures and functions for handling inhomogeneous composition of materials.

## BCA

`bca.rs` contains the main BCA algorithms that involve both particles and materials, including distance of closest approach calculation and scattering angle determination.

## Interactions

`interactions.rs` contains the interatomic potentials used in the code.

## Tests

`tests.rs` contains all testing routines, including both unit tests and integration tests. Writing tests for rustbca is a work in progress.