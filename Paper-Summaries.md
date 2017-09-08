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