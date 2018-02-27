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
The solver solves one row of the tensor, and the parameter **delta_ij** decide wich one. Here there are the code snippets that define the somehow new field needed:

```c++
// here nu is a dummy value and should be set equal to 1
dimensionedScalar nu
(
    "nu",
    dimViscosity,
    transportProperties.lookup("nu")
);

// nu_fluid is the real fluid kinematic viscosity
Info<< "Reading nu_fluid\n" << endl;
dimensionedScalar nu_fluid
(
    "nu_fluid",
    dimViscosity,
    transportProperties.lookup("nu_fluid")
);

/*
the vector delta_ij is a 3x1 vector and it represent the 
adimensionalized forcing term to each row of the closure problem
for example to solve for F_11, F_12 and F_13 (first row of the 
Forcheeimer tensor) it should be set as delta_ij (1 0 0)
*/
Info<< "Reading delta_ij\n" << endl;
    dimensionedVector delta_ij
    (
        transportProperties.lookup("delta_ij")
    );

```


For example if: delta_ij = (1 0 0) the solver output are the H_11, H_12, H_13 components of the tensor.
This parameter needs to be specified in the __constant/transportProperties__ dictionary of the case.

The momentum equation is then modified to solve the new system of equations:
```c++
fvVectorMatrix DEqn(    // the temporal term is left for stability reason but at convergence it will be equal to zero        
                    fvm::ddt(D)  
                  + fvm::div(phiU*(nu/nu_fluid),D)
	          - fvm::laplacian(nu,D)
	          - delta_ij
                   );
```
The field D here plays the role of the velocity in a classical NS solver.

## ico_KFOAM

Is the same as the solver above but now the output tensor is the permeability tensor in the laminar regime without inertia. The solver above gives the same result at this one in the Stokes regime since the inertia term in this case will be tend to zero.