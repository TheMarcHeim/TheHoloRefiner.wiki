# Interfacing from module 1 to module 2
execute:
```
	var refiner = new NativerRefinerComponent.NativeRefiner();
	refiner.reset();
	for all images:
		refiner.addpicture(path, CameraViewTransform, CameraProjectionTransform);
	refiner.addInitModel(path)
	var asyncOp = refiner.Refine()
	//lambda for progress
	asyncOp.Progress = (asyncInfo, progress) =>
		{do UI update of progress bar};

```
# Interfacing from module 2 to module 3
```
		var async pathOfRefinedMesh = await asyncOp;
```