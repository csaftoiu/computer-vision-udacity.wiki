# SIFT

SIFT, or Scale-Invariant Feature Transform, is a way to detect features that is invariant with respect to:
* Scale
* Orientation
* Illumination
* Viewpoint (?)

## Matching

Brute-force matching can be really slow. How to speed it up?

### Wavelet Hashing

See this [video](https://www.youtube.com/watch?v=qf1jXxvkPs0). 

Summary: compute wavelets of your vectors, say three wavelets, each with 
10 values with overlapping borders. Then you have 1000 bins, place each
vector to match in the bin, and only do brute force within the bin.

### k-d tree

Put all the training set in a *k-dimensional tree*, you get `log n` 
lookup instead.

## Tutorial Links

* http://aishack.in/tutorials/sift-scale-invariant-feature-transform-introduction/
* http://aishack.in/tutorials/implementing-sift-opencv/
* 
  * Extracting: http://docs.opencv.org/3.1.0/da/df5/tutorial_py_sift_intro.html#gsc.tab=0
  * Matching: http://docs.opencv.org/master/dc/dc3/tutorial_py_matcher.html#gsc.tab=0
