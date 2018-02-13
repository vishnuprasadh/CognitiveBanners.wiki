# CNN
Convolution neural network is one of the programming techniques used for machine learning based image processing.

## How we represent in tensor ?
We have a shape based approach. 

Usually image has pixels, then colors, edge and corners. We start with pixels. Lets say there is a image with pixel of 10x10 ie. 10 rows and 10 columns and the image representation in each pixel is RGB. This is represented as (10,10,3).

Now lets say we want to process about 20 images with above configuration. In that case we will run with a shape of (20,10,10,3) where 20 represents # of images, then pixel widthx height and then the RGB details in each of the pixels.

