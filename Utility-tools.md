## Mesh generation
![gmsh](https://github.com/user-attachments/assets/194818f3-9cd5-4233-a10c-aaeaf617063f)
<img src="[drawing.jpg](https://github.com/user-attachments/assets/194818f3-9cd5-4233-a10c-aaeaf617063f)" alt="drawing" width="200"/>

No meshing tools are shipped with this code, but [gmsh](https://gmsh.info/) (and [its Python API](https://pypi.org/project/gmsh/)) is suggested for generating meshes. The mesh should be exported to ```xdmf``` format, which can be generated thanks to [meshio](https://github.com/nschloe/meshio/tree/main). 

Beware that the user is the sole responsible for the conherence of the mesh with respect to their definition of the boundaries (overriden ```_make_boundaries()``` method) and boundary conditions (overriden ```_make_bcs()``` method).



## Visualization
![paraview](https://github.com/user-attachments/assets/6658c108-1506-4057-92d7-a7a64d978b50)

[Paraview](https://www.paraview.org/) is suggested for visualizations, whether it be for ```csv``` timeseries or fields saved as ```xdmf```.
