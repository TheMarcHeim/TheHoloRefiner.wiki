[Testprogram](https://www.dropbox.com/s/90e8kfoczflcy68/RefinerTest.zip?dl=0)

# Usage
* unzip and start
* link proper Native Refiner Project (right click on solution + add project + delete old native refiner in Solution)
* all files have to be in Working folder(click test)
* open object file
* provide image and view and projection matrix as profilename.png + filename.png.matr in working directory


filename.png.matr format:
```
view:
1,1,1,1
2,2,0,3
0,0,0,2
0,0,4,0

projection:
0,0,5,0
0,44,35,0
45,0,0,0
5,0,0,0

```