To set up the package, run:
```
wf init
``` 
This command creates a new directory in the user's home directory called `~/wf-user-files`. This directory contains a number of files the user can edit to control various settings.

Any files that need to be provided by the user (POSCAR, SLURM submission script, and spin pairs file) are pulled from this directory, and as such, must be stored here. A subdirectory containing examples of these files is included in `~/wf-user-files`.

Additionally, the command asks for the path to the folder containing the pseudopotentials and sets it as an environment variable. 

The included files are:

- *BulkE_dict.txt*: a text file containing the ground state energy in eV for a single atom of various atomic species in the bulk state. These energies are used to calculate the vacancy and formation energies in later steps. This file contains energies for H and O as well, which are corrected as described in Mason et. al (2010).
- *MagMom_dict.txt*: a text file containing the magnetic moments of various atomic species. If a species is not listed, a default value of 0.6 is used.
- *opt_incar_params.toml*: a TOML file containing user-defined INCAR parameters for structural optimization calculations. These are the parameters applied to all structural optimizations, though specific parameters can also be defined for an individual set of calculations. If parameters are not defined, values will first default to the [MP Relax Set](https://pymatgen.org/pymatgen.io.vasp.html#pymatgen.io.vasp.sets.MPRelaxSet) from Pymatgen, then to the VASP default. 
- *pdos_incar_params.toml*: a TOML file containing user-defined INCAR parameters for PDOS calculations. As with *opt_incar_params.toml*, parameters in this file apply globally, and also default to the  [MP Relax Set](https://pymatgen.org/pymatgen.io.vasp.html#pymatgen.io.vasp.sets.MPRelaxSet) then the VASP default if not defined. 
- *base_settings.toml*: a TOML file that is used as the template for the calculation-specific *settings.toml* file. See Calculation Settings for more information. 
- *integration_bounds.toml*: a TOML file that defines the integration bounds by electron orbital. These values are used in integrating the PDOS, and are given in eV. 

The above files can all be adjusted as desired by the user. 

References:
1. Mason et. al. (2010) [https://link.aps.org/doi/10.1103/PhysRevB.81.125423](https://link.aps.org/doi/10.1103/PhysRevB.81.125423)