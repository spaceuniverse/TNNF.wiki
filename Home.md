**Tiny Neural Network Framework (TNNF)** — Simple and light open source framework for building neural nets with different architectures. It includes many state of the art techniques in machine learning.

The idea behind initial TNNF development was to implement most state-of-the-art ML algorithms, with acceptable performance on high-dimension data, and with ability to customize every step inside it.

### TNNF was developed to allow:
* **Easy combine different types of layers in one Network:** Feed forward neural nets, LSTM neural nets (RNN), Convolution neural nets
* **Easy change network’s architecture**
* **Support numbers of different activation function:** MaXout, SoftMax, Sigmoid, Rectifier Unit, Rectifier Unit with non-linearity, Hyperbolic tangent, Linear activation
* **Uses modern regularization techniques:** Weight decay, Dropout, Sparsity (for unsupervised feature learning)
* **Uses different optimization methods:** Standard gradient descent, rmsProp (for minibatches), rProp (for fullbatches)

Among other features:
* **Data dimension reduction:** PCA whitening
* **Other:** Saving and loading models, Feature visualizer

Modularity:

At the moment, you can easily use and combine all listed library features: Part of them is layer-specific, so one can use “weight decay” on first level, “sparse” constraint on the second, etc. You are limited only with amount of available GPU’s memory that is used to store network’s weights and compute forward propagate for given batch of data.

### References

**TNNF’s documentation:** http://tnnf.readthedocs.org/en/latest/index.html

**README:** https://github.com/spaceuniverse/TNNF/blob/master/README.txt
