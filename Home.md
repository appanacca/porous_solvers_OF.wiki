![](https://github.com/appanacca/porous_solvers_OF/blob/master/logo.png)

# Porous OpenFOAM solver and utils

The repository contains some of the OpenFOAM extension that I developped for my PhD.
The naming convention is the same one used in the actual [manuscript](https://github.com/appanacca/manuscript).
## ico_FFOAM

I a solver for the effective permeability tensor in porous media, based on the icoFoam solver.
It represent a correction to the "classical" permeability tensor in presence of inertia.
The solver solves one row of the tensor, and the parameter **delta_ij** decide wich one.
For example if: delta_ij = (1 0 0) the solver output are the F_11, F_12, F13 components of the tensor.
This parameter needs to be specified in the __constant/transportProperties__ dictionary of the case.

## ico_KFOAM

Is the same as the solver above but now the output tensor is the permeability tensor in the laminar regime without inertia.

## set_por_hill_y and set_K_hill_y 

Are two utilities used to initialize the **K** and **por** fields by the user.
I know that the swak4foam library do the same job but for some reason I am not confortable at using it so I write these two simple utilities.
Also it could be modularized a little more, for example linking a function that define the interface instead that hardcoding it inside the utility. Feel free to improve my work.