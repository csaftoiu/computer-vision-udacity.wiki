# Images as Functions

An image can be thought of as an array of pixel values. Or, you can think of it as a function, `I(x, y)`, which gives the intensity (aka pixel value) at that point. You can plot this function. They are equivalent:

![image](https://cloud.githubusercontent.com/assets/43113/16788753/642fce7a-485c-11e6-8df3-5201b02d78ed.png) ![image](https://cloud.githubusercontent.com/assets/43113/16788755/6b88e378-485c-11e6-9ce4-0c3708b5e99e.png)

This is a 2-dimensional function, of course. Now you can smooth the function and, go from that smoothing, back to the image. These are exactly equivalent:

![image](https://cloud.githubusercontent.com/assets/43113/16788767/85267e94-485c-11e6-9dd1-e5d676682b37.png) ![image](https://cloud.githubusercontent.com/assets/43113/16788768/8837b2d8-485c-11e6-9275-89ac17ecba35.png)
