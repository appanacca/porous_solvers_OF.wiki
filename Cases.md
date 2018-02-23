## Cavity Flow

The OF setup for the case described in this section is contained in the *cases/cavity_Re100_por08_Klinear* directory.
This setup is intended to solve the trivial *cavity* problem but have the peculiarity to have a porous medium in the bottom part of the cavity.
The boundary conditions and the geometry and mesh setup is trivial. Except for the definition of 5 new fields that needs to be defined in the 0 directory:
+ **reynolds** is the scalar pore Reynolds number
+ **porosity** is the scalar porosity field
+ **K** is the tensor permeability field
+ **angle_yx** is the scalar angle in degrees between the y and x component of the velocity in each cell
+ **angle_zx** same as above with z and x velocity components

This fields are set and/or calculated automatically so the only things to do is to crate the proper file in the 0 directory, and since they are passive fields is possible to directly use *zeroGradient* as boundary condition for all the patch.
Here I want to explain the specific setup needed for the porous domain.

First of all we start by generating the mesh:

```bash
>> blockMesh
```
Now we have to apply a rotation:

```bash
>> transformPoints -yawPitchRoll '(0 0 -90)'
```
this rotation is needed only because I have used an old *blockMeshDict* and it was simpler to ma that rotate the domain mesh than rewrite the proper dictionary (this should be a point of reflection for the OF developers...).

Now we can set the porous domain properties. The proper specification are written in the *constant/transportProperties* that we report:

```c++
//******  POROUS CHARACTERISTICS  *******************************************//
LenRef	LenRef [ 0 1 0 0 0 0 0 ] 0.02;
porosity porosity [0 0 0 0 0 0 0] 0.8;
Itf  Itf [0 1 0 0 0 0 0] 0.33;
K_input  K_input [ 0 0 0 0 0 0 0 ] (37.73 17.76 37.73);
k_update 0;
```
Let's explain the 5 parameters above:
+ **LenRef** is a length parameters that is used in the solver as a scale to compute the pore Reynolds number, and it is also used to make the permeability tensor dimensional. Usual choices are the fiber diameter of the REV side.
+ **porosity** is the porosity of the REV.
+ **Itf** define the position of the interface between the free-fluid and the domain.
+ **K_input** define the diagonal components of the permeability tensor in their adimensional form.
+ **k_update** is a flag that if switched on (1) update the  permeability field (K) based on the new direction and magnitude of the flow inside each pore (see section *metamodel* for more explanations).

Now that the properties are set we can invoke:
```bash
>> set_por
>> set_K
```
the two commands needs to be invoked in that order (because set_K reads the porosity field) and set respectively the porous media properties in the zone started from the bottom of the cavity to the vertical coordinate equal to Itf.
See the section *utilities* for more explanation of the two.

Now if k_update=1 we need to extract the metamodel database:
```bash
>> tar -xvzf kriging_K.dat.tar.gz
```
if not you can skip this last command.

Finally is possible to run the solver:
```bash
>> VANS_variabPor
```
and post process the result, have fun !

## Permeability computation for a fibrous REV

This section explain how to setup and run the case in *cases/REV_tensorK_computation*, the case define a unitary reference volume (REV) for a staggered fibrous 3D porous medium. It solve in cascade a forced DNS with periodic boundary conditions and the 3 closure problems needed for each row of the permeability tensor.
The setup rely on PyFOAM that is used to define and change easily the simulation parameters. I needed this extra level on top of the classical OF dictionaries because I had to build a database.

