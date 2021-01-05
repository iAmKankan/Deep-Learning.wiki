#  Perceptron
![perceptron](https://d1m75rqqgidzqn.cloudfront.net/wp-data/2020/05/26143602/Blog-images_21_5_2020-01-300x200.jpg)
* one of the simplest and oldest models of Neuron. 
* It is the smallest unit of neural network that does certain computations to detect features or business intelligence in the input data.
### Advantages of Perceptron
   * Perceptrons can implement Logic Gates like AND, OR, or NAND

### Disadvantages of Perceptron
   * Perceptrons can only learn linearly separable problems such as boolean AND problem. For non-linear problems such as boolean XOR problem, it does not work.

# Feed Forward Neural Networks
![feed](https://d1m75rqqgidzqn.cloudfront.net/2019/11/feed-foward-nn-infograph1-300x226.jpg)
## Applications on Feed Forward Neural Networks:
1. Simple classification (where traditional Machine-learning based classification algorithms have limitations)
1.   Face recognition [Simple straight forward image processing]
1.   Computer vision [Where target classes are difficult to classify]
1.   Speech Recognition
### Advantages of Feed Forward Neural Networks
1. Less complex, easy to design & maintain
1. Fast and speedy [One-way propagation]
1. Highly responsive to noisy data

### Disadvantages of Feed Forward Neural Networks:
* Cannot be used for deep learning [due to absence of dense layers and back propagation]

# Multilayer Perceptron

![Multilayer Perceptron](https://d1m75rqqgidzqn.cloudfront.net/2019/11/OCT-31-ML-infographic2.jpg)

### Applications on Multi-Layer Perceptron
* Speech Recognition
* Machine Translation
* Complex Classification
An entry point towards complex neural nets where input data travels through various layers of artificial neurons. Every single node is connected to all neurons in the next layer which makes it a fully connected neural network. Input and output layers are present having multiple hidden Layers i.e. at least three or more layers in total. It has a bi-directional propagation i.e. forward propagation and backward propagation.

Inputs are multiplied with weights and fed to the activation function and in backpropagation, they are modified to reduce the loss. In simple words, weights are machine learnt values from Neural Networks. They self-adjust depending on the difference between predicted outputs vs training inputs. Nonlinear activation functions are used followed by softmax as an output layer activation function.

### Advantages on Multi-Layer Perceptron
* Used for deep learning [due to the presence of dense fully connected layers and back propagation] 
### Disadvantages on Multi-Layer Perceptron: 
* Comparatively complex to design and maintain
* Comparatively slow (depends on number of hidden layers)


