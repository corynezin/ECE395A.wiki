Matrix multiplication is extremely important to most modern neural networks.
A matrix multiply can be thought of as a series of inner products.
Here, we have implemented a pipelined inner product component using Xilinx's "Multiply Adder v3.0" logiCORE IP component.

The implementation works by successively multiplying and accumulating elements from two vectors.  When one pair of vectors is finished, the carry is set to zero.  Note that Xilinx's Multiply Adder IP has an internal latency of 3 clock cycles and therefore all results are delayed.

![](https://github.com/corynezin/ECE395A/blob/master/images/inner_product.png)

In the image, 'u' and 'v' are the inputs, 'c' is the carry, 'ac' is the output, and 'carry_clear' is the signal which clears the carry and identifies when the output is valid.