Welcome to the Tensorflow-Minist wiki!
# Tensorflow Minist Trial
## Introduction:
### Terms Recording：
dense(fully connected)layers（密集层)

convolutional layers(卷积层）

dropout regularization（dropout正规化）

activation functions（激励函数）

### CNNS:
* For Image classification tasks: CNNs apply a series of filters to the raw pixel data（原像素数据） of an image to extract and learn higher-level features（高阶特征）, which the model can then use for classification. 

* Three Components(三种要素）

**1. convolutional layers**
which apply a specified number of convolution filters to the image. For each subregion, the layer performs a set of mathematical operations to produce a single value in the **output feature map**(特征图）. Convolutional layers then typically apply a **ReLU activation function** to the output to introduce nonlinearities（非线性） into the model.
* ReLU activation function

**2. Pooling layers**
which **downsample** the image data extracted(提取） by the convolutional layers to reduce the dimensionality of the feature map in order to decrease processing time. A commonly used pooling algorithm is max pooling, which extracts subregions of the feature map (e.g., 2x2-pixel tiles), keeps their maximum value, and discards all other values.

**3. Dense(fully connected)layers**
which perform **classification** on the **features extracted by the convolutional layers** and **downsampled by the pooling layers**. In a dense layer, every node in the layer is connected to every node in the preceding layer（前一层）.

Typically, a CNN is composed of a stack of convolutional modules that perform feature extraction. Each module consists of a convolutional layer followed by a pooling layer. The last convolutional module is followed by one or more dense layers that perform classification. The final dense layer in a CNN contains a single node for each target class in the model (all the possible classes the model may predict), with a **softmax activation function** to generate a value between 0–1 for each node (the sum of all these softmax values is equal to 1). We can interpret the softmax values for a given image as relative measurements of how likely it is that the image falls into each target class.
