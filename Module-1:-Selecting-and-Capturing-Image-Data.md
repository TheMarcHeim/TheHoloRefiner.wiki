# Selection in Unity


# Image Capturing
[https://developer.microsoft.com/en-us/windows/holographic/locatable_camera_in_unity](https://developer.microsoft.com/en-us/windows/holographic/locatable_camera_in_unity)

Common Set Up for PhotoCapture

For all three uses, we start with the same first 3 steps above
We start by creating a PhotoCapture object
    PhotoCapture photoCaptureObject = null;
       void Start()
       {
           PhotoCapture.CreateAsync(false, OnPhotoCaptureCreated);
       }
Next we store our object, set our parameters, and start Photo Mode
   void OnPhotoCaptureCreated(PhotoCapture captureObject)
       {
           photoCaptureObject = captureObject;

           Resolution cameraResolution = PhotoCapture.SupportedResolutions.OrderByDescending((res) => res.width * res.height).First();

           CameraParameters c = new CameraParameters();
           c.hologramOpacity = 0.0f;
           c.cameraResolutionWidth = cameraResolution.width;
           c.cameraResolutionHeight = cameraResolution.height;
           c.pixelFormat = CapturePixelFormat.BGRA32;

           captureObject.StartPhotoModeAsync(c, false, OnPhotoModeStarted);
       }
In the end, we will also use the same clean up code presented here
void OnStoppedPhotoMode(PhotoCapture.PhotoCaptureResult result)
       {
           photoCaptureObject.Dispose();
           photoCaptureObject = null;
       }
After these steps, you can choose which type of photo to capture.