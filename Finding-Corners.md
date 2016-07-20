# Why Corners?

"Flat" areas look the same if you move them around.

"Edge" looks the same if you move along the edge.

Corner changes whichever way you move.

# Harris Corners

## Error Function

Given a ∆x and ∆y, and an x and a y, we can compute the difference between the point and the point shifted by that delta, as `(I(x + ∆x, y + ∆y) - I(x, y))²`. Let's call this `∆I²(x, y, ∆x, ∆y)`.

We can define an error function, E(∆x, ∆y), which is the sum of all the differences across all x and y coordinates, given some window /weightfunction `w(x, y)` which varies per coordinate. Thus:

    E(∆x, ∆y) = sum of all x, y of (w(x, y) * ∆I²(x, y, ∆x, ∆y))

The window can be a square window, but probably you want a 2-dimensional Gaussian, of course. This is slower but more accurate.

NOTE: `w` acts as a constant for this `E` function.

### Illustration

![image](https://cloud.githubusercontent.com/assets/43113/17003350/740cbb4a-4e84-11e6-9d71-f260c75f385c.png)

## Small Shifts

We want small shifts, where ∆x and ∆y are near 0, 0 - even sub-pixel values.

We're looking for a small ∆x and ∆y leading to a large change in any direction.

### Taylor Expansions

We want the second-order Taylor expansion - a quadratic approximation for small ∆x and ∆ys.

#### One-Dimensional 
The second-order taylor expansion says that, the value of F at a ∂x is about equal to `F(0) + F'(0)*∂x + F''(0)*∂x / 2`.

Now just need its first and second derivatives. 

#### Two-Dimensional

A bit uglier:

![image](https://cloud.githubusercontent.com/assets/43113/17003527/3a630bbe-4e85-11e6-94e9-6042be7239f5.png)

Basically it's doing the partial derivatives and representing the sums and multiplications via matrices.

### Stepping Through the Expansion

#### Derivatives

To calculate the derivative in the ∆x direction, this translates to the *image gradient*, which we can write I_x(x + ∆x, y + ∆y). 

For the second derivatives, you get I_xx, but also the cross-derivatives I_xy and I_yx. 

#### Cancelling Out the Zero Terms

The expansion is **greatly simplified** because ∆x and ∆y are actually 0, 0, since the Taylor expansion is using E(0, 0), E'(0, 0), etc., in all its terms.

Then we get some terms cancelling out to zero. So, we get:

                   1        [Euu(0, 0)     Euv(0, 0)] [u]
    E(∆x, ∆y) ~=~ --- [u v] [                       ] [ ]
                   2        [Euv(0, 0)     Evv(0, 0)] [v]

Where:

    Euu(0, 0) = sum(x, y) [2 * w(x, y) * Ix²(x, y)]
    Evv(0, 0) = sum(x, y) [2 * w(x, y) * Iy²(x, y)]
    Euv(0, 0) = sum(x, y) [2 * w(x, y) * Ix(x, y) * Iy(x, y)]

Simple!

All we end up having are the first derivatives with respect to x and y. All the second derivatives cancel out.

#### As a Matrix

The `1/2` term and the `2` terms in all the sums cancel out.

We can also factor out the `w(x, y)` from all the sums. We can write it out like this:

                              [u]
    E(∆x, ∆y) ~=~ [u v] * M * [ ]
                              [v]

Where:

                            [ I²x     IxIy]
    M = sum(x, y) w(x, y) * [             ]
                            [IxIy     I²y ]

#### As an Outer Product of the Gradient Vectors

Consider ∇I to be the gradient vector `[Ix Iy]`. 

The above inner matrix there in `M` is actually just ∇I(∇I)^T! That is, it's an **outer product**.

So the full re-writing in terms of this is:

    M = sum(x, y) (w(x, y) * ∇I * (∇I)^T)

The outer product component itself is a **rank 1 matrix**. This means the matrix only gives us one dimension of interesting things. 

Thus in order for this to be well-behaved - to actually get a "nice" `M`, that is a strong rank 2 `M` - we'll need to sum a lot of linearly independent outer products. In other words, gradients in different directions - or, a corner!

#### As an Ellipse

The graph of this **approximation** of E(∆x, ∆y) is a quadratic form:

![image](https://cloud.githubusercontent.com/assets/43113/17004353/702cb034-4e89-11e6-886f-6aa5779edf0f.png)

If you take each horizontal slice of this form, you get an ellipse! And indeed, if you write out the equation, you will see it is the equation of an ellipse in ∆x, ∆y space!

![image](https://cloud.githubusercontent.com/assets/43113/17004387/8a57a748-4e89-11e6-9f39-4ea75bab72b8.png)
