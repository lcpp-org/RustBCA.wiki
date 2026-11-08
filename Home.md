<p align="center">
<img width="400" height="122" alt="rustbca_logo_white" src="https://github.com/user-attachments/assets/861e86f6-3b67-467b-b471-56e2526cd97f" alt="RustBCA logo; R depicts the reflection and redeposition of an ion trajectory as the front of the R in red onto a surface in dark grey. 'ust' is in red; BCA is in dark grey." />
</p>

# RustBCA

RustBCA is a Binary Collision Approximation (BCA) code for ion-material interactions, written in Rust! Please see the sidebar to the right for links to other pages on the Wiki: most important being the pages describing [**how to install RustBCA**](https://github.com/lcpp-org/RustBCA/wiki/Installation), the [**input file format**](https://github.com/lcpp-org/RustBCA/wiki/Standalone-Code:-Input-File), and the [**output file formats**](https://github.com/lcpp-org/RustBCA/wiki/Standalone-Code:-Output-Files). For a complete list of features, see the [**Features**](https://github.com/lcpp-org/RustBCA/wiki#features) section of this page. If you are interested in using the RustBCA library to add ion-material interactions to a plasma simulation, see the pages describing bindings for [**C/C++**](https://github.com/lcpp-org/RustBCA/wiki/Bindings:-C), [**Fortran**](https://github.com/lcpp-org/RustBCA/wiki/Bindings:-Fortran), and/or [**Python**](https://github.com/lcpp-org/RustBCA/wiki/Bindings:-Python).

In general, BCA codes are valid for incident ion energies between approximately 10 eV to several GeV, although RustBCA produces acceptable results for quantities such as reflection coefficients at lower energies for some ion-target pairs. By discretizing the collision cascade into a sequence of binary collisions, BCA codes can accurately and efficiently model reflection, implantation, sputtering, transmission, and displacement damage. RustBCA models the material amorphously, and cannot capture phenomena such as ion channeling. BCA codes are zero-temperature and typically do not include temperature effects. RustBCA has been extensively benchmarked against F-TRIDYN (Drobny et al., 2017), (semi-)empirical formulas such as Yamamura and Bohdansky for sputtering yields, Thomas for reflection coefficients, molecular dynamics simulations, and experimental data (where available). See the [Benchmarks](https://github.com/lcpp-org/RustBCA/wiki/Benchmarks) page for the latest comparisons; also see [J Drobny 2023](https://www.ideals.illinois.edu/items/127438) for further comparisons. RustBCA has unit tests, located in `src/tests.rs`, and integration tests in `examples/test*.py`. 

# What is the BCA?

For a comprehensive introduction, see Robinson's 1992 paper [The binary collision approximation: Background and introduction](https://www.tandfonline.com/doi/abs/10.1080/10420159408219767) and Eckstein's 1991 text [Computer Simulation of Ion-Solid Interactions](https://www.google.com/search?q=computer+simulation+of+ion+solid+interactions&oq=computer+simulation+of+ion+solid+interactions&gs_lcrp=EgZjaHJvbWUyCggAEEUYFhgeGDkyDQgBEAAYhgMYgAQYigUyBwgCEAAY7wUyBwgDEAAY7wUyCggEEAAYgAQYogQyCggFEAAYgAQYogTSAQg0MDA1ajBqN6gCALACAA&sourceid=chrome&ie=UTF-8).


The binary-collision approximation (BCA) is a set of assumptions that tremendously reduce the computational complexity of simulating ion-material interactions compared to a full n-body simulation (e.g., Molecular Dynamics). These assumptions can be summarized as:

* Particles in the code are "superparticles," and represent many ions or atoms each
* Energetic particles interact with material atoms through a series of discrete, binary collisions
* Nuclear collisions occur at mean-free-path distances (or at exponentially distributed distances for a gas-type target)
* Between collisions, particles travel in straight line, asymptotic-trajectory paths along which nonlocal electronic stopping can be applied
* Local electronic stopping (i.e., Oen-Robinson) can be applied on a per-collision basis and may be combined with nonlocal stopping using Lindhard's equipartition strategy
* Binary collisions are calculated by solving the classical scattering integral for a chosen interatomic potential
* Material atoms are allowed to transfer momentum to tracked collision partners following _any_ collision, but only collisions that transfer an energy greater than the displacement energy are considered removed from their original locations
* Particles are stopped in the material when their kinetic energy drops below a user-specified cutoff energy, or when they leave the simulation boundary outside of the material
* Particles leaving the material experience a locally planar or isotropic surface binding potential that can refract exiting particles with insufficient energy to pass through the potential or refract particles that do

Additionally, RustBCA is a Monte Carlo code and assumes an amorphous, static material, neglecting crystal structures and deferring cumulative effects of ion fluence to external models, potentially via coupling with some of the provided interfaces to C/C++, Python, or Fortran. RustBCA is deterministic, and reproduces results exactly with any number of threads on any machine when the PRNG is seeded.

These assumptions are most valid for ions and atoms between 10s of eV and 1000s of keV. Direct simulation of multi-body effects, chemical sputtering, and temperature effects cannot be simulated with the BCA, so use caution when interpreting RustBCA results for ion/target pairs with significant chemical sputtering such as hydrogen on carbon. When using an appropriate interaction potential, RustBCA results for some parameters such as reflection coefficients reproduce the results of high-fidelity modeling below 10 eV for some ion-target pairs - see the [Benchmarks](https://github.com/lcpp-org/RustBCA/wiki/Benchmarks) page and [J Drobny 2023](https://www.ideals.illinois.edu/items/127438) for more details. For energies much larger than 25 keV/amu, RustBCA includes Biersack-Varelas interpolated electronic stopping, which interpolates between Lindhard-Scharff and a modified Bethe-Bloch to cover up to energies where relativistic effects become significant (above ~1 Gev/amu).

# Why RustBCA?

BCA codes are among the oldest ion-material interaction codes; as such, there are many options to choose from: TRIDYN and SDTrimSP, the most widely used and widely validated BCA codes to date after SRIM and sharing with it a common ancestor, TRIM, are not open source, and may have correctness issues with regards to its implementation of the MAGIC formula; neither code is capable of in-memory coupling. [iradina](https://www.nano.uni-jena.de/en/iradina) is open source, but there are no published comparisons to accepted results for sputtering yields, reflection coefficients, or distributions. [SRIM](http://srim.org) is publicly available, but is closed source and has significant correctness issues, particularly with but not limited to light ion sputtering. [IMSIL](https://fke.tuwien.ac.at/forschung/process_simulation/) performs well when compared to experiments on silicon, but is not open source and has not yet been benchmarked with other incident ion species or target conditions. [CORETO](http://www.lps.umontreal.ca/~schiette/index.php?n=Recherche.Corteo) is open source, but relies on pre-generated lookup tables, limiting its functionality, and, according to the [latest version of the manual (2016)](http://www.lps.umontreal.ca/~schiette/uploads/Recherche/Corteo20160816.pdf), is not yet ready for use for sputtering calculations. MARLOWE is available upon request from the IAEA, but the [website](http://web.archive.org/web/20040507044909/http://www.ssd.ornl.gov/Programs/Marlowe/Marlowe.htm) has been down since approximately 2004 and the code is no longer under any development or maintenance; it is not clear what its most recent status is. RustBCA is the _only_ free and open-source BCA code that reproduces accurate results for sputtering yields, reflection coefficients, and distributions for a wide range of incident ion and target conditions. In addition to its other features ([see list below](https://github.com/lcpp-org/RustBCA/wiki#features)), RustBCA is, as far as the developers are aware, the only BCA code that includes tests of core physics components and bindings for in-memory integration with other codes (e.g., plasma codes such as PICs and materials codes such as cluster dynamics).

# Sputtering

![Sputtering yields of silicon for helium, beryllium, oxygen, neon, aluminum, silicon, argon, titanium, copper, krypton, xenon, ytterbium, tungsten, gold, lead, and uranium ions.](https://github.com/lcpp-org/RustBCA/blob/main/paper/corrected_yields.png)

Sputtering yields for various ions on silicon show how RustBCA performs well compared to both F-TRIDYN and experimental data compiled by Wittmaack (2004). Comparison to SRIM shows how that code exhibits anomalous light ion sputtering. Comparison to Yamamura for varying values of the free parameter Q show that it underestimates sputtering yields for high ion-target mass ratios. Reflection coefficients are also shown, but near-zero for M1 > M2.

# Reflection

![Reflection coefficient of neon on tungsten.](https://github.com/lcpp-org/RustBCA/blob/main/docs/home/reflection.png)

Reflection coefficients of neon on tungsten, compared to experiment, the empirical Thomas reflection coefficient, and F-TRIDYN simulations. Note that F-TRIDYN significantly underestimates reflection coefficients  by neglecting single-collision reflections in certain situations due to the particle boundary conditions at the surface; similar issues are present in SRIM.

+Close and Yarwood (1967)

# Implantation

![Implantation profiles of rustBCA and F-TRIDYN on a layered target.](https://github.com/lcpp-org/RustBCA/blob/main/docs/home/B4c.png)

Implantation distributions for a layered target compared to F-TRIDYN. Note that this simulation was performed using F-TRIDYN's original MAGIC coefficients, which results in slightly incorrect (~10% error) nuclear stopping powers.

# Trajectories
![Trajectories of helium ions on titanium.](https://github.com/lcpp-org/RustBCA/blob/main/docs/home/he_ti.png)

Trajectories of helium ions incident on a titanium target.

# Geometry

<img src="https://github.com/lcpp-org/RustBCA/blob/main/docs/spherical_geometry/sphere_trajectories_2.png" alt="Spherical geometry example - hydrogen on boron nitride dust grain." width="500"/>

RustBCA has multiple geometry types, including [spherical ](https://github.com/lcpp-org/RustBCA/wiki/Example:-Spherical-Geometry) and [triangular mesh](https://github.com/lcpp-org/RustBCA/wiki/Example:-Triangular-Mesh-Geometry) geometries. In the above example, a boron nitride dust grain is exposed to a hydrogen beam.

# Features

* Ion-solid interactions for all combinations of incident ion and target species
* Bindings for including ion-material interactions (sputtering, reflection, and implantation) in codes written in [C/C++](https://github.com/lcpp-org/RustBCA/wiki/Bindings:-C), [Fortran](https://github.com/lcpp-org/RustBCA/wiki/Bindings:-Fortran), and [Python](https://github.com/lcpp-org/RustBCA/wiki/Bindings:-Python).
* 0D (infinite, homogeneous target), 1D (finite depth layered target), [2D geometry](https://github.com/lcpp-org/RustBCA/wiki/Example:-2D-Geometry) (triangular-mesh-based inhomogeneous composition), homogeneous [spherical geometry](https://github.com/lcpp-org/RustBCA/wiki/Example:-Spherical-Geometry), and homogeneous [triangular mesh](https://github.com/lcpp-org/RustBCA/wiki/Example:-Triangular-Mesh-Geometry) geometry
* Amorphous solid/liquid and gaseous targets, including targets with both gaseous and liquid elements. See the page on [gaseous targets](https://github.com/lcpp-org/RustBCA/wiki/Example:-Gaseous-Targets) for more details.
* Low energy (<25 keV/nucleon) electronic stopping modes include local (Oen-Robinson), nonlocal (Lindhard-Scharff), and equipartition forms; Includes Biersack-Varelas interpolation to extend electronic stopping validity up to ~1 GeV/nucleon
* Biersack-Haggmark high-energy free-flight paths to greatly speed up high-energy simulations by neglecting very small angle scattering
* Includes Kr-C, ZBL, Lenz-Jensen, and Moliere screened-Coulomb potentials; Includes Lennard-Jones 12-6, Lennard-Jones 6.5-6, and Morse attractive-repulsive interaction potentials using the experimental Adaptive Chebyshev Proxy Rootfinder with Adaptive Subdivision. See the page on [interaction potentials](https://github.com/lcpp-org/RustBCA/wiki/Interaction-Potentials) for more details.
* Includes Newton-Raphson for simple root-finding and optionally includes Adaptive Chebyshev Proxy Rootfinder with Automatic Subdivision and Polynomial root-finding algorithms through the [rcpr](https://github.com/drobnyjt/rcpr) crate for solving the distance-of-closest-approach problem
* Multiple interaction potentials can be used in a single simulation - for example, the He-W interaction can be specified as a Lennard-Jones 12-6 while the W-W interaction can be specified as a Kr-C, for any number of potentials or species. See the page on [interaction potentials](https://github.com/lcpp-org/RustBCA/wiki/Interaction-Potentials) for more details.
* Includes Gauss-Mehler quadrature, Gauss-Legendre quadrature, Mendenall-Weller quadrature, and the MAGIC algorithm to calculate the scattering integral
* Full trajectory tracking of ions and target atoms
* [Human-readable TOML-formatted input file ](https://github.com/lcpp-org/RustBCA/wiki/Standalone-Code:-Input-File)
* [Simple error messages with context to guide the reader towards solutions](https://github.com/lcpp-org/RustBCA/wiki/Error-Messages)
* Output of energies and directions of emitted particles (reflected ions and sputtered atoms). See [the page on output files](https://github.com/lcpp-org/RustBCA/wiki/Standalone-Code:-Output-Files) for more details.
* Output of final positions of implanted ions. See [the page on output files](https://github.com/lcpp-org/RustBCA/wiki/Standalone-Code:-Output-Files) for more details.
* Output of full trajectory tracking for incident ions and target atoms including energy losses and displacements. See [the page on output files](https://github.com/lcpp-org/RustBCA/wiki/Standalone-Code:-Output-Files) for more details.
* Distribution output (reflected ion and sputtered atom energy-angle distributions, implantation distributions) activated with the `--features distributions` flag
* Deterministic output with a user-specified seed to the PRNG

# Generative AI Policy

RustBCA's generative AI policy is the same as the Rust language project, `rust-lang/rust`. That policy can be found [here](https://forge.rust-lang.org/policies/llm-usage.html).