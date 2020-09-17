# Installation

Dependences:
* Python 3.6+
* Numpy, Matplotlib, toml, Shapely, scipy
* rustup

Optional Dependencies:
* HDF5 libraries
* rcpr: https://github.com/drobnyjt/rcpr

Ubuntu 18.04 LTS:
1. Make sure you have Python 3.6+ (this comes natively in Ubuntu 18.04)
2. Install curl, `apt-get install curl`
3. Install rustup, the Rust toolchain (includes rustc, the compiler, and cargo, the package manager) from https://rustup.rs/
4. Install pip for Python-3, `apt-get install python3-pip`
5. Install Python librarires, `python3.# -m pip install numpy matplotlib shapely scipy`
6. Install Python toml library from source:
- `git clone https://github.com/uiri/toml.git`
- `cd toml`
- `python3.# setup.py install`
7. Install Cargo, `apt install cargo`
8. Build RustBCA
- `git clone https://github.com/lcpp-org/rustBCA`
- `cd rustBCA`
- `cargo build --release`
9. Optional: Build RustBCA with optional dependencies, rcpr & hdf5
 - `cargo build --release --features cpr_rootfinder,hdf5_input`
10. input.toml is the input file -- see usage for more information
11. `cargo test` will run all tests
12. Optional: `cargo test --features cpr_rootfinder` will run all optional tests