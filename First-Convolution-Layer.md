This page documents the implementation of the first stage of MAIA (convolution + relu + maxpool). On a high level, the first stage works as follow:

1. Inputs 128 IQ samples to FIFO
2. Perform convolution on the IQ samples and extract 121 samples from it (no padding)
3. Change weights
4. Repeat steps 2-3 127 times. 
5. For each output sample, run it through ReLU and MaxPool

## Module Hierarchy 

![Entity Hierarchy of conv_relu_maxpool](https://github.com/corynezin/ECE395A/blob/master/images/conv_relu_maxpool_hierarchy.png)

## Schematics

![Schematic Representation of convolution](https://github.com/corynezin/ECE395A/blob/master/images/conv_implementation.png)

![Schematic Representation of convolution with FIFO](https://github.com/corynezin/ECE395A/blob/master/images/conv_layer_implementation.png)

![Schematic Reprsentation of convolution and maxpool](https://github.com/corynezin/ECE395A/blob/master/images/conv_relu_maxpool_implementation.png)

## FIR Compiler specifications

The following screenshot shows a summary of our convolution implementation.

Since the convolution does not use any padding, we need to ignore the first seven outputs of the FIR filter.  

## FIFO details

The FIFO is implemented with size 128. Although the FIFO already has a full pin, since there is a read latency on the FIFO, at each reading, 1 element is popped from the FIFO before it's pushed to the back of the FIFO again. As a result, we need to use the threshold pin of the FIFO to monitor when then FIFO is full during the processing stage. Whichever full pin we use will depend on whether we are in the initialization stage or not.

FIFO read is enabled when the FIFO is full (during initialization) or almost full (during processing).

FIFO write is enabled when the FIFO is not full (during initialization) or is one step behind read enabled (during process). This is to compensate for the fact that there is one cycle lost to read latency. 

## Weight Changing Mechanism

Since there are 128 sets of 8-tap filters, it is unfeasible to place all of them on the FPGA at the same time. As a result, we only use 2 filters (one for In Phase, one for Quadrature) and change the weights as we finish processing the 128 data points in the IQ FIFO. After weight change, we load in the same 128 data points again. The FIFO, hence, practically works as 
a circular FIFO. 

We only change weights when we have gone through all 128 data points in the FIFO. To implement this, we have a counter (variable name : i) that counts from 0 to 127. When the counter reaches 127 and data is valid, we increment the weights counter (variable name : j). Note that we cannot perform the increment during initialization because during initialization the FIFO is not full yet. 

## Reset mechanism

At reset, the FIFO is reset and all counters are set to zero again. During initialization, the FIFO will need to be filled up again before the data points can be passed into the FIR filter. 

## Resource Usage
|Resource|Used|Available|Utilization (%)|
|--------|----|---------|---------------|
|LUT|999|53200|1.88|
|LUTRAM|30|17400|0.17|
|FF|809|106400|0.76|
|BRAM|1|140|0.71|
|DSP|16|220|7.27|

