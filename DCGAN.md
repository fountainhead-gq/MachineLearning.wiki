# DCGAN (Deep Convolutional Generative Adversarial Nets)

## Model 模型

* Paper proposes following changes to GANs:
    * Replace any pooling layers with strided convolutions (for discriminator) and fractional strided convolutions (for generators). 即用步幅(Strided)为2的卷积层代替原有的pool层，判别器一般用的是大步幅(strided)的方式，而生成器一般用微步幅(fractional strided)的方式上采样
    * Remove fully connected hidden layers.去掉顶层卷积后的全连接层
    * Use batch normalization in both generator (all layers except output layer) and discriminator (all layers except input layer).
    * Use LeakyReLU in all layers of the discriminator. 判别器中所有的输出激活用LeakyReLU
    * Use ReLU activation in all layers of the generator (except output layer which uses Tanh). 生成器中所有的输出激活用ReLU,最后一层用Tanh


## Hyperparameters 超参数

* Minibatch SGD with minibatch size of 128.小批量随机梯度下降法来训练的，大小是128。
* Weights initialized with 0 centered Normal distribution with standard deviation = 0.02 所有的权重的初始化都是均值为0，标准差为0.02的正态分布
* Adam    Optimizer
* Slope of leak = 0.2 for LeakyReLU. LeakyReLU激活函数中，所有leay的斜率都设置为0.2
* Learning rate = 0.0002, β1 = 0.5