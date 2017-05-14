After some trial and error, we think the following changes are required to transform the camera matrices and the model data into common notation:

## Model data (.obj) 
If we define the global frame z-axis as being vertical and if we don't want the model to be mirrored, we have to interpret the 

* 1st column in the .obj file as y-components
* 2nd column in the .obj file as z-components
* 3rd column in the .obj file as x-components

In the code, this permutation is now implemented in the form of

    Eigen::Vector3d P_w(model.V(thisVertex,2), model.V(thisVertex, 0), model.V(thisVertex, 1));

for the vertices and 

    Eigen::Vector3d N_w(model.VN(thisVertex, 2), model.VN(thisVertex, 0), model.VN(thisVertex, 1));

for the normals (Haven't checked yet whether the normals need to be permuted the same way as the vertices - but it seems unlikely that they would use different conventions in the same .obj file). Furthermore, it would be more convenient to permute the data directly at the beginning (when loading the model), so that we don't have to care about it any further: **TBD**.

## Camera matrices
### cameraViewTransform

From the holoLens (HL) we get: 

                             | T11 T12 T13 T14 |
    cameraViewTransform_HL = | T21 T22 T23 T24 |
                             | T31 T32 T33 T34 |
                             | 0   0   0   1   |

Re-casting this into the form 

                               |-T31  T32  T33 -T34 |
    cameraViewTransform_Ours = | T11 -T12 -T13  T14 |
                               | T21 -T22 -T23  T24 |
                               | 0    0    0    1   |

To be continued (meanwhile, cf comments in code on convention for cameraViewTransform_Ours)