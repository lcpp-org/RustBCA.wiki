It is possible to add custom interaction potentials to rustBCA. In the future, a special user-defined interaction type will be implemented, that can handle any potential of the form P(r) + Q(r), where P(r) is an inverse power-series in r:

![polynomial in inverse monomial form: P(r) = \sum_{i=0}^N\frac{a_i}{r^i}](https://github.com/lcpp-org/RustBCA/blob/master/docs/interactions/klf_2020-09-20_17-28_P50748.600.png)

and Q(r) is an exponential inverse-polynomial of the form:

![Exponential polynomial of the form: Q(r)=\sum_{j=0}^M\frac{b_j}{r_j}\sum_{k=0}^Le^{-c_kr}](https://github.com/lcpp-org/RustBCA/blob/master/docs/interactions/klf_2020-09-20_18-31_l50748.600.png)

For now, implementing a potential in rustBCA consists of the following steps:

1. in `main.rs`, add your potential to the InteractionPotential enum using the following syntax: `InteractionPotential::INTERACTION_NAME{parameter_1: f64, parameter_2: f64, ...}`
2. add a verbose description of your potential in the `impl fmt` block so that error messages involving your potential print correctly.
3. derive the singularity-free distance of closest approach function for your potential by multiplying `F(r) = 1 - V(r)/Er - p^2/r^2` by r to the power of the max inverse-degree of r in F(x), `r^max(2, max(N, M))`
4. add the interaction potential to `interaction_potential()` in `interactions.rs`
5. add the singularity free distance of closest approach function to `interaction.rs`
6. If M=L=0, derive the equivalent monomial-form polynomial coefficients for the polynomial rootfinder
7. For the CPR rootfinder, implement a scaling function of the form `1/(1 + (r/a)^max(2, max(N, M)))`, where a is an appropriate scaling distance.
8. Determine the first derivative of your singularity free distance of closest approach function and add it to `interactions.rs`
9. If necessary, add assertions to `main.rs` to prevent bad combinations of potential/rootfinder/scattering integral.

I recommend a computer algebra system such as Maple, Mathematica, Matlab, or sympy for manipulating the distance of approach function and taking derivatives - tiny errors in the derivative, for example, can break the Newton-Raphson rootfinder and the Newton polishing of the CPR rootfinder.

