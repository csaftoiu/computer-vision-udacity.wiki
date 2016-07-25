# Feature-Based Alignment Algorithm

## Outline

1. Extract features - yep, SIFT
2. Compute "putative" matches, i.e. potential matches - yep, brute-force nearest neighbor or kd-tree, etc.
3. "Loop until happy":

    * *hypothesize* a transformation T from **some** of the matches
    * *verify* the transform
    * keep doing until we find a "good" solution

## Feature Matching

We found the *best* match. How do we know it's a *good* one?

### Finding Good Matches

The idea is to only match "similar enough" matches. 

Take the SSD of the two descriptors - sum of square differences, i.e. squared Euclidean distance - and if it's less than some threshold, it's ok.

(Note: The goal is to find *enough* good matches - not all of them - and not find too many bad matches.)

### Problem with SSD thresholding

The problem is sometimes, your best match is actually an incorrect match, and it has a low SSD.

![image](https://cloud.githubusercontent.com/assets/43113/17120995/29a72b94-5285-11e6-8ba8-2884a2302945.png)

What to do?

### Second-Best Ratio

Look at ratio of the best SSD to the 2nd-best SSD. 

The idea is if there is no match, e.g. say a keypoint is occluded, then the best match will just be some random point, and so too will the second-best match be. And these will be pretty similar. 

But if there is a match, the best match should be way better than the second-best match.

![image](https://cloud.githubusercontent.com/assets/43113/17121390/50809126-5288-11e6-9df4-0aeae2d93195.png)

So a ratio of <= 0.35 or so you will have almost only good matches. 

#### Throwing Out Baby With Bathwater?

Yes, we are throwing a lot of correct matches. But we only need a few, and we assume we have a bunch already, so that's ok.

## 


