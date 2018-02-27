## VANS_variablePor

Is a solver based on icoFOAM that solves for a coupled free flow and porous media.
The porous field **por** and the effective permeability field **K** should be defined before run the solver (as usual).
The equation solved are the VANS equation for rigid porous media with varying porosity.
This solver actually couple the Navier-Stokes system and the VANS system using a penalization method.

Two other parameters should be defined in the __constant/transportProperties__ 
+ **Len_ref** is the reference lenght of the REV, it's used to compute the pore Reynolds number of each porous REV
+ **flag_k_update** is a flag to activate the metamodel for the permeability tensor. The metamodel search in the database file **result.dat** that should be present in the case folder 

The database search of the metamodel is implemented using the awsome [**nanoflann**](https://github.com/jlblancoc/nanoflann) library. It is a great library that implements efficent Nearest Neighbor search wih KD-trees data structures in C++. Feel free to explore it.

## ico_FFOAM

I a solver for the effective permeability tensor in porous media, based on the icoFoam solver.
It represent a correction to the "classical" permeability tensor in presence of inertia.
The solver solves one row of the tensor, and the parameter **delta_ij** decide wich one.



For example if: delta_ij = (1 0 0) the solver output are the H_11, H_12, H_13 components of the tensor.
This parameter needs to be specified in the __constant/transportProperties__ dictionary of the case.

## ico_KFOAM

Is the same as the solver above but now the output tensor is the permeability tensor in the laminar regime without inertia.