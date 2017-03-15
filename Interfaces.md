# Architecture

![](http://i.imgur.com/4TxVyhC.png)

# Interfacing from module 1 to module 2
* Save images to file.
* Save mesh in specified file format.
* execute:
```
	var refiner = new NativerRefinerComponent.NativeRefiner();
	refiner.reset();
	for all images:
		refiner.addpicture(path, CameraViewTransform, CameraProjectionTransform);
	refiner.addInitModel(path)
	var asyncOp = refiner.Refine()
```
* define lambda for progress updates:
```
	asyncOp.Progress = (asyncInfo, progress) =>
		{do UI update of progress bar};

```
# Interfacing from module 2 to module 3
* execute (yields thread to other UI Threads):
```
	var async pathOfRefinedMesh = await asyncOp;
```
* load mesh from path

# References

Project NativeRefinerComponent has to be referenced in C# project as well in both assemblies.