# Dataset

# Neural Network Architecture

The first neural network architecture that we use to implement AMC is the one detailed [here](https://arxiv.org/abs/1702.00832). This architecture draws inspiration from VGG architecture -- a commonly used architecture dating back to 2010. The network architecture is as follow

We used adam optimizer with learning rate 0.01 and trained for 100 epochs. In addition to the architecture, we added 2 dropout layers after the convolution+relu layers to regularize the model. We first trained on a set of data that only contains 10 modulation schemes (without AM-SSB)

# Accuracy 
