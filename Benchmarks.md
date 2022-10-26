This page will serve to collect the results of post-release benchmarks of RustBCA. These include comparisons to other codes, comparisons to (semi-)empirical formulas, and comparisons to experimental data where available. Benchmarks can be requested using the [benchmark] flag when creating a new issue.

### Hydrogen on Nickel compared to EAM and Experiment

See [examples/benchmark_eam.py](https://github.com/lcpp-org/RustBCA/blob/dev/examples/benchmark_eam.py). EAM and Experimental data from https://doi.org/10.1016/0022-3115(84)90433-1.

![benchmark_h_ni](https://user-images.githubusercontent.com/37962344/197263781-bbb1b23b-ea6f-43bb-8631-890ee4058fd3.png)

This shows that previous assumptions about the energy regime of validity of BCA codes may not be accurate. In particular, results from TRIM were inaccurate below 10s of eV; this seems to have been implicitly extended to all BCA codes in the literature. However, RustBCA has good results for reflection at energies much lower than 10s of eV.

Using the default settings, RustBCA performs well when compared to both experimental data at higher energies and an EAM model at much lower energies. Modification of the default settings, such as using a realistic interaction potential, or changing the weak collision order, is likely to improve the results further.

![Morse](https://user-images.githubusercontent.com/37962344/198111108-eeb745ee-efac-40a2-9167-76c0006fe1d5.png)
