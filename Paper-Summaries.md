## An Introduction to Deep Learning for the Physical Layer (Part A)
### Topic
Using techniques in deep learning to implement the physical layer of network communication
### Previous Approach
* Previous Approach does not use deep learning for the physical layer of a communication system
### Outline New Approach
* The communication process is modeled as an autoencoder, where the trasmitter and receiver would learn the pattern of communication
* An architecture is laid out in the paper
### Critical Assumptions Made

### Measurement of Performance of Techniques 
* Look at the Block Error Rate against noise level and see which one is closer to the Shannon Limit
* Used BPSK and Hamming code as benchmarks 
### Background techniques used in the paper i am not familiar with
* (Uncoded) BPSK
* Turbo code
### Defined terms
***
## Learning an End-to-End Physical Layer with Computational Graphs 
### Topic
Introducing a new approach to the autoencoder modem
### Previous Approach
* Although previous approach has competitive results with Hamming code, a lot of computation was unnecessary, especially in the modulator 
### Outline New Approach
* Instead of doing fully connected layers, a lookup table is use in its stead 
* An architecture is laid out in the paper
* It turns out that the new approach beats Hamming code with a lower complexity 
### Critical Assumptions Made

### Measurement of Performance of Techniques 
* Look at the Block Error Rate against noise level and see which one is closer to the Shannon Limit
* Used Hamming code as benchmarks 
### Background techniques used in the paper i am not familiar with

### Defined terms

***
## LipNet: End-to-End Sentence-level Lipreading
### Topic
Using neural nets to decode text from the movement of a speaker's mouth (lip reading)
### Previous Approach
* Most existing work on lip reading does not employ deep learning
* For the few papers that addresses lip reading with deep learning, they only perform word or phoneme classification
### Outline New Approach
* Sentence level lip reading is implemented in a neural net
* A specific architecture is proposed in the paper 
### Critical Assumptions Made
* The video could be pre-processed with software (DLib and iBug)
* The sentences are very structured. Each sentence follows the grammar : command + color + preposition + letter + digit + adverb
### Measurement of Performance of Techniques 
* Word Error Rate (WER)
* Character Error Rate (CER)
### Background techniques used in the paper i am not familiar with
* Spatiotemporal convolution : Convolutions across time and space , useful for videos
* Gated recurrent unit : A type of recurrent network
* Connectionist temporal classification : The output of the neural network
### Defined terms
* GRID corpus : A dataset of videos with people saying sentences with a structured grammar