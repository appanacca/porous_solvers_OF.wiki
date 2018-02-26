## set_por

Used to initialize the **por** field by the user.
I know that the swak4foam library do the same job but for some reason I am not comfortable using it so I write this utility.

The principle is very simple, we read the *0/por* file and we set all the cell values based on the relative position in the domain. Inside the utility definition is defined a map function that select the points inside the mesh that need to be addressed and in which manner they should be changed.
This map function is called **itf_function** and has the signature:

```c++
template<typename T1, typename T2> 
void itf_function(
                  const double& itf_value, 
                  T1& cell_por_value,
                  const T2& cell_height,
                  const double& por_max,
                  const double& len_ref
                 )
```
which takes first the the **itf_value** that is a control parameter usable inside the function, then porous field and the cell center coordinates field and final some other control variables. 
In this manner the user has the capacity to modify the field as he wish.

In our case the function set a linear profile through the interface with the wall normal component *y* of the cell center as control parameter.

## set_K
The same as the above utility but for the **K** field. It use the same concept (in fact the code is very similar), although here the loop is carried out only for the cells that have non null porosity.

