# SIFT

SIFT, or Scale-Invariant Feature Transform, is a way to detect features that is invariant with respect to:
* Scale
* Orientation
* Illumination
* Viewpoint (?)

## The Problem

The problem it's solving is, given we found interest points, how do we match the interest points? We need a **descriptor**, which has to be *invariant* so that the same descriptor for the same keypoint can be matched from different images, and yet also *distinctive* so each one is different from the next.

This comes from having just used the Harris operator to find corners. 

### Harris no good

Harris is no good because it is not rotation invariant, and it's not illumination invariant. We could correlate every Harris matrix with every other Harris matrix, but it would be slow (n**2) and also not invariant as per above. The normalized correlation is only invariant to linear illumination changes, and it's very sensitive to geometric changes, so it's no good either.

## Overview

* Use some method - be it original SIFT, or Harris-Laplace, or something else - to find key points. This gives you scale and localized it precisely.
* Assign orientations to the keypoints
  * Do this by finding the gradient and computing the dominant direction of the gradient
  * Build a histogram of angles of orientation into `n` bins (36?)
  * Just say the orientation is at the peak, the highest orientation:

    ![image](https://cloud.githubusercontent.com/assets/43113/16934344/33058be8-4d0a-11e6-970c-6989c13eefcf.png)

  * Now just re-adjust the orientation so that is the new north. Now any descriptor we build is invariant to x/y, to scale (because of the previous methods), and now to rotation.
  * NOTE: The histogram may be tied, but actually you smooth the histogram and pick the peak:

    ![image](https://cloud.githubusercontent.com/assets/43113/16934448/3542785c-4d0b-11e6-94db-519743ce6c32.png)


* Create a descriptor from the oriented keypoints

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
