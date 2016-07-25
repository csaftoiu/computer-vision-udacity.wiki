# Matching

## Nearest Neighbor

Try everything with everything else, pick the best match.

This may be really expensive (thousands vs. thousands), so really you use *approximate nearest neighbor* of each feature, to feature vectors in the database.

### k-d tree

Put all the training set in a *k-dimensional tree*, you get `log n` lookup instead.

Can get 100-1000x faster while finding the true nearest neighbor 95% of the time.

## Wavelet Hashing

Summary: compute wavelets of your vectors, say three wavelets, each with 10 values with overlapping borders. Then you have 1000 bins, place each vector to match in the bin, and only do brute force within the bin.

## Locality Sensitive Hashing

The idea is to create a hash function where the `hash(p)` has a "not-so-small" probability to equal to the `hash(q)`, if `p` and `q` are close to each other, and has a low probability.

Thus you put close points into the same bin. 

Then just search the bin.

Paper reference: *"Kernelized Locality-Sensitive Hashing for Scalable Image Search"*. (NOTE:"Kernel" here does not refer to the kernel of a filter, but rather, a way to map from some dimension to some higher dimension.)

## Robust Matching

*(See also: [[Robust Error Functions]])*

Simple summary: Take best 2 matches and do the ratio test (~.75 ratio of best 2 distances) to not get bad keypoints.

