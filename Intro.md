# What is Computer Vision?

It's about building an *interpretation* of the image. E.g., what is actually in the image?

It's different from **image processing**, which is taking an image as input and outputting another image as output.

It's different from **computer photography**, which is about going from a light source or set of light sources, to some sort of image (e.g. building new types of cameras).

## Building up a Percept

"Seeing" is understood as using *measurements* to build a *percept* (i.e. a representation) of what is in the world.

The measurements part - this would relate more to image processing - measuring what is in the image, e.g. the color value at a given pixel. But *percept* is different.

* Consider optical illusion where two pixels of the same color are perceived as lighter/darker than each other:

    ![image](https://cloud.githubusercontent.com/assets/43113/16788206/d487e6f8-4857-11e6-98c6-8c1911f6d924.png)

* Consider the ball rolling scenario, where the ball does the same thing, but the shadow does something different, and based on where the shadow is, the percept is different:

    * Either ball rolling to far corner:

        ![image](https://cloud.githubusercontent.com/assets/43113/16788181/a661ec38-4857-11e6-9612-79e3563f7647.png)
 
    * Or ball flying upwards and off to the right:

        ![image](https://cloud.githubusercontent.com/assets/43113/16788195/c6f1f362-4857-11e6-9b18-f4dbc289b3bf.png)

* Or this one:

    ![image](https://cloud.githubusercontent.com/assets/43113/16788174/9403ba1c-4857-11e6-96bc-64ba8358af85.png)

    Where the green square can remain unmoved, but the *shadows* move, and we perceive the green square lifting up:

    ![image](https://cloud.githubusercontent.com/assets/43113/16788217/f0627e88-4857-11e6-90f0-79eebf6b6064.png)

# Applications

* Surveillance
  * Track people
* Building 3D models
  * Go from set of flat images, to 3D models
  * Kinect was able to go from image, to depth image, to skeletal reconstruction (using some machine learning techniques as well)
  * Medical image: go from MRI to 3d model of brain, project on actual patient
* Motion capture
* OCR 
  * License plate reader
  * Handwritten digit recognition: zip codes, checks, etc.
* Face Recognition
  * Face Log-in - recognizes face, logs onto computer
  * Camera detect faces, only take picture when people are smiling and not blinking
* Object Recognition
  * In supermarkets
  * Point phone at a monument, figures out which one it is and pulls up info
  * Smart cars:
    * recognize pedestrians
    * proximity for rear/front
  * Sports:
    * first down line
    * offsides line

# Why study it?

It is cool, and way more fun than building compilers.

