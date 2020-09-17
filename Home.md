# rustBCA

A Binary Collision Approximation (BCA) code for ion-material interactions, written in Rust!

BCA codes are valid for incident ion energies between approximately 10 eV to several GeV. By discretizing the collision cascade into a sequence of binary collisions, BCA codes can accurately and efficiently model reflection, implantation, sputtering, transmission, and displacement damage. rustBCA models the material amorphously, and cannot capture phenomena such as ion channeling. BCA codes are zero-temperature and typically do not include temperature effects. RustBCA has been extensively benchmarked against F-TRIDYN (Drobny et al., 2017), (semi-)empirical formulas such as Yamamura and Bohdansky for sputtering yields, Thomas for reflection coefficients, molecular dynamics simulations, and experimental data (where available).

![Sputtering curves compared to F-TRIDYN, Yamamura, and Bohdansky for several ion-target combinations.](https://github.com/lcpp-org/RustBCA/blob/master/docs/home/sputtering.png)

![Reflection coefficient of helium on neon.](https://github.com/lcpp-org/RustBCA/blob/master/docs/home/reflection.png)

+Close and Yarwood (1967)

![Implantation profiles of rustBCA and F-TRIDYN on a layered target.](https://github.com/lcpp-org/RustBCA/blob/master/docs/home/B4c.png)

# Features

* Ion-solid interactions for all combinations of incident ion species and target composition
* Amorphous solid (liquid) and gaseous targets
* 2D, mesh-based geometry
* Arbitrary, mesh-based inhomogeneous composition
* Low energy (<25 keV/nucleon) electronic stopping modes include local (Oen-Robinson), nonlocal (Lindhard-Scharff), and equipartition 
* Includes Biersack-Varelas interpolation to extend electronic stopping validity up to ~1 GeV/nucleon
* Includes Gauss-Mehler quadrature, Gauss-Legendre quadrature, Mendenhall-Weller quadrature and the MAGIC algorithm for determining the scattering integral
* Includes Kr-C, ZBL, Moliere, Lenz-Jensen, and (optionally, as a work-in-progress) Lennard-Jones interatomic potentials
* Full trajectory tracking of ions and recoils in the collision cascade
* Human-readable, toml-format input file
* Optional HDF5 input file for large incident ion input
* Optional Adaptive Chebyshev Proxy Rootfinding with Automatic Subdivision and Polynomial Rootfinder for arbitrary attractive-repulsive interatomic potentials
* Multithreading
* Output of energies and directions of emitted particles (reflected ions and sputtered atoms)
* Output of final positions of implanted ions
* Output of full trajectory tracking for incident ions and target atoms

![Trajectories of helium ions on titanium.](https://github.com/lcpp-org/RustBCA/blob/master/docs/home/he_ti.png)