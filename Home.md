# Welcome to the nSweep wiki!

nSweep is a general Hamiltonian/Rate equation solver written in Matlab. It is intended to simulate the interactions of electron and nuclear spins in quantum dots. The lead authors in 2014 / 2015 were: Sam Gorman, Matt Broome & Will Baker. They are responsible for the core program. If you have to blame one of them for anything - the official scapegoat is Broome.

## Structure

* SpinHam - is a container for the Hamiltonian definition

* --constant coherent terms

* --variable coherent terms (incl time profile for the variable terms)
** --dissipation terms (T1 & T2)
* --incoherent scattering terms
* DensityMatrix - must be initialised
* SpaceDef - the pauli operators defining X/Y/Z rotations of the individual electron and nuclear spins, defining the computational basis
* PauliVecTrans - a tool to map single spin computational basis pairs to the equivalent Singlet-Triplet bases
* BasisProjs - to measure a single probability amplitude out of the density matrix
* eigPlot - plots the eigen-energies of a given Hamiltonian as a function of a variable parameter
* nSweep - ACTUALLY run time evolution. It switches to one of several strategies based on the Hamiltonian supplied:
* --Schrodinger equation - if there are no dissipatiors or incoherent scattering
* --Lindbladian equation - if there are dissipators but no incoherent scattering
* --Louivillian equation - if there is scattering but no dissipators
* --Lindbladian equation in Louiville space - if there is scattering and also dissipators
