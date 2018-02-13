## Images & Tensor Representation
We have a shape based approach. 

Usually image has pixels, then colors, edge and corners. We start with pixels. Lets say there is a image with pixel of 10x10 ie. 10 rows and 10 columns and the image representation in each pixel is RGB. This is represented as (10,10,3). Here RGB is called as channels. It can be 1, 3 or 4 depending on type used.

Now lets say we want to process about 20 images with above configuration. In that case we will run with a shape of (20,10,10,3) where 20 represents # of images, then pixel widthx height and then the RGB details in each of the pixels.

It is important that the size of images i.e. 10, 10, 3 is consistent for a group when we do the above. We cant have a mix of shapes in the tensor.

We will use the image class in the tensor flow for all image operations which is accessed using following command.
```
import tensorflow as tf
tf.image.*
```

## Train coordinator
Lets review example given below. 
Coordinator helps in processing  and coordinating multiple threads. A single coordinator will wait until all threads are done and returned. E.g. I load all images from tensor flows WholeFileReader and then call coordinator to ensure these are loaded in one go.

```
coord = tf.train.Coordinator()
thread = tf.train.start_queue_runners(sess=sess, coord = coord)
```
## QueueRunner
Queuerunner is used then to spawn multiple threads to process tasks in parallel. The above queuerunner command will run with multithreaded and used with coordinators.

We can use the expand_dims command as below to expand and add additional dimensions. Here 0 suggests the first index need to be added.
```
tf.expand_dims(listarray,0)
```

## Coordinator
Coordinator can be used to send a command to queue_runner to stop and coordinate so that all threads are done working and return.

```
coord.request_stop()
coord.join(thread)
```
## Summary writer
Using summary filewriter we can write the output into a session graph type and then output the same to a file.
We use session run command as follows on tensor flow image function.
```
outputstring = sess.run(tf.summary.image("imagename0",image_tensor)

```
## Stack
We use tensorflow stack to convert a tensor of shape of R into R+1. E.g. if you have 3D tensor, adding this call makes it 4D tensor output.
```
4doutput = tf.stack(list_of_3dinput)
```

##Flip & Crop
Filp_up_down basically inverts the image while crop provides ability to crop based on the central_fraction passed.
```
img1 = tf.image.flip_up_down(img)
img1 = tf.image.central_crop(img, central_fraction=0.75)

```
In the above it takes 75% of central fraction and crops it. The output pixels will also proportionally change.

##  CNN
Convolution neural network is one of the programming techniques used for machine learning based image processing.



