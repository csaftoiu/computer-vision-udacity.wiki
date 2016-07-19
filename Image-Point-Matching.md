# Image Point Matching

To match same object in multiple images:

* Want to find the points on both images
* Then match them
* Then compute affine transform to align objects together

## Matching with Features

* Must find the same points in independent images of the same object, to have a chance of matching them
* Must correctly match the corresponding points - should be distinct enough that can find the correspondences
* Want way fewer features than pixels (compact & efficient)
* Descriptor should be fairly local (based upon just the immediately surrounding pixels)

## Applications

* Image alignment (e.g. panoramas)
* 3d reconstruction (same points from multiple angles)
* Motion tracking
* Object recognition (find object in scene from a database of objects)
