# Why Corners?

"Flat" areas look the same if you move them around.

"Edge" looks the same if you move along the edge.

Corner changes whichever way you move.

# Harris Corners

## Error Function

Given a ∆x and ∆y, and an x and a y, we can compute the difference between the point and the point shifted by that delta, as `(I(x + ∆x, y + ∆y) - I(x, y))²`. Let's call this `∆I²(x, y, ∆x, ∆y)`.

We can define an error function, E(w, ∆x, ∆y), which is the sum of all the differences across all x and y coordinates, given some window function `w(x, y)` which varies per coordinate. Thus:

    E(w, ∆x, ∆y) = sum of all x, y of (w(x, y) * ∆I²(x, y, ∆x, ∆y))

The window can be a square window, but probably you want a 2-dimensional Gaussian, of course. This is slower but more accurate.

Illustration:

![image](https://cloud.githubusercontent.com/assets/43113/17003331/4d069642-4e84-11e6-83ef-f4c41486ba7b.png)

