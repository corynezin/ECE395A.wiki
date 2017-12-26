### 09/05/2017 - 09/11/2017

* Started writing project proposal: We know that we want to do a project that involves neural networks and FPGAs, but we are not sure what specific applications we are going to do.
* Read papers including:
  * [Efficient Processing of Deep Neural Networks: A Tutorial and Survey](https://arxiv.org/abs/1703.09039v2)
     * In Part 6, it talked about co design between hardware and deep neural networks. They compared the effects of different types of quantization, and the energy consumption between different fixed point operations. 
     * Halving the precision of a neural net (from 9 bits to 4 bits) affected the accuracy of the neural network for less than 1 %
     * 8 bit fixed point addition consumes 3.3x less energy than 32 bit fixed point and 30x less energy than a 32 bit floating point 
     * 8 bit fixed point multiplication consumes 15.5x less energy than 32 bit fixed point and 18x less energy than 32 bit floating point. 
  * [LipNet: End-to-End Sentence-level Lipreading](https://arxiv.org/abs/1611.01599v2)
    * One possible application for our neural network, where we use neural nets to decode text by lip reading
    * Most existing work on lip reading does not employ deep learning
    * For the few papers that addresses lip reading with deep learning, they only perform word or phoneme classification
    * A specific architecture in lip reading is proposed in the paper, and word error rate and character error rate are used to measure the performance of the neural net. 

* Decided to use MNIST as our baseline
  * MNIST is a commonly used baseline dataset for neural networks and other image recognition tasks. 
  * 60k images of handwritten digits obtained from the US Postal Office. 
* Formulated a plan to start exploring implementations of different NN components of FPGA, including (1) Max Pooling, (2) Fully Connected Layers, (3) ReLU, (4) Convolution and (5) ArgMax.   
* Made a simple MLP and plan to use it as a gateway to explore implementing different components of NN
  * The MLP consist of a 1x768 input layer, a 100 unit fully-connected layer, and a 1x10 output layer


### 09/12/2017 - 09/18/2017

* Read Learning an End-to-End Physical Layer with Computational Graphs (Paper by Caleb)
  * Introduces a new approach to the autoencoder modem
  * Although previous approach has competitive results with Hamming code, a lot of computation was unnecessary, especially in the modulator
  * A look up table is used instead of fully connected layer
  * An architecture is laid out in the paper, which beats the Hamming code with a lower complexity
  * Looks at the Block Error Rate against noise level and evaluate whether the neural net or the Hamming code is closer to the Shannon Limit
* Successfully put a bitstream of basic logic on Zedboard 
  * We controlled the LEDs on the Zedboard with dip switches on the Zedboard
  * Simple logic equations are implemented in VHDL to use 8 dip switches to control 8 LEDs
  * The timing and I/O constraints are set to specify the clock we use and map then VHDL I/O pins to actual I/O pins on the Zedboard. 
  * The logic is then synthesized, implemented and generated as a bitstream
    * Synthesis: Turning register transfer level (RTL) code, such as VHDL or Verilog, to logic gates
    * Implementation: Combines synthesized logic gates with timing constraints and map the output to available resources.
    * Bitstream generation: Final output that is put on the FPGA fabric
* Implemented Naive Matrix Multiplication 
    * Single clock cycle, no adder tree
    * Hardware linear in number of coefficients
    * Verified on a small matrix (3 x 5)

### 09/19/2017 - 09/25/2017

* Read documentation for [Xilinx Multiply Adder IP](https://www.xilinx.com/support/documentation/ip_documentation/xbip_multadd/v3_0/pg192-multadd.pdf), [Xilinx DSP Slice](https://www.xilinx.com/support/documentation/user_guides/ug479_7Series_DSP48E1.pdf)
* Read and walk through interesting Vivado Tutorial website, including:
* [Creating a Base System for Zynq in Vivado](http://www.fpgadeveloper.com/2014/07/creating-a-base-system-for-the-zynq-in-vivado.html), [Using the AXI DMA in Vivado](http://www.fpgadeveloper.com/2014/08/using-the-axi-dma-in-vivado.html)
   * In order to interface with the ARM Core (aka Processing System, or PS) on the Zynq, we first need to connect the Zynq block to the FPGA fabric with the Block Design tool in Vivado
   * FPGA fabric and the PS communicates through the AXI DMA tool, which helps to map memory to and from the FPGA fabric 
   * Direct Memory Access (DMA): Inputs and outputs to the hardware are accessed directly to and from memory without going through the CPU. A common embedded system design.
   * DDR and Fixed IO are considered as external connections
   * Afterwards, we can export the hardware and launch the SDK, where IO to the FPGA fabric are memory mapped. 

### 09/26/2017 - 10/02/2017
* Read papers such as
  * [An Introduction to Deep Learning for the Physical Layer](https://arxiv.org/abs/1702.00832)
    * An overview of different research into using deep learning for network communicatinos
    * Autoencoder : The communication process is modeled as an autoencoder, where the transmitter and receiver learn the pattern of communication
    * Identifying wireless modulations : using simulated raw IQ data to train a neural network that can identify modulations
  * [A Survey of Automatic Classification Techniques : Classical Approaches and New Trends](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.84.7139&rep=rep1&type=pdf)
    * Automatic Modulation classification is mentioned in the previous paper, it is interesting to see what other methods have been used to classify modulations automatically
      * Likelihood based : Use a likelihood threshold to determine what class the raw IQ samples come from
      * Feature based : Generate statistical features from raw IQ samples, such as expected values, standard deviations etc., and use machine learning algorithms such as SVM to classify the raw IQ samples 

### 10/03/2017 - 10/09/2017
* Settled on using FPGAs to perform wireless modulation classification
  * We found a neural network algorithm([Paper](https://arxiv.org/abs/1702.00832)) and a dataset ([Link](https://www.deepsig.io/)) that would allow us to train and test a neural net for modulation classification
  * The neural net is relatively simple and small when compared to modern neural nets used for image/video recognition, but still large enough that it poses an interesting challenge to fit it all on an FPGA
  * FPGAs are often used for wireless applications, hence this is appropriate for the current project. 
* Found SDRs that we could use for FPGA ([Link](http://www.analog.com/en/design-center/evaluation-hardware-and-software/evaluation-boards-kits/eval-ad-fmcomms4-ebz.html))
  * [Link to User Guide](https://wiki.analog.com/resources/eval/user-guides/ad-fmcomms4-ebz)
* Implemented BPSK transmitter with GNU radio
   * GNU Radio is used to program USRP N200 software defined radios, which is what Cooper has in the labs
   * A random source block is used to generate 0s and 1s from a normal distribution. The output of this block is of type unsigned char
   * The unsigned char is converted to a float by a converter for further processing
   * We multiply the output by 2 and deduct 1 to generate random -1s and 1s, which is characteristic of the BPSK modulation scheme
   * We used a Frequency and Timing sink to verify the output and used a USRP sink to transmit the modulated signals at ISM band.

### 10/10/2017 - 10/16/2017
* Implemented Inner Product ([Writeup](https://github.com/corynezin/ECE395A/wiki/Inner-Product))

### 10/17/2017 - 10/23/2017
* Finished implementing SDR transmitter ([writeup](https://github.com/corynezin/ECE395A/wiki/GNU-Radio-Constellation))
* Interfaced with ROM and built in FIFO
* Implemented Inner Product with FIFO
  * Scalable implementation - constant hardware with respect to number of coefficients
  * Time inefficient, one clock cycle per coefficient
  * Verified results on a small test case

### 10/24/2017 - 10/30/2017
* Implemented ArgMax ([Source Code](https://github.com/corynezin/ECE395A/blob/master/vhdl/argmax/argmax.srcs/sources_1/new/argmax.vhd))
  * The ArgMax unit has 10 inputs and outputs the index which is the largest amongst the N inputs
  * Goes through all 10 inputs and tracks the largest number it finds to output as an output value
* Implemented ReLU ([Source Code](https://github.com/corynezin/ECE395A/blob/master/vhdl/relu/relu.srcs/sources_1/new/relu.vhd))
  * The ReLU unit is generic so that it can take in a bit vector of arbitrary size
  * It assumes that the number is in 2's complement
  * The ReLU unit takes the most significant bit of the input value as the address bit for the output
    * If the MSB is zero, the number is positive and outputs itself.
    * If the MSB is one, the number is negative and outputs zero
* Implemented Neural net detailed in [paper](https://arxiv.org/pdf/1702.00832.pdf) and reached 80% accuracy ([Source Code](https://github.com/corynezin/ECE395A/blob/master/tensorflow/amc_nn.py))
  * We used Tensorflow to build the neural net laid out in this [paper](https://arxiv.org/pdf/1703.09039v2.pdf)
  * There are a lot of details missing, such as the optimizer used, parameters of functions etc. 
  * We used one of the [earlier works](https://github.com/radioML/examples/blob/master/modulation_recognition/RML2016.10a_VTCNN2_example.ipynb) of the same author and implemented the following changes:
    * The objective function used to optimize the model is the Adam Optimizer with a learning rate of 0.01.
    * Each training sample is used 100 times during training.
    * Fully connected layers in the Caffe implementation do not use any bias terms. TensorFlow by default sets the bias term to be non-zero, which was fatal to training since the network does not converge if a bias term is present. Therefore we disabled the bias term.
    * The convolution is unpadded, i.e. the first convolution takes the first n samples from the input, instead of taking the first input and padding with zeros.
  
### 10/31/2017 - 11/7/2017
* Read [ZynqNet](https://github.com/dgschwend/zynqnet)
  * A Master's thesis where the author placed a neural net on the FPGA
  * Different from our implementation, they used the FPGA as an accelerator, meaning that the FPGA does not have a fully dedicated architecture of a specific architecture
* Implemented Max Pooling [Source Code](https://github.com/corynezin/ECE395A/blob/master/vhdl/maxpool/maxpool.srcs/sources_1/new/maxpool.vhd)
  * This unit takes an input and compares the current stored value with the input value and outputs the value that is larger. It then replaces the stored value with the input value
  * This operation will increase latency by one time cycle since the comparison is going to be redundant. For instance, we want to compare between first and second sample, third and fourth sample, but this operation is going to compare between first and second sample, second and third sample, third and fourth sample, so on and so forth

### 11/8/2017 - 11/14/2017
* Implemented Time Division Multiplexing (TDM) FIR filters
  * The FIR filter tool allows users to change the coefficients of the FIR filter. This allows the same filter to be used multiple times for multiple sets of coefficients. The coefficients are addressed by inputs. 
  * coe files are used to implement the FIR filters. It is a text file that has a specific file structure on how to place the weights. We used a python script to collect all the weights from the neural network model in Tensorflow and write to a coe file. 
  * The final 8-tap, 8-bit FIR filters have 11 cycles latency 
* Designed first iteration of entire pipeline
  * There are 10 layers in the entire pipeline, but there are a lot of repetitions of design patterns. We summarized the common design patterns into two main patterns : conv-relu-maxpool and fully-connected-relu
  * FIFOs are used to connect intermediate outputs in between stages. There are FIFO generators on vivado that allows us to make such FIFOs
  * In order to perform convolution, we need to "recycle" a large amount values in the FIFO. Hence, we realize that circular FIFOs are very useful. They are FIFOs that takes input from either (1) the output of the FIFO or (2) from external input. This will perform the sliding operation during convolution. 
* Created poster presenting work

### 11/15/2017 - 11/21/2017
* Designed, implemented and verified the first convolution + relu + maxpool layers ([Writeup](https://github.com/corynezin/ECE395A/wiki/First-Convolution-Layer))
  * Verification by inputting exact values of taps into the filter and matching the output values with python 
* Cleaned github

### 11/22/2017 - 11/28/2017
* Get the ARM Core to interface with the peripherals of the FPGA [Tutorial Link](https://embeddedcentric.com/memory-mapped-io/)
    * The ARM Core interfaced with LEDs and push buttons on the zedboard, allowing us to count from 0 - 255 at different speeds
* Redesigned stage 2 convolutional layer
    * We misunderstood a convolutional stage. At first, we thought that the second convolution only has a unique set of weights that every row of the previous stage multiplies to, however, it turns out that every row has its own set of weights, and we do not have enough FIR filters on the zedboard. 
    * We used MACs instead of zedboard, with the weights stored on ROM. 
* Designed stage 2 convolutional layer state machine
  * Since stage2 is very complicated, a centralized state machine can reduce the number logic gates per MAC and speed up development process by focusing solely on one file
  * The state machine has 6 states
    * state 0 : IDLE State
    * state 1 : INIT State, initialize State (x_fifo and h_fifo are being filled)
    * state 2 : DROP READ State. In this state, when a value is read from x_fifo, drop it and write a new value from big FIFO
    * state 3 : NORMAL READ State. In this state, when a value is read from the x_fifo write the same value back to the small FIFO
    * state 4 : OUTPUT WRITE State. In this State, the output of the MAC is written to o_fifo. The o_mux will depend on whether w_counter is 1 or not
    * state 5 : CHANGE WEIGHT State. In this state, when a value is read from the x_fifo the weight would not be written back to the h_fifo, instead it would come from RAM
    * state 6 : END state
* Implemented the connection between stage 1 and stage 2 convolution
  * This connection has 7680 elements. It is written during stafe 1 and read during stage 2
  * One difficulty in implementing this is that the time it takes to simulate is extremely long. Each simulation takes up to 10 minutes to simulate. To reduce the simulation time, we made sure that the connection works between stage 1 and the beginning of stage 2, and moved the development to another testbench where we can simulate a smaller connection. 

### 11/29/2017 - 12/5/2017
* Successfully interfaced between the ARM Core and the SDR Evaluation Kit, and the ARM Core and UART.
  * There are two libraries provided by analog devices to interface with the SDR evaluation kit
    * [Hardware](https://github.com/analogdevicesinc/hdl)
      * Make sure that the version of your Vivado is 2016.2 . If it is not, the scripts will not run
      * Clone the repository in https://github.com/analogdevicesinc/hdl . This will be the source files for programming the FPGA fabric.
      * Go into each library folder and run the tcl script. Note that the scripts will only run if Vivado is in that directory. Use cd to maneuver hardware support for the SDR
      * Extract two folders -- library and projects -- into your current folder for Vivado
      * Go into projects, copy the fmcomms2 folder to library through the folders. To run a script use tcl <script_name>
      * Every time you run the tcl script successfully, a new Vivado window should open up. You can look around, look at the resource utilization, but you don’t need to change anything in the newly opened window. 
      * Go into fmcomms2, run system_hw.tcl a new Vivado window should open up with TCL script running. After the tcl script finish running, a bitstream should be written and hardware should be exported 
    * [Software](https://github.com/analogdevicesinc/no-OS)
      * Click File > Launch SDK. Just click OK after each step and the SDK logo should appear and launch. 
      * Clone the repository in https://github.com/analogdevicesinc/no-OS . This will be the source files for programming the ARM core. 
      * Copy all the .c and .h files in ad9361/sw and ad9361/sw/platform_xilinx . Put it under the src folder
      * Connect two microUSB to USB onto the FPGA. One to PROG, the other to UART. The PROG pin should connect to the computer with Xilinx SDK opened, while the UART pin should connect to a computer with Tera Term on it 
      * Click Tools > Program FPGA to program the FPGA. The Blue Light should light up, indicating programming complete. 
      * NOTE: For this step, it is easier to do in Windows than in Linux
      * Right click on sdr_test project, click Run As > Launch on GDB (Hardware). 
      * API Documentation : https://wiki.analog.com/resources/eval/user-guides/ad-fmcomms2-ebz/software/no-os-functions 
  * The UART output is just a redirection of standard output from the image. I used Putty to receive output from the UART of zedboard. The settings include:
    * Connection : Serial
    * Baud rate : 115200
    * Flow control : Hardware
* Capture data with SDR and output the hex values to UART
* Integrating stage 2 convolution state machine with actual components, testing and debugging the integration ([Source Code](https://github.com/corynezin/ECE395A/blob/7bf4140295b2e8e8942613eb47823839059e72db/vhdl/source/conv2_controller.vhd))
  * One difficulty is to figure out when to enable read and write on FIFO. In Vivado's implementation, FIFOs have 0 write latency but 1 read latency, hence it is more difficult to figure out when to read and when to stop reading. We figured it out through numerous trial and errors.
  * Another challenge we faced is the complexity of the state machine. Since each component has its own different latencies (MAC has a latency of 3, FIFO has read latency of 1, Max pool has latency of 2), the design of the controller became extremely complicated. We need to use a lot of counters to control a lot of read/write enable pins
    * The pins that the controller control are : read and write enable pins of input fifo, weight fifo, output fifo, MAC enable, ram address (used to choose weights), muxes of input fifo, weight fifo and output fifo (choose between its output and external input)
    * The controller takes the following pins as inputs: input, weight and output fifo's empty/almost full flags, clock, reset flag
    * Internal counters are used to monitor the change of states, including weight change counter (counts when to stop changing weights), weight counter (counts which set of weights we are choosing), data counter (counts when to start changing weights and when to write to output), 
* Signal needs to be preprocessed so we can feed such information into the neural net. Relevant sources are found here:
[ADC Converter datasheet](http://www.analog.com/en/products/analog-to-digital-converters/ad7291.html#product-overview)

### 12/6/2017 - 12/12/2017
* Implemented and verified neural network in C on the FPGA
   * Achieve 80% accuracy from simulated data and modulated data not wirelessly transmitted. 
* Implemented and verified stage 2 convolution
* Synthesized and implemented stage1 and stage2 together, achieving up to 50% of our hardware implementation progress
    * According to resource utilization functionality, it shows that we are running out of memory. Therefore, we either need to upgrade to a better FPGA with more LUTs and RAMs or focus on slimming down the use of RAMs. 
* Capturing samples and using software to classify signals, but still in the process of debugging. 
    * During debugging, we found that we need to normalize the data by unit energy
    * Moreover, we found out that we need to synchronize the clocks between the transmitter and the receiver. Since the clocks are not in sync, the frequency offset has led to the modulated signals behaving like sine waves (the pole-zero plot shows a circle, which is characteristic of that of a sine wave). We need an external clock to sync up the transmitter and the receiver. 
