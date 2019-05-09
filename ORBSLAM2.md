### Links
[ORBSLAM2 original github page](https://github.com/raulmur/ORB_SLAM2)
[make dll package](https://github.com/gggliuye/orbslam_win64_dll)

## ORB feature extraction
### 1. fast feature + brief descriptors
- using the same as openCV library did, basic fast feature and pyramid brief descriptors (using parameter wtaK = 2, indicates the calculation method)
- the pyramid extraction is just like the other ones.
- However to make the features equally distributed in the whole image (other than concentrated in some areas). The algorithm equally divide the different scale of image into small patches ("node" in source code), each of these will content one point.
### 2. matching the points
#### these are named as "Search by projection/DBOW" methods
there are different forms of these methods, e.g. match between two frames, match a frame to the local map(a set of points). The basic idea of these methods are:
- set a initial pose estimate of the frame pose (by the last frame, or by motion model, or with the DBOW search).
- for each point in the reference (a keyframe or a set of map points). Project the point into the image frame by the upper pose estimate. (jump the bad points and the points out of image view)
- Search the points in the image frame, that are close to the reference point (with in a radius defined by the point of view). Find the one with a closest descriptor.
- If the smallest descriptor distance is smaller than a threshold (roughly 100: , for more precise result: 60), check the orientation of the descriptor. If all passed, we get one match pair.
- Find the total number of the matches, if is larger than a threshold(about 15 or 20) -> match successes!