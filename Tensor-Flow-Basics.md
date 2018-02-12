# Basics
Tensor flow is a computational framework used for processing of mathematical functions. Key to note its based on Directed Acyclic Graphs.
It is important to note its distributed in terms of execution.

Tensor flow has tensor board and tensorflow serving. Tensor board is to view the graph of computations while Tensorflow serving is  model for deployment.

# Tensor
A tensor is basically a edge in a network. A network usually has a node and edge. Node is computations in concept and edge is the data items. These edge keeps connecting and changing at every computation and this edge represents the tensor. 

## Rank and Shape
A tensor has a data type and a shape. 
Examples below:
Rank 0 - this has only magnitude
```
inputX = tf.variable("20",tf.int32)

```
Rank 1 - this basically is a vector i.e. magnitude and direction
```
inputXY = tf.variable(["20","10"],tf.int32)

```
Rank2 - this is actually a matrix i.e. table of values. We can imagine this as having atleast one row and one column.
```
inputZ = tf.variable([[1,2],[3,4]],tf.int32])
```
Rank 3 or above - this is more than two dimensions. There are variety of examples for this like when we do some vector analysis for health of an individual who is 35 years, smoking for 10 years with weight of 90Kg avg and height of 180cms with male and female in the mix, you may end up with 3 rank. 
A simple example is given below of Rank3 and Rank4.
```
inputD1 = tf.zeros([1,2,3])
inputD2 = tf.zeros([1,2,3,4])

```

## Placeholder and Variables
Lets say you have equation of y1 = a1 + b1* X1, y2 = a2 + b2 * X2, y3 = a3 + b3 * x3, y4 = a4 + b4x4
If I say, weight has a direct relation to life expectancy. We say outcome lifeexpectancy is Y and X being weight.
Then the variables or parameters are a and b. 
X & Y will be inputs or placeholders used. We continue to tune a and b to ensure we have the least error when we predict a Y for a given X.
Hence this a and b will define the outcomes while x & y are inputs or placeholders.
Variable will keep changing during training and final values are used for prediction like in above case of a and b.

```
weight = tf.placeholder(tf.int32, shape=[3],name='weight')
sumweight = tf.reduce_sum(weight,name="sumweight")
with tf.Session() as sess:
    print(sess.run(sumweight,feed_dict={weight:[85,90,76]}))
```
You can see feed_dict is used to pass values or placeholder values for weight.

Note that we can use global initializer and variable initializer. Difference is in global initializer, all variables have been initialized while in case of variable initalizer we can selectively initalize a variable.

```
#global init
initglobal = tf.global_variables_initalizer()

#initalize a variable "a"
initvariable = tf.variables_initializer([a])

# session init is called
with tf.session as sess:
     sess.init(initglobal)

```


## Constants
Constant are immutable values which you cant change like in any other programs.
 


# Neuron and Tensors ?
If you understand neurons, the abstraction of neuron and neural network represents very closely a tensor flow network.
