Since we're linking against [[TensorFlow]] anyways and want to keep the number of dependencies small, we should investigate an approach similar to https://github.com/davidsandberg/facenet **instead of using dlib** (which is the more popular/standard way also used by [go-face](https://github.com/Kagami/go-face)).

Lots of useful information provided by Emmanuel Leroy can be found in [[Inbox]].

![](https://www.facefirst.com/wp-content/uploads/2017/01/AdobeStock_123607404-copy.jpeg)

## Links ##
- https://cheppers.com/deploying-distributed-face-recognition-application-kubernetes - Deploying a distributed face-recognition application with Kubernetes
- http://dlib.net/ - Machine learning library, good for face recognition
- https://github.com/Kagami/go-face - implements face recognition for Go using dlib,
- https://github.com/esimov/pigo - Pigo is a face detection library implemented in Go
- https://gocv.io/ - GoCV gives access to the OpenCV 4 computer vision library.

**[[Back to Metadata|Metadata]]** - see also: [[Sidecar Files]]
