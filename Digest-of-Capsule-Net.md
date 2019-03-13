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

We went through each pixel in the image and replaced its value with the value of the difference.