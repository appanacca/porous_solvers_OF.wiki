## H_database.dat
Inside this file I collect all the realization of the experiments run with the setup shown in "cases/REV_tensorK_computation". The first line of the file indicate the content of each column, they basically are the parameters to set for a permeability tensor computation of a defined REV and the results. They are in order:
+ horizontal (x-y) angle of the volume force g
+ vertical (x-z) angle of the volume force g
+ magnitude of the volume force g
+ porosity of the REV
+ pore Reynolds number
+ first diagonal component of the permeability tensor
+ second diagonal component of the permeability tensor
+ third diagonal component of the permeability tensor

## gen_krig_database.py
This script read the database described before and build a Kriging metamodel for it. After the metamodel building it generate new prediction inside the parameter definition and create as output a new database with the same signature as before, but with much more points.
This is needed since in the solver *VANS_variablePor* this file will be the input for the construction of a KD-tree data-structure that given the 4 input parameters give as output the 3 elements of the permeability tensor.
For the kriging parameters explanation see the openturns [documentation](http://doc.openturns.org/1.7/sphinx/user_manual/response_surface/kriging.html)