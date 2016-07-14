
## Noise

Noise is just another function you add to your image function to get a new function.

### Types of Noise

* **Salt and Pepper Noise** - random black & white pixels
* **Impulse Noise** - random white pixels
* **Gaussian Noise** - intensity variations according to a normal distribution. This is the **most common type of noise**.

### Gaussian Noise

Take random numbers from a normally-distributed/Gaussian distribution. Multiply by a "sigma". The larger the sigma, the more the noise looks like static - the more accentuated it is.

Note the mean of the noise is zero, so if you display the noise, you have to decide what the min and max is, e.g. are you plotting -1 black to 1 white, -20 black to 20 white? etc. 
