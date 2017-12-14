### 09/05/2017 - 09/11/2017

* Started writing project proposal
* Read papers including:
  * [Efficient Processing of Deep Neural Networks: A Tutorial and Survey](https://arxiv.org/abs/1703.09039v2)
  * [A Holistic Approach for Optimizing DSP Block Utilization of a CNN implementation on FPGA](https://arxiv.org/abs/1703.09779v1) 
  * [LipNet: End-to-End Sentence-level Lipreading](https://arxiv.org/abs/1611.01599v2)
* Decided to use MNIST as our baseline
* Formulated a plan to start exploring implementations of different NN components of FPGA
* Made a simple MLP and plan to use it as a gateway to explore implementing different components of NN


### 09/12/2017 - 09/18/2017

* Finished code to transform weights in neural net to binary file of a specific file structure (Note : need to draw up the file format somewhere)
* Implemented naive matrix multiplication in VHDL
* Successfully put a bitstream of basic logic on Zedboard 


### 09/19/2017 - 09/25/2017

* Read documentation for [Xilinx Multiply Adder IP](https://www.xilinx.com/support/documentation/ip_documentation/xbip_multadd/v3_0/pg192-multadd.pdf), [Xilinx DSP Slice](https://www.xilinx.com/support/documentation/user_guides/ug479_7Series_DSP48E1.pdf)
* Read and walk through interesting Vivado Tutorial website, including:
* [Creating a Base System for Zynq in Vivado](http://www.fpgadeveloper.com/2014/07/creating-a-base-system-for-the-zynq-in-vivado.html)
* [Using the AXI DMA in Vivado](http://www.fpgadeveloper.com/2014/08/using-the-axi-dma-in-vivado.html)

### 09/26/2017 - 10/02/2017

### 10/03/2017 - 10/09/2017

* Settled on using FPGAs to perform wireless modulation classification
* Sent budget to Risbud
* Found SDRs that we could use for FPGA
* Implemented BPSK transmitter with GNU radio ([Link to Tutorial](https://www.engineersgarage.com/contribution/implementation-bpsk-modulation-using-gnu-radio-and-ni-usrp-2920))
* [A Survey of Automatic Classification Techniques : Classical Approaches and New Trends](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.84.7139&rep=rep1&type=pdf)

### 10/10/2017 - 10/16/2017
* Implemented Inner Product

### 10/17/2017 - 10/23/2017
* Finished implementing SDR transmitter ([writeup](https://github.com/corynezin/ECE395A/wiki/GNU-Radio-Constellation))
* Interfaced with ROM and built in FIFO
* Implemented Inner Product with FIFO

### 10/24/2017 - 10/30/2017
* [Implementation of 2D Convolution on FPGA, GPU and CPU](http://cas.ee.ic.ac.uk/people/btc00/index_files/Convolution_filter.pdf)
* [An Introduction to Deep Learning on the Physical Layer](https://arxiv.org/pdf/1702.00832.pdf)
* Implemented ArgMax
* Implemented ReLu
* Implemented Neural net detailed in [paper](https://arxiv.org/pdf/1702.00832.pdf) and reached 50% accuracy

### 10/31/2017 - 11/7/2017
* https://github.com/dgschwend/zynqnet
* Implemented Max Pooling

### 11/8/2017 - 11/14/2017
* https://arxiv.org/pdf/1603.05279.pdf
* Implemented TDM filters
* Designed first iteration of entire pipeline
* Created poster presenting work

### 11/15/2017 - 11/21/2017
* Designed, implemented and verified the first convolution + relu + maxpool layers
* Verification by inputting exact values of taps into the filter and matching the output values with python 
* Cleaned github

### 11/22/2017 - 11/28/2017
* Get the ARM Core to interface with the peripherals of the FPGA [Tutorial Link](https://embeddedcentric.com/memory-mapped-io/)
* Redesigned stage 2 convolutional layer
* Designed stage 2 convolutional layer state machine
* Implemented the connection between stage 1 and stage 2 convolution

### 11/29/2017 - 12/5/2017
* Successfully interfaced between the ARM Core and the SDR Evaluation Kit, and the ARM Core and UART.
* Capture data with SDR and output the hex values to UART
* Integrating stage 2 convolution state machine with actual components, testing and debugging the integration
* Signal needs to be preprocessed so we can feed such information into the neural net. Relevant sources are found here:
[ADC Converter datasheet](http://www.analog.com/en/products/analog-to-digital-converters/ad7291.html#product-overview)

### 12/6/2017 - 12/12/2017
* Implemented and verified neural network in C on the FPGA
* Implemented and verified stage 2 convolution
* Synthesized and implemented stage1 and stage2 together, achieving up to 50% of our hardware implementation progress
* Capturing samples and using software to classify signals, but still in the process of debugging. During debugging, we found that we need to normalize the data. 

***
NN : Neural Network [Wikipedia](https://en.wikipedia.org/wiki/Artificial_neural_network)

MLP : Multi Layer Perceptron. A simple class of neural networks. [Wikipedia](https://en.wikipedia.org/wiki/Multilayer_perceptron) 

MNIST : Hand written Digit Dataset. Commonly used as benchmark for neural networks [Link](http://yann.lecun.com/exdb/mnist/)

