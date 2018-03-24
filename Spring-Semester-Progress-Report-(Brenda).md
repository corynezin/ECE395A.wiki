### 01/21/2018

**Synchronization between transmitter and receiver**

After consulting Professor Hoerning and Professor Keene, we realize that synchronization between the transmitter and the receiver is the best first step to take in implementing the testbench. Although in real life the transmitter and receiver are hardly synchronized, we should test on a laxer environment before making the testing more realistic. 

The standard frequency for synchronization is 10 MHz. We are going to connect a waveform generator that produces a square wave at 10MHz to the SDR transmitter and FPGA receiver. However, there's a problem with connecting the square wave to FPGA receiver. According to [documentation](https://wiki.analog.com/resources/eval/user-guides/ad-fmcomms2-ebz/ad9361) (See Clock Options) if we want to clock the receiver at 10 MHz, we need to :

"connect an external oscillator or clock distribution device (such as the AD9548) to the XTALN pin (with the XTALP pin remaining unconnected). If an external oscillator is used, the frequency can vary between 10 MHz and 80 MHz." 

According to the [schematics](https://wiki.analog.com/_media/resources/eval/user-guides/ad-fmcomms4-ebz/02_037516b_top.pdf) of the ad-fmcomms4-ebz, there is a [surface mount crystal oscillator](https://support.epson.biz/td/api/doc_check.php?dl=brief_FA-238V_en.pdf) connected to the XTALP pin of ad9361 chip. This means that we need to remove the crystal oscillator (need to ask dino to do that). Moreover, the software needs to be changed to accommodate to use a 10 MHz clock according to post 21 in this [extensive forum thread](https://ez.analog.com/thread/48632#202363). 

Comparison between linux and no-OS driver : https://wiki.analog.com/resources/tools-software/linux-drivers/iio-transceiver/ad9361-customization 

**Huffman Encoding as Method of Compression**

We are currently looking into using Huffman encoding to reduce the number of bits needed to represent the weights in the matrix multiply layers . The current hardware limitation is the number of BRAMs available (we have around 30% left after 1st and 2nd convolutional layer is implemented). We can use huffman encoding to give each 8-bit weight a variable length code such that we can reduce the number of BRAM used. We used matlab to convert current weights to fixed point numbers and test out different representation to achieve the optimal result. 

In huffman encoding, we are trading off between accuracy and overflow/underflow occurences. If we maximize the accuracy, the coding can overflow/underflow very easily, which is observed by the peaks at the ends of the spectrum. We found that the optimal result is Q(2.6) . 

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
|Conv2_kernel|0.11101375686274512|-5.10663212156863|(-19.316393000000005, 8.992115)|(-15.0054,6.13606)|
|FC1_kernel|0.1185932|-4.6251354|(-19.805065, 10.436201)|(-20.2802, 8.19734)|
|FC1_biases|0.04372615215686274|-0.7643595239215681|(-6.361306999999999, 4.7888618)|(-6.3408,4.71503)|
|FC2_kernel|0.03381518941176471|-2.1641722552941176|(-6.492516500000001, 2.1303568)|(-10.6151, 3.62352)|
|FC2_biases|0.03176027905882353|-3.227785580470589|(-7.293101300000001, 0.8057698599999998)|(-5.56438, 1.09346)|
|FC3_kernel|0.0861251888627451|-10.215280825568628|(-21.239305, 0.7226181599999997)|(-24.6827, 0.816255)|
|FC3_biases|0.0034046926666666667|-0.1461545886666667|(-0.58195525, 0.28624138)|(-0.68855, 0.500644)|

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



