## 01/21/2018

**Issues tackled : Synchronization between transmitter and receiver**

After consulting Professor Hoerning and Professor Keene, we realize that synchronization between the transmitter and the receiver is the best first step to take in implementing the testbench. Although in real life the transmitter and receiver are hardly synchronized, we should test on a laxer environment before making the testing more realistic. 

The standard frequency for synchronization is 10 MHz. We are going to connect a waveform generator that produces a square wave at 10MHz to the SDR transmitter and FPGA receiver. However, there's a problem with connecting the square wave to FPGA receiver. According to [documentation](https://wiki.analog.com/resources/eval/user-guides/ad-fmcomms2-ebz/ad9361) (See Clock Options) if we want to clock the receiver at 10 MHz, we need to :

"connect an external oscillator or clock distribution device (such as the AD9548) to the XTALN pin (with the XTALP pin remaining unconnected). If an external oscillator is used, the frequency can vary between 10 MHz and 80 MHz." 

According to the [schematics](https://wiki.analog.com/_media/resources/eval/user-guides/ad-fmcomms4-ebz/02_037516b_top.pdf) of the ad-fmcomms4-ebz, there is a [surface mount crystal oscillator](https://support.epson.biz/td/api/doc_check.php?dl=brief_FA-238V_en.pdf) connected to the XTALP pin of ad9361 chip. This means that we need to remove the crystal oscillator (need to ask dino to do that). Moreover, the software needs to be changed to accommodate to use a 10 MHz clock according to post 21 in this [extensive forum thread](https://ez.analog.com/thread/48632#202363). 

Comparison between linux and no-OS driver : https://wiki.analog.com/resources/tools-software/linux-drivers/iio-transceiver/ad9361-customization 
