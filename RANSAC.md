# RANdom SAmple Consensus (RANSAC)

## Overview

We computed keypoints on both images. We found putative matches. 

Now we want to find some transform T using *some* of the matches, and then *verify* the transformation by searching for other matches *consistent with* T. 

Then we would loop until we find the best one.

This is implemented in OpenCV in [findHomography](http://docs.opencv.org/3.0-beta/doc/py_tutorials/py_feature2d/py_feature_homography/py_feature_homography.html).

## The Problem - Finding Consistent Matches

Some putative ("best") matches are correct. Some are not. 

The ones that are not are just random. 

We want to find the *right* ones so we can compute the right *model* (the right *transform*).

## The Main Idea

Say our model is a line. Given a set of points, say 10 on the line and 1 not on the line, we can compute a model. 

Given the model, we can easily find which points belong to that line - call these "inliers".

**The idea**: Randomly pick some of the points to define the model. Repeat enough times until you find a model with a lot of inliers.

If we include an outlier to generate the model, the model will be wack, and it won't have many inliers, to wit:

![image](https://cloud.githubusercontent.com/assets/43113/17194209/b7397246-540b-11e6-9ade-98c1b5ad52c7.png)

## RANSAC for General Model

### Minimal Set 
Every model has a *minimal set* - the smallest number of points that define the model.

For a line, this is 2 points.

For transformations, you need pairs. How many?
* Translation: 1 pair - just a ∆x and a ∆y.
* Homography: 4 pairs. 
* Fundamental Matrix (for stereo): 8 pairs.

## The Algorithm

* Pick S elements from a sample set
* Instantiate the model
* Get a consensus set Ci - the points within the error bounds of the model, the number of inliers
* If you have a big enough consensus set, terminate right away
* Or, repeat N times, return the model with the best set
* From the best set, average all the possible models from that set to get the best translation. 
  * e.g. if you're doing a translation, say you have 5 translation matches and 2 mismatches. you use 1 match to find the set of inliners - 5. Then from that set of 5 inliers, you have 5 possible transformations, but all are inliers and assumed to be from the Gaussian noise model, so you average the 5 together to get your final translation, which is the proper thing to do in a Gaussian noise model.

## Parameters

### Size of sample set

The number of points in S. Usually this is the minimum number needed to fit the model

### Distance Threshold

Distance threshold ∆, of how far away from the model is considered an inlier.

You need a noise model. Two-dimensional Gaussian? Chi distribution?

Anyway, given a noise model, you can generate a distance model, and given a distance model, you can pick a threshold, e.g. pick such that 95% probability that, when the point is an inlier, d < t.

### Number of samples N

How many times are we going to draw a sample?

Choose N so that, with probability p (say 0.99), that **at least one** random sample set is free from outliers. This depends on the outlier ratio, e.g. if there are no outliers, just need to check 1, if there are only outliers, then can check infinite and we still won't get it.

#### Computing N

Say s is number of points to compute a model, p is probability of success, and e is the proportion of outliers, e.g. .75 means 75% of points are outliers.

* P(inliner) = (1 - e)
* P(set of all inliers) = (1 - e)^s
* P(set of at least one outlier) = 1 - (1 - e)^s
* P(N sample sets have at least one outlier) = (1 - (1 - e)^s)^N
* We want `N` such that `(1 - (1 - e)^s)^n < (1 - p)`

Solution: `N > log(1 - p) / log(1 - (1 - e)^s)`

#### Values of N

If p is 0.99, and we need 4 points, and *half* are outliers, then N need only be 72 to have a >= 99% chance that one set is a correct set.

Not bad!

#### What N to pick?

Nicely enough, this *is not affected by the number of putative matches*!

It only depends on the *percentage of incorrect ones*. 

#### Adaptive N

Start off assuming 100% are outliers - so the outlier ratio e = 1.0, and the num samples needed is N = infinity.

Pick a sample, compute the number of inliers. Set e' to `1 - num_inliers / total_points`. If e' < e, set e = e' and recompute N from e:

    N = log(1 - p) / log(1 - (1 - e)^s)

Increase sample_count by 1, repeat until sample_count >= N. 

If the object isn't there, this may go on for a while... so you may want to terminate early?

## The Not-So-Good

Not so good at getting multiple fits.

Really not good for approximate models (e.g. kind of a plane, but not really a plane).

