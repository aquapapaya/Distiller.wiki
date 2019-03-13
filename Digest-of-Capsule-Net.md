## Drawback of CNN
You can think of a CNN like this:
`if (2 eyes && 1 nose && 1 mouth) {
  It's a face!
}`
CNN is easily fooled by images with features in the wrong place because the spatial relationship information of all these features is lost.

CNN is also easily confused when viewing an image in a different orientation. One way to combat this is with excessive training of all possible angles.

CNN can be susceptible to white box adversarial attack (embedding a secret pattern into an object to make it look like something else).

## Advantage of Capsule Network
Capsule Networks takes full advantage of spatial relationship:
`if (2 adjacent eyes && nose under eyes && mouth under nose) {
  It's a face!
}`

Capsule Networks show the ability to recognize the objects even from different points of view.

## Architecture of Capsule Network
### Convolution
The goal is to extract some extremely basic features from the input image, like edges.
![](https://cdn-images-1.medium.com/max/1200/1*n41sCJbM5iCq2kRCDGnt7A.png)
You might notice that they have a larger difference if the point is an edge:
* 255 - 114 = 141
* 114 - 153 = -39
* 153 - 153 = 0
* 255 - 255 = 0

We went through each pixel in the image and replaced its value with the value of the difference. The resulting image should become all black except for the edges.

A convolution is essentially doing the same thing, but it takes advantage of matrix math.

A convolution is done by lining up a small “window.” We then slide the window across all the pixels in the image, multiplying each pixel by a set of weights and then adding up all the values that are in that window.

This window is a matrix of weights, called a **kernel**.

For the example of 141: (w1 * 255) + (w2 * 255) + (w3 * 114) = 141, we can use kernel = [1  0 -1] to get it.

Note that, kernels are generally square — so we can pad it with more zeros to look like this:
[
  [0  0  0]
  [1  0 -1]
  [0  0  0]
]

After doing a convolution with the kernel, we get:
![](https://cdn-images-1.medium.com/max/1200/1*A44IfEqTIDxO1AS-T8tYLg.png)

We use many and large kernels to consider edges of other angles or edges that are blurred.

Luckily, we don’t have to hand-pick this collection of kernels. That is what **training** does. The kernels all start off empty (or in a random state).

In our CapsNet implementation, we use 256 kernels (each size is 9 * 9), and the stride is 1. Because the size of input (MNIST) is 28 * 28 * 1, the size of output is 20 * 20 * 256. Note that, 20 = (28 - 9) + 1; 256 is #kernel.
### ReLU (formally known as Rectified Linear Unit)
An activation function adding a non-linearity. In code: `x = max(0, x)`

We apply this function to all of the outputs of our convolutions.
### PrimaryCaps