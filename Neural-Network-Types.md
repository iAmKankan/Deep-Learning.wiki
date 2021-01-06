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

# Convolutional Neural Network
![convo](https://d1m75rqqgidzqn.cloudfront.net/wp-data/2019/11/07200605/convolutional-nn.jpg)
### Applications on Convolution Neural Network
* Image processing
* Computer Vision
* Speech Recognition
* Machine translation
Convolution neural network contains a three-dimensional arrangement of neurons, instead of the standard two-dimensional array. The first layer is called a convolutional layer. Each neuron in the convolutional layer only processes the information from a small part of the visual field. Input features are taken in batch-wise like a filter. The network understands the images in parts and can compute these operations multiple times to complete the full image processing. Processing involves conversion of the image from RGB or HSI scale to grey-scale. Furthering the changes in the pixel value will help to detect the edges and images can be classified into different categories.


Propagation is uni-directional where CNN contains one or more convolutional layers followed by pooling and bidirectional where the output of convolution layer goes to a fully connected neural network for classifying the images as shown in the above diagram. Filters are used to extract certain parts of the image. In MLP the inputs are multiplied with weights and fed to the activation function. Convolution uses RELU and MLP uses nonlinear activation function followed by softmax. Convolution neural networks show very effective results in image and video recognition, semantic parsing and paraphrase detection.

### Advantages of Convolution Neural Network:
* Used for deep learning with few parameters
* Less parameters to learn as compared to fully connected layer
### Disadvantages of Convolution Neural Network:
* Comparatively complex to design and maintain
* Comparatively slow [depends on the number of hidden layers]


# Recurrent Neural Networks
![Recurrent Neural Networks](https://d1m75rqqgidzqn.cloudfront.net/wp-data/2020/05/26145050/Blog-images_21_5_2020-03-630x420.jpg)



