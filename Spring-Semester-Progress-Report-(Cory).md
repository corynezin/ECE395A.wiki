### 01/21/2018

**Huffman Encoding as Method of Compression**

We are currently looking into using Huffman encoding to reduce the number of bits needed to represent the weights in the matrix multiply layers . The current hardware limitation is the number of BRAMs available (we have around 30% left after 1st and 2nd convolutional layer is implemented). We can use huffman encoding to give each 8-bit weight a variable length code such that we can reduce the number of BRAM used. We used matlab to convert current weights to fixed point numbers and test out different representation to achieve the optimal result. 

In huffman encoding, we are trading off between accuracy and overflow/underflow occurences. If we maximize the accuracy, the coding can overflow/underflow very easily, which is observed by the peaks at the ends of the spectrum. We found that the optimal result is Q(2.6) . 



### 02/02/2018

* Built the TensorFlow Graph Transform Tool from source in order to quantize weights and nodes in CNN graph to 8 bits.
* Ran a basic test to confirm that the quantized graph is capable of running.
* Command: bazel-bin/tensorflow/tools/graph_transforms/transform_graph --in_graph=../frozen_mc-99.pb --out_graph=quantized_mc-99.pb --inputs='Placeholder' --outputs='dense_3/BiasAdd' --transforms='
  add_default_attributes
  quantize_weights
  quantize_nodes  
  strip_unused_nodes'

* We successfully run a test with the quantized neural network (8 bits) and obtained the following curve:

![NN Picture](https://github.com/corynezin/ECE395A/blob/ac09d99c814c1c7443f1e81897cce7387267e908/images/quantized_performance.png)

It shows that MAIA and O'Shea's model obtain a similar performance. And it retains satisfactory performance in a quantized setting

* We also quantified the amount of memory we saved with the new model
![Weights Picture](https://github.com/corynezin/ECE395A/blob/11c5906e3d04ea43594fbdf165f435dc52510460/images/shrinked_utilization.png)

* Note that the y-axis of the graph is in log scale
* We saved a total of 89% with the new model, details are as follow:

|Layer|MAIA|O'Shea|% saved|
|:---:|:---:|:---:|:---:|
|Conv1|512|2048|75%|
|Conv2|8192|131072|94%|
|FC1|22592|180352|87%|
|FC2|2080|8256|74%|
|FC3|330|2080|84%|
|FC4|0|330|100%|
|Total|33707|324138|89%|


### 02/22/2018

**Slope-Bias Loader**
Multiplication in the Slope-Bias format is complicated and about four times as expensive as regular multiplication.  As a result, we decided to use slope-bias only as a "compression" method.  That is, all neural net coefficients are stored in implicit slope-bias 8 bit format, but upon being loaded, are converted to a 32 bit Qn.m(6.26) format.  Let's go through a simple example:

Suppose we want to store number with slope 0.01948 and bias 7.  This gives a range of 4.50656 to 9.47396.  If we want to store the real value 5.4923, the closest representable number is 5.50004 which is represented with an integer of -77 = 10110011_2 (you can confirm -77 * 0.01948 + 7 = 5.50005).  We can approximately represent the slope as 1276 * 2^-16 = 0.00195.  Our loader converts with just integer multiplications, adds and bit shifts:

tmp = (1276 * -77) = -98252

tmp = tmp*2^10 + 7 << 26

tmp = 128 * -77 ( = -98252_10 = 11111111111111101000000000110100_2 )

tmp = tmp << (26-16) + 7 ( = -1.49920654297 + 7 = 5.50079 = 11111010000000001101000000000000_6.26 )

### 02/25/2018

The slope bias loader has been implemented and verified for a small test case - performing the calculation shown above.  Currently the implementation uses a DSP slice to carry out multiplication, however this could easily be replaced by a multiplierless multiplier given that the slope adjustment factor never changes, and there are relatively few of them.  The slope bias loader was integrated into the second convolutional and implementation was run giving another resource utilization count.  LUT usage increased due to the increased memory requirements resulting from increasing bit widths.

### 03/06/2018
Created poster showcasing our project.
![Second MAIA Poster](https://github.com/corynezin/ECE395A/blob/master/images/page01.jpg)


### 03/20/2018
* Designed and implemented parallel first fully connected layer.
* Combined all neural network components and successfully ran synthesis and implementation showing an acceptable amount of resource usage.
* Implemented second and third fully connected layer, added nonlinearities in between stages.
* Implemented classification layer which gives argument maximum of the output of the last fully connected layer

### 04/10/2018
* Implemented slope-bias loaders which use no DSP slices for loading 8-bit coefficients as 32 bit values.
* Implemented slope-bias loaders using DSP slices for loading 16-bit coefficients as 32 bit values.
* Ran unit test on first convolution stage, fixed several timing bugs.
* Ran unit test on second convolution stage, fixed bugs where values would continue to accumulate after completion
* Ran unit test on all fully connected layers and argument maximum layer.  Output confirmed correct for one test case

### 04/17/2018
* Experimented with different methods of quantization for coefficients, used weights not subject to any overflow.
* Implemented reset logic for all layers.
* Performed a system test including all layers with new weights and reset logic.
* Implemented fixes which allow for reset logic in every layer.
* Tested fixes and confirmed neural net functionality for two consecutive real samples


### 05/02/2018
* Performed a post-implementation functional simulation - everything is completely different!  Oh no!!!
* Debugged differences between behavioral and post-implementation simulations using best practices found online - very difficult and extremely time intensive
* Eventually obtained same results by fixing timing issues in almost every component, plus reset logic.