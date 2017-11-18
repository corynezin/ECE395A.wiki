## FIR Compiler specifications

The following screenshot shows a summary of our convolution implementation.

Since the convolution does not use any padding, we need to ignore the first seven outputs of the FIR filter.  

## FIFO details

The FIFO is implemented with size 128. Although the FIFO already has a full pin, since there is a read latency on the FIFO, at each reading, 1 element is popped from the FIFO before it's pushed to the back of the FIFO again. As a result, we need to use the threshold pin of the FIFO to monitor when then FIFO is full during the processing stage. 

## Weight Changing Mechanism

Since there are 128 sets of 8-tap filters, it is unfeasible to place all of them on the FPGA at the same time. As a result, we only use 2 filters (one for In Phase, one for Quadrature) and change the weights as we finish processing the 128 data points in the IQ FIFO. After weight change, we load in the same 128 data points again. The FIFO, hence, practically works as 
a circular FIFO. 

We only change weights when we have gone through all 128 data points in the FIFO. To implement this, we have a counter (variable name : i) that counts from 0 to 127. When the counter reaches 127 and data is valid, we increment the weights counter (variable name : j). Note that we cannot perform the increment during initialization because during initialization the FIFO is not full yet. 

## Reset mechanism

At reset, the FIFO is reset and all counters are set to zero again. During initialization, the FIFO will need to be filled up again before the data points can be passed into the FIR filter. 