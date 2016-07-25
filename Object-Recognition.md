# 3D Object Recognition

## Training

First, **extract the outlines** with background subtraction (i.e. put it against a black background). 

Then, compute the keypoints - the SIFT descriptors.

## Testing

Take the keypoints of the *test* image, and compare each keypoint to the keypoints of the *training* images (see: [[Matching]] for how to match.)

Search for a **consistent solution** (e.g. assuming the difference between images is an *affine* transform).

How many pairs do you need for an affine transform? 1 for translation, 2 for similarity, 4 for a homography. It's **three**!

### Find the Affine Transform

If I find **three good matching points** in each one, you can compute an affine transform. Tells you where every point in the test image should be in the train image. Then you see if the keypoints from the train image land on matching keypoints for the affine transform.

### Match the Outline

You can match the outline from your training image, and just draw it onto the test image.

### Works for Occlusion!

Just need to see "enough" of the image (i.e. 3 keypoints) to do the alignment. Then can draw out the rest.


