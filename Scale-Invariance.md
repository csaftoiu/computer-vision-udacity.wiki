# Scale Invariance

## The Problem

Harris corners are not invariant to scale!

How to fix this?

## Corresponding Sizes Look Same

The corresponding sizes in the same images, look the same.

So you have to pick the circle where they look the same. And we have to do this **independently** for each image!

## The Solution

We need a function on a region which is *scale invariant*. That is, if everything is doubled precisely, then the function value will be the same. e.g. average intensity would satisfy this, though it won't work for feature point detection.

Given the function, we can compute the scale-invariant function over regions of different sizes. Pick the region size which provides the same value:

![image](https://cloud.githubusercontent.com/assets/43113/17118177/5fe8ca52-5274-11e6-871b-1f8711a3b207.png)

These cover the same *region* of the image, between two pictures - matching scales.

## The Function

### Properties

You want **one stable sharp peak**. That is, it has to have peaks (not a plateau), and it has to have only *one* peak.

You want one which **responds sharply to contrast** (sharp local intensity change).

At the right scale, you want that sharp contrast. If too close, no contrast, if too far, not enough contrast.

So finding *points of high contrast* (i.e. edges, corners).

### Kernels!

The function is often just a **kernel** - see earlier lecture.

The Mexican Hat Operator - the **Laplacian of Gaussian**. Review the **edge detection** lectures.

### Difference of Gaussians

Instead of the Laplacian of Gaussian, which is annoying, just do the Laplacian of Gaussians. You get a curve which looks really similar to the Laplacian of Gaussian.

## Key Point Localization

Find the local extremum (either max or min) in scale as well as space. Same as with corner detection, it has neighbors in x and y, a keypoint/interest point has a neighbor in one scale up and one scale down:

![image](https://cloud.githubusercontent.com/assets/43113/17119550/72349e50-527b-11e6-9204-7d13cf99b2a1.png)

Find the local extremum, then eliminate the edges. (OpenCV SIFT's `edgeThreshold` parameter is to cut off keypoints below a certain threshold if they're on an edge.)

### Example

Consider image at the first octave (first scale):

![image](https://cloud.githubusercontent.com/assets/43113/17119573/9cf3d28c-527b-11e6-8d1b-96c547c02a0b.png)

Blurrier and blurrier is the gaussian being applied more and more. Then you get your difference of gaussians:

![image](https://cloud.githubusercontent.com/assets/43113/17119590/b1735354-527b-11e6-9f26-c8b212fec061.png)

* Take each pixel, compare to neighbors in space and neighbors in scale. You get the extrema.
* Then, you ensure a certain contrast > a certain amount (`contrastThreshold` parameter in OpenCV SIFT)
* Then you remove edges. 

Results:

![image](https://cloud.githubusercontent.com/assets/43113/17119625/e25ca7fe-527b-11e6-853f-2cf7766517fe.png)

These are **robust with respect to scale**. 

## Another Approach

Use Harris corner to get the corners, do it to all scales. Then you get the Laplacians in the scale direction. You find points that are the maximum in space re: Harris, and are maximum in scale re: the Laplacian direction. This is called **Harris-Laplacian**. In their paper, it does way better than SIFT.

