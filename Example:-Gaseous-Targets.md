# Energy Loss of Energetic Helium in Lithium Vapor Layer

This example uses the 1D geometry mode to have a micron-thick layer of lithium vapor on top of a micron thick layer of liquid/amorphous solid lithium.

Note that two species of lithium are used - one, for the gas layer, has 0 bulk and surface binding energies. The other, for the dense amorphous solid/liquid layer, uses the textbook values of 1.64 and 1.64 eV respectively.

![Trajectories of helium and lithium in a target that has a layer of lithium vapor and a layer of dense lithium.](https://github.com/lcpp-org/RustBCA/blob/master/docs/lithium_vapor_shield/gas_and_liquid.png)

![Electronic and nuclear energy losses in the vapor/liquid lithium layers. Image shows constant energy loss in vapor layer and peaked energy loss in the dense layer.](https://github.com/lcpp-org/RustBCA/blob/master/docs/lithium_vapor_shield/lithium_vapor_shield_energy_loss.png)

![Nuclear energy loss in the vapor/liquid lithium layers. Image shows the triangular shape of the energy deposition profile after passing through a relatively dense vapor layer.](https://github.com/lcpp-org/RustBCA/blob/master/docs/lithium_vapor_shield/lithium_vapor_shield_nuclear_energy_loss.png)

# Input File

The input file (Mesh1D format) for this simulation is located below:

[lithium_vapor_sheild.toml](https://github.com/lcpp-org/RustBCA/blob/master/examples/lithium_vapor_shield.toml)

To run this input file, run `cargo run 1D --release examples/lithium_vapor_shield.toml` in the rustbca directory.