### 01/21/2018

**Synchronization between transmitter and receiver**

After consulting Professor Hoerning and Professor Keene, we realize that synchronization between the transmitter and the receiver is the best first step to take in implementing the testbench. Although in real life the transmitter and receiver are hardly synchronized, we should test on a laxer environment before making the testing more realistic. 

The standard frequency for synchronization is 10 MHz. We are going to connect a waveform generator that produces a square wave at 10MHz to the SDR transmitter and FPGA receiver. However, there's a problem with connecting the square wave to FPGA receiver. According to [documentation](https://wiki.analog.com/resources/eval/user-guides/ad-fmcomms2-ebz/ad9361) (See Clock Options) if we want to clock the receiver at 10 MHz, we need to :

"connect an external oscillator or clock distribution device (such as the AD9548) to the XTALN pin (with the XTALP pin remaining unconnected). If an external oscillator is used, the frequency can vary between 10 MHz and 80 MHz." 

According to the [schematics](https://wiki.analog.com/_media/resources/eval/user-guides/ad-fmcomms4-ebz/02_037516b_top.pdf) of the ad-fmcomms4-ebz, there is a [surface mount crystal oscillator](https://support.epson.biz/td/api/doc_check.php?dl=brief_FA-238V_en.pdf) connected to the XTALP pin of ad9361 chip. This means that we need to remove the crystal oscillator (need to ask dino to do that). Moreover, the software needs to be changed to accommodate to use a 10 MHz clock according to post 21 in this [extensive forum thread](https://ez.analog.com/thread/48632#202363). 

Comparison between linux and no-OS driver : https://wiki.analog.com/resources/tools-software/linux-drivers/iio-transceiver/ad9361-customization 

### 01/26/2018

**Synchronization between transmitter and receiver**

We are currently trying to synchronize the transmitter and receiver with a waveform generator. We are having trouble because the transmitter and the receiver has different power requirements for the clock input. According to the [transmitter documentation](http://files.ettus.com/manual/page_usrp2.html#usrp2_hw_leds), it needs 0-15 dBm for reference clock or 3.3-5 Vpp for PPS, while the receiver takes in a voltage of 1.3 Vpp max. The output voltage from the 10 MHz output of the waveform generator is around 1.6 V

We need to start with a high voltage to match the power requirement of the transmitter, but need extra attenuators to match the power requirement of the receiver.  We need an extra attenuator of 10 dB. 

To test the transmitter with the external clock, we used a matched load with 50 ohms to simulate the presence of a load at the T piece. It worked at 7 Vpp (shown as 3.5 Vpp on the waveform generator)

The T-piece from the waveform generator reduces the signal by 3 dB,i.e. at both ends the signal voltage is 3.5 Vpp. If we reduce by 10 dB, the effective voltage at the receiver is somewhere between 1-1.3 Vpp by the following two equations

20 * log10(3.5/1.3) = 8.60
20 * log10(3.5/1.0) = 10.9 

We removed the crystal oscillator on the receiver so that we can put in our own external reference clock. The total attenuation is 16 dB at the receiver.

**Communication between two Zedboards**

The SDR library takes up a lot of space on the zedboard. To mitigate the issue, we are going to connect two zedboards together, one for receiving signals and displaying outputs, the other for neural network implementation. The current contenders for communication include:

* USB OTG
* Ethernet
* Digilent PMOD (TM) connectors

Ethernet seems to be the best here since it is a relatively simple stack for the task

### 01/26/2018

**Hyper-parameter Optimization**
Due to concerns of high memory usage and and the low memory capacity of the ZedBoard, we investigated shrinking the neural network architecture originally laid out.  The bulk of memory requirements lie in the second convolutional layer and the first fully connected layer.  To reduce memory usage, we re-trained the neural net with the following modifications:
* Reduce size of fully connected layer by a factor of 2
* Reduce size of fully connected layer by a factor of 4
* Reduce size of fully connected layer by a factor of 2 and convolutional layer by a factor of 2
We observed that the test accuracy changed very little (by less than a percent for most SNRs) and thus we decided to investigate other modifications.

### 01/29/2018

**Hyper-parameter Optimization Results**

![Performance Picture](https://github.com/corynezin/ECE395A/blob/master/images/performance_picture.png)

The numbers show the area under curve of each architecture. The color scheme goes from red to green, red indicating a smaller area under curve, and green indicating a larger area under curve.

These results shows us some insights regarding modifications on our current neural net:

1. Performance becomes poorer when the size of the fully connected layers decrease
2. Although the original architecture has more robust results, we can achieve similar, if not better results, with smaller and less convolution layers. A good compromise seems to be quartering the convolution layers and halfing the fully connected layers. 

### 01/30/2018

[Link to ad9361 documentation](http://www.farnell.com/datasheets/2007082.pdf)

### 02/06/2018
Attempted to generate a 20 MHz square wave using a crystal oscillator.  Oscillator signal was not clean, attempted to make it square using a high speed comparator (LM319) and an inverter (74LS04), both experiments unsuccessful.  

### 02/09/2018
* Used hardware attenuator instead of software attenuator (lose precision in software attenuation)

**Making Clocks**

We are currently trying to make a clock that can generate 10MHz (for the transmitter) and 20MHz (for the receiver). This is because USRP works well with 10MHz, while we have been unsuccessful with the receiver at 10MHz. We believe that this is because 10Mhz is the absolute minimum that the receiver can run at. If we use a clock that oscillates closer to 40MHz we might be able to get it to operate. 

The clock is built with 3 inverters ring oscillator and a dual JK flipflop (operates like a 2 bit counter, the MSB is the slower clock while the LSB is the faster clock). We experimented with connecting the JK flipflop and realize a disturbance of the signal that seems to be oscillating at 50 kHz. We used a battery pack and used the waveform generator of the oscilloscope and the problem still persist. We accidentally shaked the oscillator and the noise disappears, hinting that the oscilloscope might be the problem. Next step is to change the oscillscope, build the inverter ring oscillator and test it all together. 

### 02/11/2018

**Making Clocks**

We are still making clocks. We tested a 74LS04 ring oscillator with 3 inverters and different intermediate caps that connect to the ground. We tested 10pF, 22pF, 33pF 47 pF, 68pF and 100pF and the best one is 33 pF (We also took pics of the oscilloscope). 33pF gives around 22 MHz, which is the frequency that we need. 

However, the voltage emitted by the ring oscillator is very low, hence we need to amplify it. We tried to connect the output of the oscillation with a common emitter but it didn't work. We are going to try a darlington pair next. 

### 02/20/2018

**New Clock**

Current plan is to keep the 40MHz clock and use that clock to clock USRP SDR. The applications engineer at AD says to download and install the newest support for the SDR, so we used that. However, I keep on seeing critical warning to use another version of vivado (2016.4 instead of 2016.2), but i'm gonna avoid that unless its absolutely necesary.


### 03/ 09/2018

* Looking into using HackRF as a transmitter. Can modify firmware to accomodate a 40MHz Clock:
(https://github.com/mossmann/hackrf/wiki/Operating-System-Tips)

Download latest hackRF release and flash the hackRF

### 03/20/2018

**Recreating O'Shea's data**
We are trying to recreate O'Shea's model to see whether it is going to work on our dataset. First we downloaded the code he use to generate the data set (https://github.com/radioML/dataset) and install dependencies, including:

* gr-mediatools (https://github.com/osh/gr-mediatools) (cmake, sudo make, sudo make install)
* libavcodec-dev and libavformat-dev
* swig
* order of the modulation schemes: ['8PSK', 'AM-DSB', 'AM-SSB', 'BPSK', 'CPFSK', 'GFSK', 'PAM4', 'QAM16', 'QAM64', 'QPSK', 'WBFM']
* order of modulation schemes: ['8PSK', 'AM-SSB', 'BPSK', 'CPFSK', 'GFSK', 'PAM4', 'QAM16', 'QAM64', 'QPSK', 'WBFM']
* running command:  CUDA_VISIBLE_DEVICES=0 python3 train_3.py --fcunits 64 32 --lcunits 32 16 --ckptdir ckpt_32_32_64_32 --logdir log_32_32_64_32 --training n
* I modified O'Shea's script so that it generates only 100 samples of BPSK, QPSK and 8PSK respectively. I also modify it so that it uses the built in modulator instead of transmitter mapper that o'shea uses
* INTERESTING RESULTS: When I used the built in modulator in GNU radio in O'Shea's script, the accuracy tanked at all SNRs, so its nothing wrong with the transmission but something wrong with the data itself. 
* https://github.com/gr-vt/gr-mapper

## 03/21/2018
* working on extracting all the weights in slope bias formats: 
* Variables in tensorflow:
  1. <tf.Variable 'LogReg/conv0/kernel:0' shape=(2, 8, 1, 32) dtype=float32_ref> 
  2. <tf.Variable 'LogReg/conv1/kernel:0' shape=(1, 16, 32, 16) dtype=float32_ref>, 
  3. <tf.Variable 'LogReg/dense0/kernel:0' shape=(352, 64) dtype=float32_ref> 
  4. <tf.Variable 'LogReg/dense0/bias:0' shape=(64,) dtype=float32_ref> 
  5. <tf.Variable 'LogReg/dense1/kernel:0' shape=(64, 32) dtype=float32_ref> 
  6. <tf.Variable 'LogReg/dense1/bias:0' shape=(32,) dtype=float32_ref> 
  7. <tf.Variable 'LogReg/dense3/kernel:0' shape=(32, 10) dtype=float32_ref> 
  8. <tf.Variable 'LogReg/dense3/bias:0' shape=(10,) dtype=float32_ref> 


* Slopes and biases of different layers

|Layer|Slope|bias|range|og_range|
|:---:|:---:|:---:|:----:|:---:|
|Conv1_kernel|0.011647481960784313|0.12306129098039231|(-1.3678163999999997, 1.6022915)|(-1.20379,1.13975)|
|Conv2_kernel**|0.000431916014343480587|-5.161923019928285|(-33.47086298007172, 8.992115)|(-15.0054,6.13606)|
|FC1_kernel|0.1185932|-4.6251354|(-19.805065, 10.436201)|(-20.2802, 8.19734)|
|FC1_biases|0.04372615215686274|-0.7643595239215681|(-6.361306999999999, 4.7888618)|(-6.3408,4.71503)|
|FC2_kernel|0.03381518941176471|-2.1641722552941176|(-6.492516500000001, 2.1303568)|(-10.6151, 3.62352)|
|FC2_biases|0.03176027905882353|-3.227785580470589|(-7.293101300000001, 0.8057698599999998)|(-5.56438, 1.09346)|
|FC3_kernel|0.0861251888627451|-10.215280825568628|(-21.239305, 0.7226181599999997)|(-24.6827, 0.816255)|
|FC3_biases|0.0034046926666666667|-0.1461545886666667|(-0.58195525, 0.28624138)|(-0.68855, 0.500644)|

Conv2 uses 16 bit weight storage

* use Q(6.26) for all fixed point representation
* Obtained all the relevant nodes to see whether Q(6.26) will lead to overflow or underflow
  * 17 Tensor("LogReg/conv0/convolution:0", shape=(?, 1, 121, 32), dtype=float32)
  * 35 Tensor("LogReg/conv1/convolution:0", shape=(?, 1, 45, 16), dtype=float32)
  * 52 Tensor("LogReg/Flatten/Reshape:0", shape=(?, 352), dtype=float32)
  * 67 Tensor("LogReg/dense0/MatMul:0", shape=(?, 64), dtype=float32)
  * 68 Tensor("LogReg/dense0/BiasAdd:0", shape=(?, 64), dtype=float32)
  * 84 Tensor("LogReg/dense1/MatMul:0", shape=(?, 32), dtype=float32)
  * 85 Tensor("LogReg/dense1/BiasAdd:0", shape=(?, 32), dtype=float32)
  * 101 Tensor("LogReg/dense3/MatMul:0", shape=(?, 10), dtype=float32)
  * 102 Tensor("LogReg/dense3/BiasAdd:0", shape=(?, 10), dtype=float32)

* 1st Conv Layer: conv_relu_maxpool
* All the coefficients are stored in ECE395A/VHDL/coeffcients
* Input needs to be Q(1.15)

## 03/24/2018

**Model Analysis**
* We did a histogram analysis on the model weights and biases as well as the outputs to figure out the fixed point scheme we are going to use. We tested the distribution of the output by testing it with 120000 samples. Preliminary results showed that the weights range between -21 to 20 maximum, and we calculated the corresponding slopes and biases for those results.
* The outputs of each layer are proved to be more problematic because they span a wider range. The current plan is to saturate them because the large outputs are mostly outliers.

**Problems with transmitter**
* When we modify O'Shea's script with built in modulators in GNU Radio, the performance tanks! We think that it might be due to the fact that O'Shea uses his own custom modulator rather than the built in ones.
*  Therefore we incorpoated O'Shea's script into the script developed last semester and we start to achieve satisfactory reports.
* We can actually classify BPSK for a while. However, it sometimes gets confused with PAM4, which is to be expected because they are so similar to one another. 
*  We can also classify QAM16, but again it gets confused with QAM64 because their modulation scheme is so similar!
* However, if we make more than 20 consecutive classifications, the outputs starts to look weird. We are currently looking at an SDR sample to reduce such issues. 
  * http://www.mathworks.com/help/comm/examples/qpsk-transmitter-and-receiver-1.html#zmw57dd0e8033
  * https://wiki.analog.com/resources/tools-software/linux-software/libiio/clients/qpsk_example


## 03/27/2018

Professor Keene suggested that the main problem with our setup is carrier frequency drift. He first suggested that we connect the two board together with a 3dB attenuator and evaluate the graph. BPSK appears sometimes, but CPFSK produces very good results. (in terms of replicating the constellation) That shows that the transmitter and receiver are not broken and the next step is to calibrate the frequency offset between the two devices. 

## 03/28/2018

The more urgent thing to do right now is to be able to incorporate Cory's VHDL code into my code, so I'm going to figure out how to interface his code with mine. I am currently looking at this useful tutorial:

http://www.fpgadeveloper.com/2014/08/using-the-axi-dma-in-vivado.html 

Where there are multiple AXI buses going on and its writing & reading from a FIFO

Current plan is to use Full AXI for burst transfer of data, have AXI-Lite to control whether to reset the whole PL system or write to the FIFO. At the end I'm also going to use AXI-lite to transfer the result and result_ready back to PS

## 03/29/2018

I am currently doing a step-by-step approach to prepare to integrate Cory's FPGA component into the SDR. The steps are as follow

1. Integrate a simple loop back FIFO to and from processing system(PS)
  * http://www.fpgadeveloper.com/2014/08/using-the-axi-dma-in-vivado.html 
  * We need to change system_top.v&system_wrapper.v to remove the ps_intr_00 and ps_intr_01 because they are now connected to the FIFO.
  * I successfully connected the a FIFO to the ARM Core. It is currently just a loopback FIFO. I use memory mapping to map the data from FIFO to DMA
  * https://pdfs.semanticscholar.org/127f/1f3ea84e88be898e51f7fc29c5b58d2f432a.pdf 
  * Creating a custom IP
  * We simply implemented a 32-bit wide FIFO so that we can split the 32-bits into 16 bits on Cory's unit

2. Integrate a MAC to the processing system
3. To be able to clear the MAC from PS
4. To be able to read from MAC after 16 cycles as decided by PL

## 03/30/2018
* I can indeed open 2017 vivado program in 2016, but I need to upgrade IP cores, namely MACs and FIFO
* For the .mem files, they need to be in absolute path
* Need to regenerate all the FIFOs
* When packaging IP, you need to put mem files into xit folder under file groups
* need to go to project settings -> ip -> repository maanger to add the folder where ip is created. In my case its desktop
* Created the IP core but the core is not connected to S-axis and stuff like that, so i need to map it somehow
* change slv_reg_out to maia_out
* Video that talks about how to design AXI for zedboard: https://www.youtube.com/watch?v=Vs0h0kue7p4
* generated remaining .mem and .coe files for conv2 and matmul. We need to do a lot of strange reshape operations to match our conv2 outputs. 


## 04/01/2018

I have an epiphany. The S_AXIS FIFO shouldn't connect directly to MAIA, instead it needs to go through an asynchronous FIFO. That way we would avoid issues like discrepancies between MAIA and the CPU because they run on different clocks. The schedule for tomorrow is as follow:
* Generate asynchronus FIFO (DONE)
* Connect output of Asynchronous FIFO to MAIA (DONE)
* Connect input of asynchronous FIFO to S_AXIS_WDATA and throw away all the unnecessary changes i made in the previous code (DONE)
* Add logic such that once data is available on the DDR, we reset the FIFO and start to deliver stuff inside by setting wr_en to be high
* Add logic such that once the FIFO is full, we set clear to '1' on MAIA and rd_en to '1' and wr_en to '0', and continue until the FIFO is empty
* Once the FIFO is empty, set rd_en to zero
* Connect the clock and reset of the async FIFO to the S_AXIS_RST and S_AXIS_CLK (DONE)
* Connect the clock of MAIA and async FIFO to an anonymous clock first, this clock also needs to go out of the wrapper and interface with the SDR (DONE)
* In the meanwhile, I need to synthesize MAIA this whole time . 


## 04/17/2018

* use a simpler version of maia (a multiply accumulator) to debug the S_AXI connector first
* Use XMD Konsole in vivado to debug the S_AXI connector that connects with the mac
* Open XMD Konsole in Xilinx SDK , then use
  * %XMD mwr <address> : read from memory
  * %XMD mwr <address> <values> <num> : write to memory
* Advised to use XSDB instead: https://www.xilinx.com/support/documentation/sw_manuals/xilinx2014_3/SDK_Doc/concepts/sdk_c_xsd_over.htm
https://www.xilinx.com/support/documentation/sw_manuals/xilinx2015_2/ug1043-embedded-system-tools.pdf

## 04/21/2018

My next hardest challenge is to integrate MAIA with the AXI protcol. It is hard because i have no experience on dealing with it. So I decided to break it down to manageable pieces. First i am going to layout what the system is supposed to do

1. t = 0, clr is set to 1, rd_en is set
2. t = 1, clr is set to 0, data1 is clocked into MAIA  
3. t = 128, rd_en is unset

I also broke down understanding how AXI works into multiple parts. I will start with the simplest case scenario, and slowly add complexity to it.
Part 1: Implementing a MAC without asynchronous FIFO, i.e. assume the MAC is at the same clock rate as the rest of the system. The goal of this process is to make sure that  the C interface works properly 

## 04/21/2018

* I have successfully interface a FIFO with the CPU. I didn't use AXI 4 Full in the end, i only use AXI 4 slave, which allows me to read and write to 4 registers
* when the code is autogenerated for AXI4 lite, we need to make sure that only one process control each variable. Therefore I made modifications where certain registers will not read from CPU and instead only read from variables internally. This allows me to observe how the PL progresses
* reg0: data input
* reg1: classification output
* reg2: control bits from maia to CPU 
  * bits 0-6: data count from input asynchronous FIFO
  * bit 7: output ready from FIFO
  * bit 8: FIFO is ready to accept inputs
* reg3: control bits from CPU to maia
  * bit0 : clear the input FIFO

## 04/24/2018

Lessons learned:
* DO NOT TRUST PINS FROM FIFOS!!!!!!!
* Run simulations instead of making bitstreams, because CPU only polls, PL is much faster than CPU
* Make sure simulator target language is correct

## 04/29/2018

* Looking at this website for demo purposes; https://embeddedcentric.com/zedboardoled-v1-0-ip/ 
* We generated the bitstream for MAIA and is now attempting to get it work with the CPU. Currently maia is never ready, however, when we try to probe the internal pins, maia is set to be answer ready. possible solution: drive with another clock from the cpu?


## 04/30/2018
* Editing Timing constraints because timing failts: https://www.xilinx.com/support/documentation/sw_manuals/xilinx2015_3/ug903-vivado-using-constraints.pdf
* Lesson1: Use create_generated_clock command if your clock is generated from the network e.g. you take a clock from the CPU and divide the clock by 2, do 
  * create_generated_clock -name clkdvi2 -source [get_ports s_axi_aclk] -divide_by 2 [get_pins s_axi_aclk_div2]
* P.29; The Timing Constraints wizard recommends the creation of a generated clock on the output
of a sequential cell when it drives the clock pins of other sequential cells either directly or
through some glue logic

## 05/02/2018

* We got the FPGA working!!!! filming a demo today!