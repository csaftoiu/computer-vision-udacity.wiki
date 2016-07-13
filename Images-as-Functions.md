# Images as Functions

An image can be thought of as an array of pixel values. Or, you can think of it as a function, `I(x, y)`, which gives the intensity (aka pixel value) at that point. You can plot this function. They are equivalent:

![image](https://cloud.githubusercontent.com/assets/43113/16788753/642fce7a-485c-11e6-8df3-5201b02d78ed.png) ![image](https://cloud.githubusercontent.com/assets/43113/16788755/6b88e378-485c-11e6-9ce4-0c3708b5e99e.png)

This is a 2-dimensional function, of course. Now you can smooth the function and, go from that smoothing, back to the image. These are exactly equivalent:

![image](https://cloud.githubusercontent.com/assets/43113/16788767/85267e94-485c-11e6-9dd1-e5d676682b37.png) ![image](https://cloud.githubusercontent.com/assets/43113/16788768/8837b2d8-485c-11e6-9275-89ac17ecba35.png)

## Bounds

`x` and `y` are limited (i.e. it's a rectangle), and the intensity is limited between some min and some max. This is not necessarily 0 to 255, it can be 0.0 to 1.0 or -0.5 to 0.5, etc. Sometimes corresponds to intensity (e.g. min is the blackest black, max is the whitest white), but for other things like image derivatives, it's just some real number.

## Color Images

Color images just have `f(x, y) = [r(x, y), g(x, y), b(x, y)]`, i.e. a vector of three functions.

## Noise

Noise is just another function you add to your image function to get a new function.

### Types of Noise

* **Salt and Pepper Noise** - random black & white pixels
* **Impulse Noise** - random white pixels
* **Gaussian Noise** - intensity variations according to a normal distribution. This is the **most common type of noise**.

### Gaussian Noise

Take random numbers from a normally-distributed/Gaussian distribution. Multiply by a "sigma". The larger the sigma, the more the noise looks like static - the more accentuated it is.

Note the mean of the noise is zero, so if you display the noise, you have to decide what the min and max is, e.g. are you plotting -1 black to 1 white, -20 black to 20 white? etc. 


