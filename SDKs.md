# AR Foundation
* Augmented reality platform developed by Unity
* Cross platform compatibility. AR Foundation must be supplemented by the target platform packages
    * ARCore XR Plugin (Android)
    * ARKit XR Plugin (iOS)
    * Magic Leap XR Plugin (Magic Leap)
    * Windows XR Plugin (HoloLens)
* A set of MonoBehaviours and APIs 

# ARCore
[ARCore](https://developers.google.com/ar/develop) provides two different SDKs for using Unity to develop AR apps for Android
1. AR Foundation with ARCore XR Plugin and ARCore extensions
2. ARCore SDK for Unity

## ARCore Extensions for Unity's AR Foundation
High-level cross platform API. Is cross platform and can be built for either Android or iOS

Key features of ARCore:
* Depth API
* Augmented Images
* Cloud Anchors

## How ARCore works
* Tracks postition of the device.
    * Camera: identifying interesting points (features). Tracking these points, in combo with the device's intertial sensors
    * Determines the position and orientation of the device
* Detection of flat surfaces
* Estimation of the average lighting in the area
* Can by the understading place virtual objects, annotations, other info into the real world

**Motion Tracking**
* Uses SLAM algorithm
* Tracking feature points
* Visuals combined with intertial -> *pose* (position and orientation) relative to the world
    * Virtual objects can be rednered from the correct perspective -> virtual object appear as parts of the real world

**Environmental Understanding**
* Looks for clusters of feature points that appear to lie on common horizontal or vertical surface -> planes
* ARCore finds the boundaries of the planes
* Enables you to place virtual objects resting on flat surfaces
* Flat surfaces without texture/features (white walls f.ex) is hard to detect. 

**Depth Understanding**
* Can create depth maps
    * Images contain data about the distance between planes from a given point
    * Only using RGB camera
        * Can be supported by additional time-of-flight sensors
* Virtual objects can collide with virtual objects and be occluded

## Depth API
Uses RGB camera to create [depth maps](https://en.wikipedia.org/wiki/Depth_map). The depth map enables us to place virtual objects in fornt of or behind real world objects. 

ARCore support [these](https://developers.google.com/ar/discover/supported-devices). We will be using a [Samsung Galaxy SM-A207F/DS](https://www.gsmarena.com/samsung_galaxy_a20s-9852.php). This is on the list, but it does not seem to be supporting Depth API. This is a requirement.

### Depth maps
The API uses a depth-from-motion algortihm to create depth maps. This data is written to the depth buffer automatically. 

* This algorithm works by taking multiple images from different anles and compare them to estimate the distance to every pixel as a user moves the phone. 
  * Phones with additional sensor information such as time-of-flight sensors includes this in the algorithm as well. Will help stationary estiamtion as well.
* Surfaces with few (or no) features (such as white walls) gives the algrotihm a tougher time
* The algorithm treats pairs of camera images as two observation of an assumed static scene. 
  * If parts of the environment is non-stationary (something moves, such as a person) the static elements of the scene will get a more accurate estiamtion of the depth, but the non stationary elements will be weakened. 
* The algorithm works the best if the device is moved a few centimenters when in use

#### Accuracy of readings 
The Depth API is providing data from 0 to 8 meters, but works the best between 0.5 meters and 5 meters. The error increases quadratically with the distance from the camera. 

### Alternative uses of the Depth API
* Collisions: virtual objects can bounce off of real world elements
* Measure distance
* Manipulate lighting in a scene
* Re-texture real world objects (floor to water for example)
* Manipulate depth of field
* Add environmental effects