# Mesh File Format Specification

The Mesh file format is oriented at the unity convention:

file: 

Vertices:
```
    V:
    [v1_x,v1_y,v1_z]
    .
    .
    .
```
Triangles:
(in front-clockwise winding order)
```
    T:
    t1_v1
    t1_v2
    t1_v3
    t2_v1
    t2_v2
    t2_v3
    .
    .
    .
```