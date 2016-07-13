# Averaging

## Assumptions

When does it make sense to average in order to smooth out noise? Assumptions:

* Images are smooth/continuous in general. That is, true value of a pixel is similar to true value of nearby pixels.
* The noise is independently distributed. So averaging out will get you the mean, which is assumed to be zero
* Mean of the noise is zero. See above

# Weighted Moving Average

Treat pixels that are further away as less important.

* Uniform:

    ![image](https://cloud.githubusercontent.com/assets/43113/16821941/2369b556-490e-11e6-82a8-5b9bba9e9263.png)

* Non-uniform:

    ![image](https://cloud.githubusercontent.com/assets/43113/16821937/1e83f628-490e-11e6-9670-75f12e7d3122.png)

Non-uniform is smoother.
