# Why Corners?

"Flat" areas look the same if you move them around.

"Edge" looks the same if you move along the edge.

Corner changes whichever way you move.

# Harris Corners - Build-up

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

## Taylor Expansions

We want the second-order Taylor expansion - a quadratic approximation for small ∆x and ∆ys.

### One-Dimensional 
The second-order taylor expansion says that, the value of F at a ∂x is about equal to `F(0) + F'(0)*∂x + F''(0)*∂x / 2`.

Now just need its first and second derivatives. 

### Two-Dimensional

A bit uglier:

![image](https://cloud.githubusercontent.com/assets/43113/17003527/3a630bbe-4e85-11e6-94e9-6042be7239f5.png)

Basically it's doing the partial derivatives and representing the sums and multiplications via matrices.

## Stepping Through the Expansion

### Derivatives

To calculate the derivative in the ∆x direction, this translates to the *image gradient*, which we can write I_x(x + ∆x, y + ∆y). 

For the second derivatives, you get I_xx, but also the cross-derivatives I_xy and I_yx. 

### Cancelling Out the Zero Terms

The expansion is **greatly simplified** because ∆x and ∆y are actually 0, 0, since the Taylor expansion is using E(0, 0), E'(0, 0), etc., in all its terms.

Then we get some terms cancelling out to zero. So, we get:

                   1          [E∆x∆x(0, 0)     E∆x∆y(0, 0)] [∆x]
    E(∆x, ∆y) ~=~ --- [∆x ∆y] [                           ] [  ]
                   2          [E∆x∆y(0, 0)     E∆y∆y(0, 0)] [∆y]

Where:

    E∆x∆x(0, 0) = sum(x, y) [2 * w(x, y) * I²x(x, y)]
    E∆y∆y(0, 0) = sum(x, y) [2 * w(x, y) * I²y(x, y)]
    E∆x∆y(0, 0) = sum(x, y) [2 * w(x, y) * Ix(x, y) * Iy(x, y)]

Simple!

All we end up having are the first derivatives with respect to x and y. All the second derivatives cancel out.

### As a Matrix

The `1/2` term and the `2` terms in all the sums cancel out.

We can also factor out the `w(x, y)` from all the sums. We can write it out like this:

                                [∆x]
    E(∆x, ∆y) ~=~ [∆x ∆y] * M * [  ]
                                [∆y]

Where M is<a name="m-formula">:

                            [ I²x     IxIy]
    M = sum(x, y) w(x, y) * [             ]
                            [IxIy     I²y ]

## Interpreting This Matrix

### As an Outer Product of the Gradient Vectors

Let `∇I` be the gradient vector `[Ix Iy]`. 

The above inner matrix there in `M` is actually just ∇I(∇I)^T! That is, it's an **outer product**.

So the full re-writing in terms of this is:

    M = sum(x, y) (w(x, y) * ∇I * (∇I)^T)

The outer product component itself is a **rank 1 matrix**. This means the matrix only gives us one dimension of interesting things. 

Thus in order for this to be well-behaved - to actually get a "nice" `M`, that is a strong rank 2 `M` - we'll need to sum a lot of linearly independent outer products. In other words, gradients in different directions - or, a corner!

### As an Ellipse

The graph of this **approximation** of E(∆x, ∆y) is a quadratic form (z axis is the value of E):

![image](https://cloud.githubusercontent.com/assets/43113/17004353/702cb034-4e89-11e6-886f-6aa5779edf0f.png)

If you take each horizontal slice of this form (i.e. those places where the function has the same value), you get an ellipse! And indeed, if you write out the equation, you will see it is the equation of an ellipse in ∆x, ∆y space!

![image](https://cloud.githubusercontent.com/assets/43113/17004387/8a57a748-4e89-11e6-9f39-4ea75bab72b8.png)

### Matrix of the Error on Aligned Axes

The matrix, again, is:

                            [ I²x(x, y)             Ix(x, y) * Iy(x, y) ]
    M = sum(x, y) w(x, y) * [                                           ]
                            [ Ix(x, y) * Iy(x, y)   I²y(x, y)           ]

Let's take the case where every gradient is either fully horizontal, or fully vertical, but not both. The Ix * Iy term will always be zero, since one or the other will be zero. However, all the horizontal gradients and all the vertical gradients will accumulate. 

Thus M, **in the case of this only horizontal or vertical gradient**, will look like this:

        [ λx  0  ]
    M = [        ]
        [ 0   λy ]

What if λx is small? It means there aren't a lot of horizontal gradients. What if λy is small? It means there aren't a lot of vertical gradients. 

So, to find **a good corner**, you want both λx and λy to be large!

### Diagonalization

We can apply a rotation `R`, and then unrotate it at the end, to write each matrix M like this:

              [ λx  0  ]
    M = R-1 * [        ] * R
              [ 0   λy ]

(**NOTE: not sure why the gradients can always be aligned like this.**)

Thus `R` gives us the angle of the ellipse, and the axis lengths of the ellipse are given by λx and λy.

If the ellipse is narrow, it means **fast change** - don't need a lot of change in that direction to get a different E. If it's wide, it means it is slow change.

If it never changes, it is infinitely wide!

### Eigenvalues

The nice thing is - the above is exactly **the eigenvalues of M**! Which, we know how to compute. We don't care about the rotation to determine cornerness, any rotation will do.

Thus we can interpret the eigenvalues like so:

![image](https://cloud.githubusercontent.com/assets/43113/17005015/bdcafc94-4e8c-11e6-9b45-2e5e7e29c33d.png)

* If both are small, it is flat. 
* If one is large and the other is small, that's an edge.
* If both are large, then we have a corner!

## Harris Corner Response Function

You don't even need the eigenvalues!

Harris & Stephens came up with this response function:

    R = λx * λy - alpha (λx + λy)²
 
`alpha` is empirically determined, and ranges from 0.04 to 0.06 .

Basically, if the product of the eigenvalues - that ellipse axis length as described above which determines how much the gradient changes in each direction - is somewhat larger than the sum squared, it means they are both large values and thus it's a good corner. But if it's about the same or smaller, it means one axis dominates and it's not a good corner:

![image](https://cloud.githubusercontent.com/assets/43113/17005187/b2a0935a-4e8d-11e6-97b3-6c7e37065b35.png)

Now, remember that:

* The **determinant** `det(M)` of a 2x2 matrix [a b | c d] is a*d - b*c. In the case of the diagonal matrix above, it's just λx * λy. Further, [**the determinant of a matrix is equal to the product of its eigenvalues**](http://math.stackexchange.com/questions/507641/show-that-the-determinant-of-a-is-equal-to-the-product-of-its-eigenvalues)!
* The **trace** `trace(M)` of a 2x2 matrix is the sum of the main diagonal, which in this case is λx + λy. Further, [**the trace of a matrix is equal to the sum of its eigenvalues**](http://math.stackexchange.com/questions/546155/proof-that-the-trace-of-a-matrix-is-the-sum-of-its-eigenvalues)!

So the above can be re-written as<a name="r-formula">:

    R = det(M) - alpha * trace(M)² 

Thus you don't even need to compute the eigenvalues!

# Harris Corners - Algorithm!

* Compute Ix, Iy at each pixel - here we use the **Gaussian derivative**.
* Compute [M](#m-formula) in a 2D Gaussian window around each pixel.
* Compute [R](#r-formula) as above.
* Threshold R
* Find the local maxima of R. These are your corners!
    * Use nonmaximum suppression. That is, if there's a very high value, but an even higher
one next to it, you only use the one next to it - discard the nonmaximum ones.

# Properties of Harris Corners

## Rotation Invariant

The Harris value wouldn't change at all. The ellipse (as above) would rotate, but the shape of it wouldn't change.

## Intensity Invariant

The Harris value is only from derivatives, which aren't affected by additions and constant multiplication (just everything is shifted by the same amount). So, mostly invariant to additive and multiplicative changes. 

May have to mess with your threshold a bit:

![image](https://cloud.githubusercontent.com/assets/43113/17117850/fe7ed096-5272-11e6-8287-3ebcd7368d74.png)

## **Not** Scale Invariant!

The same window on a different scale, just gives different results:

![image](https://cloud.githubusercontent.com/assets/43113/17117862/0e91b156-5273-11e6-9289-b4fbbb0b3a2c.png)




