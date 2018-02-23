## Cavity Flow

The OF setup for the case descibed in this section is contained in the *cases/cavity_Re100_por08_Klinear* directory.
This setup is intended to solve the trivial *cavity* problem but have the peculiarity to have a porous medium in the bottom part of the cavity.
The boundary conditions and the geometry and mesh setup is trivial. Here I want to explain the specific setup needed for the porous domain.

First of all we start by generating the mesh:

```bash
>> blockMesh
```
Now we have to apply a rotation:

```bash
>> transformPoints -yawPitchRoll '(0 0 -90)'
```
this rotation is needed only because I have used an old *blockMeshDict* and it was simpler to ma that rotate the domain mesh than rewrite the proper dictionary (this should be a point of reflection for the OF developpers...).

Now we can set the porous domain properties. The proper specification are written in the *constant/transportProperties* that we report:

```c++
//******  POROUS CHARACTERISTICS  *******************************************//
LenRef	LenRef [ 0 1 0 0 0 0 0 ] 0.02;
porosity porosity [0 0 0 0 0 0 0] 0.8;
Itf  Itf [0 1 0 0 0 0 0] 0.33;
K_input  K_input [ 0 0 0 0 0 0 0 ] (37.73 17.76 37.73);
k_update 0;
```

