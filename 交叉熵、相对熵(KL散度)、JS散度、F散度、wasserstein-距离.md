## 熵 - Entropy
信息论中，熵是接受的每条消息中**包含的信息的平均值**。又被称为信息熵、信源熵、平均自信息量。可以被理解为**不确定性的度量**，熵越大，信源的分布越随机。

熵是描述一个系统的无序程度的变量；同样的表述还有，熵是系统混乱度的度量，一切自发的不可逆过程都是从有序到无序的变化过程，向熵增的方向进行。

### 如何衡量不确定事物的发生？
比如天气情况，假设可能有【阴、晴、雨、雪】四种情况，使用概率符号表示P=[p1, p2, p3, p4]，那么，什么条件（情况）会影响这些值呢？假设有一下三种描述，或者说条件
- 今天是晴天，所以明天可能也是晴天
- 天气预报说明天下雨
- 9月12日苹果公司举行发布会

那么这三个描述中，很明显，第二条的信息量更大，因为它可以使得不确定事件发生在p3的概率更大。类似的，第三条对判断毫无帮助，信息量为0。_注意，信息量不等于信息熵，如果是这样，那么直接用概率来衡量就可以了，不需要在重新定义一个概念。_

**信息熵是信息量的期望（均值），它不是针对每条信息，而是针对整个不确定性结果集而言，信息熵越大，事件不确定性就越大。** 单条信息只能从某种程度上影响结果集概率的分布。


信息熵其实从某种意义上反映了信息量存储下来需要多少存储空间。根据真实分布，我们能够找到一个最优策略，以最小的代价消除系统的不确定性（比如编码），而这个代价的大小就是信息熵。

'''  
import math   
def entropy(p_seq): return -sum(p*math.log(p) /math.log(2) for p in p_seq if p>0)  
entropy ([1/2,1/4,1/8,1/8]) #1.75  
'''

## 交叉熵
交叉熵，用来衡量在给定的真实分布下，使用非真实分布指定的策略消除系统的不确定性所需要付出努力的大小。目的是让熵尽可能小。
![](https://github.com/fountainhead-gq/MachineLearning/blob/master/images/entropy.png)
![](https://github.com/fountainhead-gq/MachineLearning/blob/master/images/entropy-1.png)
![](https://github.com/fountainhead-gq/MachineLearning/blob/master/images/entropy-2.png)

## KL散度(相对熵)
![](https://github.com/fountainhead-gq/MachineLearning/blob/master/images/kl.png)  
KL散度又称为相对熵，信息散度，信息增益。KL散度是是两个概率分布P和Q 差别的非对称性的度量。 KL散度是用来 度量使用基于Q的编码来编码来自P的样本平均所需的额外的位元数。 典型情况下，P表示数据的真实分布，Q表示数据的理论分布，模型分布，或P的近似分布。

因为对数函数是凸函数，所以KL散度的值为非负数。有时会将KL散度称为KL距离，但它并不满足距离的性质：
- KL散度不是对称的；
- KL散度不满足三角不等式。


## JS散度

![](https://github.com/fountainhead-gq/MachineLearning/blob/master/images/js.png)    
JS散度度量了两个概率分布的相似度，基于KL散度的变体，解决了KL散度非对称的问题。一般地，JS散度是对称的，其取值是0到1之间。

特点：
- 对称
- 当P1(x)=P2(x)=0时,JS散度为0
- 若某个为0,另一个不为0,JS散度为常数log2

KL散度和JS散度度量的时候有一个问题：
如果两个分配P,Q离得很远，完全没有重叠的时候，那么KL散度值是没有意义的，而JS散度值是一个常数。这在学习算法中是比较致命的，这就意味这这一点的梯度为0。梯度消失了。


## Wasserstein距离
Wasserstein距离度量两个概率分布之间的距离，定义如下：  
![](https://github.com/fountainhead-gq/MachineLearning/blob/master/images/Wasserstein.png)   
Π(P1,P2)是P1和P2分布组合起来的所有可能的联合分布的集合。对于每一个可能的联合分布γ，可以从中采样(x,y)∼γ得到一个样本x和y，并计算出这对样本的距离||x−y||，所以可以计算该联合分布γ下，样本对距离的期望值E(x,y)∼γ[||x−y||]。在所有可能的联合分布中能够对这个期望值取到的下界infγ∼Π(P1,P2)E(x,y)∼γ[||x−y||]就是Wasserstein距离。

直观上可以把E(x,y)∼γ[||x−y||]理解为在γ这个路径规划下把土堆P1挪到土堆P2所需要的消耗。而Wasserstein距离就是在最优路径规划下的最小消耗。所以Wesserstein距离又叫Earth-Mover距离。

Wessertein距离相比KL散度和JS散度的优势在于：即使两个分布的支撑集没有重叠或者重叠非常少，仍然能反映两个分布的远近。而JS散度在此情况下是常量，KL散度可能无意义。

## f散度
![fdivergence](https://github.com/fountainhead-gq/MachineLearning/blob/master/images/fdivergence.png)
![fdivergence](https://github.com/fountainhead-gq/MachineLearning/blob/master/images/fdivergence1.png)