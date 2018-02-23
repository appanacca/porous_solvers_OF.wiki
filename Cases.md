## Cavity Flow

The OF setup for the case descibed in this section is contained in the *cases/cavity_Re100_por08_Klinear* directory.
This setup is intended to solve the trivial *cavity* problem but have the peculiarity to have a porous medium in the bottom part of the cavity.
The boundary conditions and the geometry and mesh setup is trivial. Here I want to explain the specific setup needed for the porous domain.

First of all we start by generating the mesh:

'''bash
>> blockMesh
'''


