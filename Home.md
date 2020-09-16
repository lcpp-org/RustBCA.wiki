# rustBCA

A Binary Collision Approximation (BCA) code for ion-material interactions, written in Rust!

BCA codes are valid for incident ion energies between approximately 10 eV to several GeV. By discretizing the collision cascade into a sequence of binary collisions, BCA codes can accurately and efficiently model reflection, implantation, sputtering, transmission, and displacement damage.

# Features

* Ion-solid interactions for all combinations of incident ion and target species
* 2D geometry
* Arbitrary, mesh-based inhomogeneous composition
* Low energy (<25 keV/nucleon) electronic stopping modes include local (Oen-Robinson), nonlocal (Lindhard-Scharff), and equipartition 
* Includes Biersack-Varelas interpolation to extend electronic stopping validity up to ~1 GeV/nucleon
* Includes Gauss-Mehler, Gauss-Legendre, Mendenhall-Weller and the MAGIC algorithm for determining the scattering integral
* Full trajectory tracking of ions and target atoms
* Human-readable, toml-format input file
* Adaptive Chebyshev Proxy Rootfinding with Automatic Subdivision and Polynomial Rootfinder for attractive-repulsive potentials
* Multithreading for arbitrary number of cores with work-stealing
* Output of energies and directions of emitted particles (reflected ions and sputtered atoms)
* Output of final positions of implanted ions
* Output of full trajectory tracking for incident ions and target atoms

