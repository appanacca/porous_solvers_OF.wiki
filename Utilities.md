## set_por

Are two utilities used to initialize the **por** field by the user.
I know that the swak4foam library do the same job but for some reason I am not comfortable at using it so I write these two simple utilities.

The principle is very simple we read the *0/por* file and we set all the values cell par cell based on the position in the domain. Inside the utility definition is possible to define a map function that has the aim to select the points inside the mesh that need to be addressed and in which manner they should be changed.
This map function is called **itf_function** and takes the cell center coordinates and the porous field (plus some other control variables), in this manner the user has the capacity to modify the field.

In our case the function set a linear profile through the interface with the wall normal component *y* of the cell center as control parameter.

## set_K
The same as the above utility but for the **K** field. It use the same concept (in fact the code is very similar), although here the loop is carried out only for the cells that have non null porosity.

