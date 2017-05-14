After some trial and error, we think the following changes are required to transform the camera matrices and the model data into common notation:

    Eigen::Vector3d P_w(model.V(thisVertex,2), model.V(thisVertex, 0), model.V(thisVertex, 1));
