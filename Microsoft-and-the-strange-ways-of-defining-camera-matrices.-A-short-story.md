After some trial and error, we think the following changes are required to transform the camera matrices and the model data into common notation:

### Model data (.obj) 
If we define the global frame z-axis as being vertical and if we don't want the model to be mirrored, we have to interpret the 

* 1st column in the .obj file as z-components
* 2nd column in the .obj file as y-components
* 3rd column in the .obj file as x-components

In the code, I implemented this permutation in the form of

    Eigen::Vector3d P_w(model.V(thisVertex,2), model.V(thisVertex, 0), model.V(thisVertex, 1));

and 

    Eigen::Vector3d N_w(model.VN(thisVertex, 2), model.VN(thisVertex, 0), model.VN(thisVertex, 1));

to be continued