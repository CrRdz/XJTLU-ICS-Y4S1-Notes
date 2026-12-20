# ISA305 Bio-Computation 生物计算

**Notation** · In L1–L2, read $w_{ji}$ as the weight **from** unit $i$ **to** unit $j$. A superscript such as $w_{ji}^{k}$ records the update step. The diagram in L4 reverses the order of the subscripts. In recurrent networks, distinguish the time index of a state from the training step of a weight.

复习计算题时先标明输入、激活函数、目标和更新时机。L7 与 L8 都在第 8 周，按讲次分别列出。

每章末尾有一道基于本讲的补充自测题。点击章首的 **Self-check** 可跳到题目，再展开答案核对思路。

带页码的英文引文摘自各讲课件，点击页码可回看原页。加粗和数学排版方便复习。引文外的推导、例题、中文提示及自测是辅助笔记。

<a id="contents"></a>

| Week | Lecture | 中文逐页翻译 |
| --- | --- | --- |
| W1 | [L1 M-P Neuron & Hebb Learning 神经元与赫布学习](#w1-l1) | [第 1–37 页](../ISA305/W1/L1.zh.md) |
| W2 | [L2 Supervised Learning and Perceptron 监督学习与感知机](#w2-l2) | [第 1–70 页](../ISA305/W2/L2.zh.md) |
| W3 | [L3 More on Perceptron Learning 感知机学习与梯度下降](#w3-l3) | [第 1–31 页](../ISA305/W3/L3.zh.md) |
| W4 | [L4 Multi-Layer Perceptron 多层感知机](#w4-l4) | [第 1–46 页](../ISA305/W4/L4.zh.md) |
| W5 | [L5 Introduction to Convolutional Neural Network 卷积神经网络](#w5-l5) | [第 1–55 页](../ISA305/W5/L5.zh.md) |
| W6 | [L6 Radial-Basis Function Networks 径向基函数网络](#w6-l6) | [第 1–39 页](../ISA305/W6/L6.zh.md) |
| W8 | [L7 Time-Series Prediction and Elman Network 时间序列与 Elman 网络](#w8-l7) | [第 1–25 页](../ISA305/W8/L7.md) |
| W8 | [L8 Recurrent Neural Network 循环神经网络](#w8-l8) | [第 1–29 页](../ISA305/W8/L8.md) |
| W9 | [L9 Introduction to Principal Component Analysis (PCA) 主成分分析](#w9-l9) | [第 1–24 页](../ISA305/W9/L9.md) |
| W10 | [L10 Unsupervised Learning 无监督学习](#w10-l10) | [第 1–57 页](../ISA305/W10/L10.md) |
| W11 | [L11 Self-Organizing Feature Map 自组织特征映射](#w11-l11) | [第 1–36 页](../ISA305/W11/L11.md) |
| W12 | [L12 Implementing Memory with Dynamical Systems 动力系统与联想记忆](#w12-l12) | [第 1–43 页](../ISA305/W12/L12.md) |

<a id="w1-l1"></a>

## L1 M-P Neuron & Hebb Learning 神经元与赫布学习

[Lecture slides](../ISA305/W1/Lecture_1.pdf) · [逐页译文](../ISA305/W1/L1.zh.md) · [Self-check](#quiz-w1-l1) · [Contents](#contents)

### Abstract Model of a Neuron 神经元的抽象模型

> - An abstract neuron $j$ with $n$ inputs:
> - Each input $i$ transmits a real value $a_i$
> - Each connection is assigned with the weight $w_{ji}$ [p. 2](../ISA305/W1/Lecture_1.pdf#page=2)

![An abstract neuron with a constant input and weighted connections](../ISA305/W1/image/L1/abstract-neuron.png)

> The **total input** $S$, i.e., the sum of the products of the inputs with the corresponding weights, is compared with the **threshold** (equal to 0 in this case), and the outcome $X_i$ is produced consequently [p. 2](../ISA305/W1/Lecture_1.pdf#page=2)

按图，$w_{ji}$ 是从 $i$ 指向 $j$ 的权重，输出端标为 $x_j$。第 2 页末句写成了 $X_i$。下文按图用 $j$ 表示接收神经元。

#### Threshold and Bias 阈值与偏置

Consider the decision $\sum_{i=1}^n w_{ji}a_i\ge\theta_j$. Moving the threshold into the weighted sum gives

$$
\sum_{i=1}^n w_{ji}a_i-\theta_j\ge0
\quad\Longleftrightarrow\quad
\sum_{i=0}^n w_{ji}a_i\ge0,\quad a_0=1,\quad w_{j0}=-\theta_j.
$$

If the threshold is 2, a bias of $-2$ implements the same comparison against zero. Subtracting 2 again would change the firing rule.

图上的 $a_0$ 永远等于 1，改变的是这条边的权重。写题时先看阈值是在右边单独比较，还是已经放进了偏置。

### The McCulloch-Pitts Neuron (1943) M-P 神经元

> - The authors modelled the neuron as A **binary discrete-time element**;
> - With **excitatory and inhibitory inputs** and an **excitation threshold**;
> - The network of such elements was the first model to tie the study of neural networks to the idea of computation in its modern sense. [p. 3](../ISA305/W1/Lecture_1.pdf#page=3)

> - The input values $a_i^t$ from the $i$-th presynaptic neuron at any instant $t$ may be equal either to 0 or 1 only
> - The weights of connections $w_i$ are $+1$ for excitatory type connection and $-1$ for inhibitory type connection
> - There is an excitation threshold $\theta$ associated with the neuron. [p. 4](../ISA305/W1/Lecture_1.pdf#page=4)

**Excitatory 兴奋性**输入激活时贡献 $+1$，**inhibitory 抑制性**输入激活时贡献 $-1$。两类输入为 0 时都没有贡献。

#### Instant State and Output 瞬时状态与输出

> - Output $x^{t+1}$ of the neuron at the following instant $t+1$ is defined according to the rule
> - $x^{t+1}=1$ **if and only if** $S^t=\sum_i w_i a_i^t\ge\theta$
> - In the MP neuron, we shall call the instant total input $S^t$ - **instant state of the neuron** [p. 5](../ISA305/W1/Lecture_1.pdf#page=5)

> The state $S^t$ of the MP neuron does not depend on the previous state of the neuron itself, but is simply [p. 6](../ISA305/W1/Lecture_1.pdf#page=6)

$$
S^t=\sum_i w_{ji}a_i^t=f(t).
$$

#### Activation Function 激活函数

> The neuron output $x^t$ can be written as [p. 7](../ISA305/W1/Lecture_1.pdf#page=7)

$$
x(t)=g(S^t)=g(f(t)),\qquad g(S^t)=H(S^t-\theta).
$$

> - where $g$ is the **threshold activation function**
> - Here H is the Heaviside (unit step) function: [p. 7](../ISA305/W1/Lecture_1.pdf#page=7)

$$
S^t=\sum_iw_i a_i^t,\qquad
x^{t+1}=H(S^t-\theta),\qquad
H(z)=
\begin{cases}
1,&z\ge0,\\
0,&z<0.
\end{cases}
$$

第 5 页按离散时间标出下一时刻的输出 $x^{t+1}$。第 7 页用 $x(t)$ 表示对当前状态应用激活函数。做时序题时以题目给定的下标为准。这里 $S^t=\theta$ 也触发激活。

**Worked example 补充例题.** Let $w=(1,1,-1)$ and $\theta=2$.

| Input at time $t$ | $S^t$ | $x^{t+1}$ | Explanation |
| --- | ---: | ---: | --- |
| $(1,1,0)$ | $1+1-0=2$ | 1 | Equality is enough. |
| $(1,1,1)$ | $1+1-1=1$ | 0 | One active inhibitory input lowers the total. |
| $(1,0,0)$ | $1+0-0=1$ | 0 | A single active excitatory input is insufficient. |

> - $X_j=0$ if $S_j\le 0$
> - $1$ if $S_j>0$ [p. 11](../ISA305/W1/Lecture_1.pdf#page=11)

第 11 页另一个示意图采用严格大于 0 的条件。恰好等于阈值时要看当前图采用哪个符号。

#### MP-Neuron vs Brain Function 存储与逻辑运算

> - M-P neuron made a base for a machine (network of units) capable of storing information and
> - producing logical and arithmetical operations
> - These correspond to the main functions of the brain to store knowledge, and to apply the knowledge stored to solve problems [p. 8](../ISA305/W1/Lecture_1.pdf#page=8)

Set both weights to $+1$. With binary inputs the possible sums are 0, 1 and 2.

| $a_1$ | $a_2$ | Sum | AND with $\theta=2$ | OR with $\theta=1$ |
| ---: | ---: | ---: | ---: | ---: |
| 0 | 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 0 | 1 |
| 1 | 0 | 1 | 0 | 1 |
| 1 | 1 | 2 | 1 | 1 |

### ANN Learning Rules 人工神经网络学习规则

> - Learning means **to change in response to experience**.
> - In a network of MP-neurons, binary weights of connections and thresholds are fixed. The only change can be the change of pattern of connections, which is technically expensive.
> - Some easily changeable free parameters are needed. [p. 10](../ISA305/W1/Lecture_1.pdf#page=10)

> The ideal free parameters to adjust, and so to resolve learning without changing patterns of connections, are the weights of connections $w_{ji}$ [p. 11](../ISA305/W1/Lecture_1.pdf#page=11)

> - **ANN learning rule**: **how to adjust the weights of connections to get desirable output**.
> - Much work in artificial neural networks focuses on the learning rules that define how to change the weights of connections between neurons to better adapt a network to serve some overall function. [p. 12](../ISA305/W1/Lecture_1.pdf#page=12)

固定连线结构时，可通过改变连接权重来学习。

### Hebb’s Rule (1949) 赫布学习

> - Hebb proposed a neurophysiological postulate:
> - “ ...when an axon of a cell A is near enough to excite a cell B and **repeatedly and persistently** takes part in firing it some growth process or metabolic change takes place in one or both cells such that **A’s efficiency** as one of the cells firing B, is increased.” [p. 14](../ISA305/W1/Lecture_1.pdf#page=14)

> The simplest formalization of Hebb’s rule is to increase weight of connection at every next instant in the way: [p. 15](../ISA305/W1/Lecture_1.pdf#page=15)

$$
w_{ji}^{k+1}=w_{ji}^k+\Delta w_{ji}^k,\qquad \boxed{\Delta w_{ji}^k=Ca_i^k x_j^k}.
$$

> - $w_{ji}^k$ is the weight of connection at instant $k$
> - $w_{ji}^{k+1}$ is the weight of connection at the following instant $k+1$
> - $\Delta w_{ji}^k$ is increment by which the weight of connection is enlarged
> - $C$ is positive coefficient which determines **learning rate**
> - $a_i^k$ is input value from the **presynaptic neuron** at instant $k$
> - $x_j^k$ is output of the **postsynaptic neuron** at the same instant $k$ [p. 16](../ISA305/W1/Lecture_1.pdf#page=16)

> - Thus the weight of connection changes at the next instant **only if** both preceding input via this connection and the resulting output **simultaneously** are not equal to 0
> - Equations emphasize the **correlation nature** of a Hebbian synapse [p. 17](../ISA305/W1/Lecture_1.pdf#page=17)

| Presynaptic activity $a_i^k$ | Postsynaptic activity $X_j^k$ | Increment |
| ---: | ---: | ---: |
| 0 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | $C$ |

**两个下标与一个上标。** 突触前、突触后指连接的两端。$k$ 是训练轮次，$X_j^k$ 指这一轮根据输入和当前权重算出的输出。前面写 $x^{t+1}$ 时强调的是信号传播的时间。两种记号各自回答不同的问题。

### Hebb’s Rule in Practice 四输入例题

Pages 20–36 use adjustable weights initially equal to 1, a fixed threshold $\theta=2$ and $C=1$. Index the four inputs from 1. The first input is a data channel in this example.

#### Round 0 · Reach the Threshold 第一次激活

$$
\begin{aligned}
\mathbf w^0&=(1,1,1,1),\quad \mathbf a^0=(1,0,1,0),\\
S^0&=1(1)+1(0)+1(1)+1(0)=2,\quad X^0=1,\\
\Delta\mathbf w^0&=1(1,0,1,0)(1)=(1,0,1,0),\\
\mathbf w^1&=\mathbf w^0+\Delta\mathbf w^0=(2,1,2,1).
\end{aligned}
$$

#### Round 1 · Repeat the Pattern 重复原输入

The same pattern now produces a larger total. The binary output stays at 1.

$$
S^1=2+2=4,\quad \Delta\mathbf w^1=(1,0,1,0),\quad
\mathbf w^2=(3,1,3,1).
$$

#### Round 2 · Change the Input 换一组输入

![The third presentation uses weights learned from the first two presentations](../ISA305/W1/image/L1/hebb-new-input.png)

The new pattern is $(1,1,0,0)$. The third weight is already large, but the third input is zero.

$$
\begin{aligned}
S^2&=3(1)+1(1)+3(0)+1(0)=4,\qquad X^2=1,\\
\Delta\mathbf w^2&=(1,1,0,0),\\
\mathbf w^3&=(3+1,1+1,3+0,1+0)=\boxed{(4,2,3,1)}.
\end{aligned}
$$

| Round $k$ | Input | Weights used for the forward calculation | $S^k$ | $X^k$ | Weights carried forward |
| ---: | --- | --- | ---: | ---: | --- |
| 0 | $(1,0,1,0)$ | $(1,1,1,1)$ | 2 | 1 | $(2,1,2,1)$ |
| 1 | $(1,0,1,0)$ | $(2,1,2,1)$ | 4 | 1 | $(3,1,3,1)$ |
| 2 | $(1,1,0,0)$ | $(3,1,3,1)$ | 4 | 1 | $(4,2,3,1)$ |

**Index check 下标核对** · 第 36 页的总式两边都印成 $w_i^3$，下方逐项式用的是 $w_i^2+\Delta w_i^2$。按第 16 页的更新规则，此轮由 $\mathbf w^2$ 得到 $\mathbf w^3$。

### Saturation and Self-Organization 饱和与自组织

> Hebb’s original learning rule referred exclusively to **excitatory synapses**, and has the unfortunate property that it can only increase synaptic weights, thus washing out the distinctive performance of different neurons in a network, as the connections drive into **saturation** ... [p. 18](../ISA305/W1/Lecture_1.pdf#page=18)

Summing the updates over $K$ presentations gives

$$
w_{ji}^{K}=w_{ji}^{0}+C\sum_{k=0}^{K-1}a_i^kX_j^k.
$$

四条连接的共同激活次数分别为 $(3,1,2,0)$。取 $C=1$，恰好就是本例的权重增量。输入、输出均非负时，同一模式不断出现会使其对应的权重持续增长。

> - However, when the Hebbian rule is augmented by a formalization rule, e.g., **keep constant the total strength of synapses** upon a given neuron, it tends to “sharpen” a neuron’s predisposition “**without a teacher**”, causing its firing to become better correlated with a cluster of stimulus patterns.
> - For this reason, Hebb's rule plays an important role in studies of many ANN algorithms, such as unsupervised learning or self-organization, which we will study later. [p. 19](../ISA305/W1/Lecture_1.pdf#page=19)

A constraint on total incoming strength can make connections compete for influence. [L10](#w10-l10) develops Oja's rule for a linear unit. It adds a weight-dependent correction that controls growth.

<a id="quiz-w1-l1"></a>

### Self-check 补充自测 · Crossing the Threshold · 两端同时激活

Continue from $\mathbf w^3=(4,2,3,1)$ with $C=1$ and $\theta=2$. Present $(0,0,0,1)$ followed by $(0,1,0,0)$. Which weight changes?

<details><summary>Show answer · 展开答案与中文提示</summary>

The first input gives $S^3=1$ and $X^3=0$. All increments vanish, so $\mathbf w^4=\mathbf w^3$. The second gives $S^4=2$ and $X^4=1$ under the inclusive threshold. Then $\Delta\mathbf w^4=(0,1,0,0)$ and $\mathbf w^5=(4,3,3,1)$.

第一个样本只有突触前端活跃。第二个样本使总输入刚好达到阈值，只有第二条连接满足两端同时激活。

</details>

<a id="w2-l2"></a>

## L2 Supervised Learning and Perceptron 监督学习与感知机

[Lecture slides](../ISA305/W2/Lecture2.pdf) · [逐页译文](../ISA305/W2/L2.zh.md) · [Self-check](#quiz-w2-l2) · [Contents](#contents)

### The Data and the Goal 从样本学习

> - A computer system learns from data, which represent some “past experiences” of an application domain.
> - Our focus: learn a target function that can be used to predict the values of a discrete class attribute, e.g., yes or no, and high or low. [p. 3](../ISA305/W2/Lecture2.pdf#page=3)

> **Goal**: To learn a classification model from the data that can be used to predict the classes of new (future, or test) cases/instances. [p. 4](../ISA305/W2/Lecture2.pdf#page=4)

In the loan example the input describes age, employment, home ownership and credit rating. The class is the recorded decision. A young applicant with no job, no house and good credit matches a training description labelled No. Memorizing that row alone cannot tell us how the model handles a new combination of attributes.

#### Supervised vs. Unsupervised Learning 监督与无监督学习

> - **Supervised learning**: classification is seen as supervised learning from examples.
> - **Supervision**: The data (observations, measurements, etc.) are labeled with pre-defined classes. It is like that a “teacher” gives the classes (supervision).
> - Test data are classified into these classes too. [p. 7](../ISA305/W2/Lecture2.pdf#page=7)

> - **Unsupervised learning** (e.g. clustering)
> - Class labels of the data are unknown
> - Given a set of data, the task is to establish the existence of classes or clusters in the data [p. 7](../ISA305/W2/Lecture2.pdf#page=7)

> - **Learning (training)**: Learn a model using the training data
> - **Testing**: Test the model using unseen test data to assess the model accuracy [p. 8](../ISA305/W2/Lecture2.pdf#page=8)

#### What Do We Mean by Learning? 学习的定义

> Given a data set $D$, a task $T$, a performance measure $M$, a computer system is said to learn from $D$ to perform the task $T$ if after learning the system’s performance on $T$ improves as measured by $M$. [p. 9](../ISA305/W2/Lecture2.pdf#page=9)

> - **Assumption**: The distribution of training examples is identical to the distribution of test examples (including future unseen examples).
> - In practice, this assumption is often violated to certain degree.
> - To achieve good accuracy on the test data, training examples must be sufficiently **representative** of the test data. [p. 10](../ISA305/W2/Lecture2.pdf#page=10)

本讲的三个量是 $D$（数据集）、$T$（任务）、$M$（性能度量）。判断是否学到东西，要在未见过的数据上按相同的度量比较表现。

### Perceptron (1958) 感知机

> - Rosenblatt (1958) explicitly considered the problem of pattern recognition, where a “**teacher**” is essential.
> - Perceptrons are neural networks that change with “experience” using **error-correcting rule**.
> - According to the rule, weight of a response unit changes when it makes erroneous response to stimuli presented to the network. [p. 11](../ISA305/W2/Lecture2.pdf#page=11)

> - Training data: set of sample pairs (x, y).
> - Network (model, classifier) adjusts its connection weights according to the errors between target and network output [p. 12](../ISA305/W2/Lecture2.pdf#page=12)

> The two layers are **fully interconnected**, i.e., every input unit is connected to every output unit [p. 14](../ISA305/W2/Lecture2.pdf#page=14)

![Inputs connected to separate threshold output units](../ISA305/W2/image/L2/perceptron-architecture.png)

> The output value of the output unit $j$ depends on whether the weighted sum is above or below the unit's threshold value. [p. 16](../ISA305/W2/Lecture2.pdf#page=16)

> the ordered set of instant outputs of all units in the output layer constitutes an **output vector** of the network [p. 16](../ISA305/W2/Lecture2.pdf#page=16)

For $n$ inputs and $m$ output units, the weight matrix $W$ has $m$ rows and $n$ non-bias columns. The $j$th row belongs to neuron $j$.

$$
S_j=\sum_{i=0}^n w_{ji}a_i,\qquad X_j=f(S_j)=\begin{cases}1,& S_j\ge\theta_j,\\0,& S_j<\theta_j.\end{cases}
$$

若 $a_0=1$，就有 $w_{j0}a_0=w_{j0}$。若把单独给出的阈值并入偏置，需要相应改成与 0 比较。

### Perceptron Training · Delta Rule 感知机纠错规则

> The goal of the training session is to arrive at a single set of weights that allow each of the mappings in the training set to be done successfully by the network. [p. 20](../ISA305/W2/Lecture2.pdf#page=20)

> 1. Compute error of every output unit [p. 20](../ISA305/W2/Lecture2.pdf#page=20)

> 2. Update the weights [p. 21](../ISA305/W2/Lecture2.pdf#page=21)

> - A sequential learning procedure for updating the weights.
> - Perceptron training algorithm (**delta rule**)
> - ∆w = learning rate x (teacher - output) x input [p. 22](../ISA305/W2/Lecture2.pdf#page=22)

$$
e_j=t_j-X_j,\qquad
\boxed{\Delta w_{ji}=Ce_ja_i},\qquad
w_{ji}^{k+1}=w_{ji}^{k}+\Delta w_{ji}^{k}.
$$

> A weight of connection changes only if both the input value and the error of the output unit are not equal to 0. [p. 50](../ISA305/W2/Lecture2.pdf#page=50)

> In other words, if we get it right, we won’t change any of the weights. [p. 33](../ISA305/W2/Lecture2.pdf#page=33)

> If we get the categorization wrong, (teacher - output) will either be -1 or +1. [p. 34](../ISA305/W2/Lecture2.pdf#page=34)

> If the node whose weight we’re adjusting sent in a 0, then it didn’t participate in making the decision. In that case, it shouldn’t be adjusted. [p. 35](../ISA305/W2/Lecture2.pdf#page=35)

| Target $t_j$ | Output $X_j$ | Error $e_j$ | Vector change |
| ---: | ---: | ---: | --- |
| 0 | 0 | 0 | No update |
| 1 | 1 | 0 | No update |
| 1 | 0 | $+1$ | Add $C\mathbf a$ to raise the score. |
| 0 | 1 | $-1$ | Subtract $C\mathbf a$ to lower the score. |

For the **same input** after an update,

$$
S'-S=(\mathbf w+Ce\mathbf a)^\top\mathbf a-\mathbf w^\top\mathbf a
=Ce\lVert\mathbf a\rVert^2.
$$

A missed positive receives a higher score provided that the input vector is nonzero. For a different input $\mathbf u$, the score changes by $Ce\mathbf a^\top\mathbf u$. Consequently, correcting one example may disturb a previously correct one.

和 L1 对照。Hebb 用实际输出 $X_j$，正确激活也能继续增强连接。感知机使用 $t_j-X_j$，预测正确时误差为零。输入分量为零时，两条规则都不会改变对应的权重。

### Example · Good Fruit 水果分类

> - **Taste** · Sweet = 1, Not_Sweet = 0
> - **Seeds** · Edible = 1, Not_Edible = 0
> - **Skin** · Edible = 1, Not_Edible = 0
> - For output: Good_Fruit = 1, Not_Good_Fruit = 0 [p. 24](../ISA305/W2/Lecture2.pdf#page=24)

> - Let’s start with no knowledge:
> - If $\sum > 0.4$ then fire [p. 25](../ISA305/W2/Lecture2.pdf#page=25)

> Learning rate: We set that ourselves. Set large enough that learning happens in a reasonable amount of time; and also small enough to avoid too fast. Here pick 0.25. [p. 31](../ISA305/W2/Lecture2.pdf#page=31)

以 Taste、Seeds、Skin 的顺序写输入向量。本例从 $\mathbf w=(0,0,0)$ 和 $C=0.25$ 开始。图中采用严格大于，与前面一般定义的等号约定有区别。

$$
X=
\begin{cases}
1,&S>0.4,\\
0,&S\le0.4.
\end{cases}
$$

#### 1. Banana 香蕉

> - It adds up to 0.0.
> - Since that is less than the threshold (0.40), we responded “no.”
> - Is that correct? No. [p. 29](../ISA305/W2/Lecture2.pdf#page=29)

$$
\mathbf a=(1,1,0),\quad t=1,\quad S=0,\quad X=0,\quad e=1.
$$

$$
\Delta\mathbf w=0.25(1)(1,1,0)=(0.25,0.25,0),\quad
\mathbf w^1=(0.25,0.25,0).
$$

A second presentation of the banana would give $S=0.5>0.4$. Only the first two inputs contribute.

#### 2. Pear 梨

![The pear is evaluated with the weights learned from the banana](../ISA305/W2/image/L2/pear-before-update.png)

Use the weights from the previous example. The pear has edible skin and the seeds input is zero.

$$
S=0.25(1)+0.25(0)+0(1)=0.25,\quad X=0,\quad e=1.
$$

$$
\mathbf w^2=(0.25,0.25,0)+0.25(1,0,1)=(0.50,0.25,0.25).
$$

#### 3. Complete the Pass 完成一轮训练

| Pattern | Input | Target | $S$ before updating | $X$ | $e$ | Weights after the example |
| --- | --- | ---: | ---: | ---: | ---: | --- |
| Banana | $(1,1,0)$ | 1 | 0 | 0 | 1 | $(0.25,0.25,0)$ |
| Pear | $(1,0,1)$ | 1 | 0.25 | 0 | 1 | $(0.50,0.25,0.25)$ |
| Lemon | $(0,0,0)$ | 0 | 0 | 0 | 0 | $(0.50,0.25,0.25)$ |
| Strawberry | $(1,1,1)$ | 1 | 1.00 | 1 | 0 | $(0.50,0.25,0.25)$ |
| Green apple | $(0,0,1)$ | 0 | 0.25 | 0 | 0 | $(0.50,0.25,0.25)$ |

With the final weights held fixed, the five scores are $0.75,0.75,0,1,0.25$. All five decisions are correct. A complete additional pass would make no updates.

> If you keep going, you will see that this perceptron can correctly classify the examples that we have. [p. 49](../ISA305/W2/Lecture2.pdf#page=49)

**Counterexample 补充反例.** A new pattern $(0,1,1)$ receives score $0.50$ and is classified as good despite being non-sweet. The teacher would specify 0. One correction gives

$$
\mathbf w'=(0.50,0.25,0.25)-0.25(0,1,1)=(0.50,0,0).
$$

The new rule depends only on sweetness. This shows exactly why zero training error on the original five patterns was insufficient to identify the teacher's rule.

### Perceptron Convergence Theorem 感知机收敛定理

> For any data set that’s **linearly separable**, the learning rule is guaranteed to find a solution in **a finite number of steps**. [p. 51](../ISA305/W2/Lecture2.pdf#page=51)

**Assumptions 课件列出的条件**

> - At least one such set of weights, $w^*$, exists
> - There are a finite number of training patterns.
> - The threshold function is uni-polar (output is 0 or 1). [p. 51](../ISA305/W2/Lecture2.pdf#page=51)

> If a set of weights that allow the perceptron to respond correctly to all of the training patterns exists, then the perceptron’s learning method will find the set of weights, and it will do it in a finite number of iterations. (Rosenblatt, 1962) [p. 55](../ISA305/W2/Lecture2.pdf#page=55)

定理保证能在有限次迭代中找到可行分界面。它没有要求解唯一，也没有要求解的间隔最大。

### Network Performance for Perceptron 均方根误差

> The network performance during training session can be measured by a root-mean-square (RMS) error value. [p. 52](../ISA305/W2/Lecture2.pdf#page=52)

$$
\mathrm{RMS}=\sqrt{\frac{\sum_{i=1}^N(x_i-\hat{x}_i)^2}{N}}.
$$

> - $N$ is the number of data points
> - $x_i$ is the target output
> - $\hat x_i$ is the real/instant output [p. 52](../ISA305/W2/Lecture2.pdf#page=52)

第 52 页的 $x_i$ 和 $\hat x_i$ 分别对应前面的目标与实际输出。这里的 $i$ 数样本，不再数输入连接。

> The figure shows a **learning curve**, i.e., dependence of the RMS error on the number of iterations for the training set. [p. 54](../ISA305/W2/Lecture2.pdf#page=54)

For hard 0/1 predictions with $m$ errors, each mistake contributes 1. Then $RMS=\sqrt{m/N}$. With bipolar labels and hard outputs $-1,+1$, a mistake has magnitude 2, giving $RMS=2\sqrt{m/N}$.

| Evaluation of the fruit data | Mistakes | RMS |
| --- | ---: | ---: |
| Freeze the initial weights and evaluate all five | 3 | $\sqrt{3/5}=0.775$ |
| Record the changing model's first pass before each update | 2 | $\sqrt{2/5}=0.632$ |
| Freeze the final weights and evaluate all five again | 0 | 0 |

中间一行是训练过程的逐次记录，第一行和最后一行才是对某一套固定权重的整体评估。题目问训练结束后的 RMS 时，要用最后一套权重重跑全部样本。

### Perceptron as a Classifier 决策边界

> - For $d$-dimensional data, perceptron consists of $d$-weights, a bias, and a thresholding activation function.
> - View the bias as another weight from an input which is constantly on [p. 57](../ISA305/W2/Lecture2.pdf#page=57)

> A perceptron represents a **hyperplane decision surface** in d-dimensional space, for example, a line in 2D, a plane in 3D, etc. [p. 60](../ISA305/W2/Lecture2.pdf#page=60)

> The weight vector is orthogonal to the decision boundary [p. 64](../ISA305/W2/Lecture2.pdf#page=64)

> The bias determines the position of the boundary [p. 65](../ISA305/W2/Lecture2.pdf#page=65)

With bipolar outputs use $+1$ for $b+\mathbf w^\top\mathbf x\ge0$ and $-1$ otherwise. The boundary is the set of points satisfying $b+\mathbf w^\top\mathbf x=0$.

- In two dimensions the boundary is a line. With $w_2\ne0$, $x_2=-(w_1/w_2)x_1-b/w_2$.
- In $d$ dimensions, a nonzero normal vector defines a $(d-1)$-dimensional hyperplane.
- If $p,q$ are both on the boundary, subtract the two equations to obtain $\mathbf w^\top(p-q)=0$. Thus $\mathbf w$ is perpendicular to every direction along the boundary.
- The bias translates the boundary. The weight direction determines its orientation.

For $(b,w_1,w_2)=(0,1,-1)$, the boundary is $x_1=x_2$. Points $(2,1),(1,2),(1,1)$ give classes $+1,-1,+1$ under this boundary convention.

![The two regions separated by x1 equal to x2](../ISA305/W2/image/L2/decision-boundary-regions.png)

#### Linear Separability Problem 线性可分

> If two classes of patterns can be separated by a decision boundary, represented by the linear equation $b+\sum_{i=1}^n x_iw_i=0$ then they are said to be **linearly separable** and the perceptron can correctly classify any patterns [p. 66](../ISA305/W2/Lecture2.pdf#page=66)

> NOTE: without the bias term, the hyperplane will be forced to intersect origin. [p. 66](../ISA305/W2/Lecture2.pdf#page=66)

#### Why XOR Fails 为什么 XOR 不能由一个感知机完成

For bipolar inputs, AND uses $S=-1+x_1+x_2$ and OR uses $S=1+x_1+x_2$. XOR assigns $+1$ to the two points with unequal signs.

> No line can separate these two classes, as can be seen from the fact that the following linear inequality system has no solution [p. 68](../ISA305/W2/Lecture2.pdf#page=68)

To classify both positive XOR points correctly we require

$$
b-w_1+w_2\ge0,\quad b+w_1-w_2\ge0
\quad\Longrightarrow\quad 2b\ge0.
$$

The two equal-sign points must be negative, requiring

$$
b-w_1-w_2<0,\quad b+w_1+w_2<0
\quad\Longrightarrow\quad 2b<0.
$$

> because we have b < 0 from (1) + (4), and b >= 0 from (2) + (3), which is a contradiction [p. 68](../ISA305/W2/Lecture2.pdf#page=68)

有限次训练中暂时还有错误，不能单凭这一现象证明线性不可分。XOR 的严格证明来自上面互相矛盾的不等式。

<a id="quiz-w2-l2"></a>

### Self-check 补充自测 · A Missed Positive · 漏判时的两种学习规则

For the banana input $(1,1,0)$ and target 1, start from zero weights with threshold 0.4 and $C=0.25$. How would Hebb’s rule and the perceptron rule differ on the first update?

<details><summary>Show answer · 展开答案与中文提示</summary>

Both start with $S=0$ and $X=0$. Hebb’s increment $C\mathbf aX$ is zero. The perceptron increment $C\mathbf a(t-X)$ is $(0.25,0.25,0)$. Repeating the banana with the perceptron gives $S=0.5>0.4$ and no further correction.

算完输出后，先写出更新规则里乘输入的那个量。Hebb 看实际输出，感知机看目标与输出之差。

</details>

<a id="w3-l3"></a>

## L3 More on Perceptron Learning 感知机学习与梯度下降

[Lecture slides](../ISA305/W3/Lecture3.pdf) · [逐页译文](../ISA305/W3/L3.zh.md) · [Self-check](#quiz-w3-l3) · [Contents](#contents)

### The Gradient Descent Rule 梯度下降

> - Perceptron rule fails if data is not linearly separable
> - Idea: uses gradient descent to search the hypothesis space [p. 3](../ISA305/W3/Lecture3.pdf#page=3)

> perceptron rule cannot be used (not differentiable) [p. 3](../ISA305/W3/Lecture3.pdf#page=3)

阶跃函数在阈值处不连续，其他位置导数为零。先从 **unthresholded linear unit** 出发，用加权和作网络输出 $o_e$。

> The objective is to minimize the following error: [p. 4](../ISA305/W3/Lecture3.pdf#page=4)

$$
\mathbf x_e=(1,x_{1e},\ldots,x_{de})^\top,\quad
o_e=\mathbf w^\top\mathbf x_e=\sum_{i=0}^d w_i x_{ie},\quad
E(\mathbf w)=\frac12\sum_{e=1}^N(y_e-o_e)^2.
$$

> where $x_{ie}$ denotes the $i$-th component of the example $e$. [p. 11](../ISA305/W3/Lecture3.pdf#page=11)

$e$ 是样本编号，$i$ 是输入分量编号，$x_{0e}=1$ 对应偏置。平方误差前的 $1/2$ 会在求导时消去。

### Error Surface and the Negative Gradient 误差曲面

> - The error surface lies in a space with a horizontal axis for each weight and one vertical axis for the error.
> - For a linear neuron, it is a **quadratic bowl**.
> - Vertical cross-sections are parabolas.
> - Horizontal cross-sections are ellipses. [p. 27](../ISA305/W3/Lecture3.pdf#page=27)

![The error of a linear unit as a function of two weights](../ISA305/W3/image/L3/linear-error-surface.png)

> The training is a process of minimizing the error $E(w)$ in the steepest direction (most rapid decrease), that is in direction opposite to the gradient: [p. 4](../ISA305/W3/Lecture3.pdf#page=4)

> Direction of steepest descent = direction of negative gradient [p. 9](../ISA305/W3/Lecture3.pdf#page=9)

$$
\nabla E=\begin{bmatrix}\partial E/\partial w_0\\ \vdots\\ \partial E/\partial w_d\end{bmatrix},
\qquad \mathbf w^{k+1}=\mathbf w^k-\eta\nabla E(\mathbf w^k).
$$

For a small step, the first-order change is approximately $-\eta\lVert\nabla E\rVert^2$. This explains the minus sign. A large step can cross the minimum, so the local downhill direction alone does not guarantee a decrease after every finite step.

**Geometry 补充理解** · The Hessian is $X^\top X$. Since $v^\top X^\top Xv=\lVert Xv\rVert^2\ge0$, the linear unit’s squared error is convex. Full column rank gives a unique least-squares minimiser.

横轴是权重，纵向高度是损失。沿曲面走一步时改变的是模型参数。两个训练样本、三个参数的例子不具有满列秩，因此可以存在多组同样好的解。

### The Weight Update 推导线性单元更新式

> The weight update can be derived as follows: [p. 11](../ISA305/W3/Lecture3.pdf#page=11)

For one example, let $E_e=(y_e-o_e)^2/2$. Apply the chain rule.

$$
\begin{aligned}
\frac{\partial E_e}{\partial o_e}&=-(y_e-o_e),\\
\frac{\partial o_e}{\partial w_i}&=x_{ie},\\
\frac{\partial E}{\partial w_i}&=-\sum_e(y_e-o_e)x_{ie},\\
\boxed{\Delta w_i}&=\eta\sum_e(y_e-o_e)x_{ie}.
\end{aligned}
$$

The vector form is $\Delta\mathbf w=\eta X^\top(\mathbf y-X\mathbf w)$. With a mean loss $E/N$, divide the accumulated correction by $N$. With a bias the first component is simply the sum of the residuals times the learning rate.

### Variants of Gradient Descent 三种更新方法

> - **Batch Gradient Descent** calculates the gradient using all examples before taking one step. (Accurate but slow).
> - **Stochastic Gradient Descent (SGD)** calculates the gradient using 1 example before taking one step. (Fast but noisy).
> - **Incremental Gradient Descent** calculates the gradient using a small subset (mini-batch) of examples before taking one step. (a middle ground) [p. 16](../ISA305/W3/Lecture3.pdf#page=16)

> - Batch learning does steepest descent on the error surface
> - Incremental learning zig-zags around the direction of steepest descent [p. 28](../ISA305/W3/Lecture3.pdf#page=28)

第 16 页把 Incremental 解释成 mini-batch。第 18、25 页的同名算法又在每个样本后更新。计算时看题目的更新位置，尤其是第二个样本使用哪一套权重。

### Example 1 · Linear Unit 线性输出例题

> - Suppose an example of Perceptron which accepts two inputs $x_1$ and $x_2$, with weights $w_1=0.5$ and $w_2=0.3$ and $w_0=-1$, learning rate = 1.
> - Let the example is given: $x_1=2$, $x_2=1$, $y=0$ [p. 13](../ISA305/W3/Lecture3.pdf#page=13)

> Let another example is given: $x_1=1$, $x_2=2$, $y=1$ [p. 14](../ISA305/W3/Lecture3.pdf#page=14)

按 $(w_0,w_1,w_2)$ 排列，初值是 $(-1,0.5,0.3)$。

| Example | Augmented input | Target |
| --- | --- | ---: |
| A | $(1,2,1)$ | 0 |
| B | $(1,1,2)$ | 1 |

#### Batch Update 批量更新

> update the weights with the **accumulated error from all examples** [p. 12](../ISA305/W3/Lecture3.pdf#page=12)

Keep the weights fixed until both corrections have been accumulated.

$$
\begin{aligned}
o_A&=-1+0.5(2)+0.3(1)=0.3,\\
\Delta\mathbf w_A&=(0-0.3)(1,2,1)=(-0.3,-0.6,-0.3),\\
o_B&=-1+0.5(1)+0.3(2)=0.1,\\
\Delta\mathbf w_B&=(1-0.1)(1,1,2)=(0.9,0.9,1.8).
\end{aligned}
$$

$$
\mathbf w_{\rm new}=(-1,0.5,0.3)+(0.6,0.3,1.5)
=\boxed{(-0.4,0.8,1.8)}.
$$

**Check the step 补充验算.** The initial loss is $(0.3^2+0.9^2)/2=0.45$. The new outputs are 3.0 and 4.0, giving $(3^2+3^2)/2=9$. The arithmetic follows the rule, but the supplied learning rate is too large for this batch. With $\eta=0.1$, the same gradient gives $(-0.94,0.53,0.45)$ and outputs 0.57 and 0.49. The loss falls to 0.2925.

#### Incremental Update 逐样本更新

> - for each training example $(x_e,y_e)$
> - if the Perceptron does not respond correctly update the weights:
> - $w_i=w_i+\eta(y_e-o_e)x_{ie}$ [p. 18](../ISA305/W3/Lecture3.pdf#page=18)

Apply A's correction immediately. The forward pass for B must use the resulting weights.

$$
\begin{aligned}
\mathbf w^1&=(-1.3,-0.1,0),\\
o_B&=-1.3-0.1+0=-1.4,\\
\Delta\mathbf w_B&=(1+1.4)(1,1,2)=(2.4,2.4,4.8),\\
\mathbf w^2&=\boxed{(1.1,2.3,4.8)}.
\end{aligned}
$$

题目如果写 *accumulate*，第二个样本继续用旧权重。写 *update after each pattern*，就立即覆盖权重。L3 第 16 页将较小批次也称作 incremental，第 18 页伪代码则每个样本更新一次，具体以操作顺序为准。

### Training Sigmoidal Perceptrons Sigmoid 单元

> The sigmoidal Perceptron produces output: [p. 19](../ISA305/W3/Lecture3.pdf#page=19)

$$
S_e=\mathbf w^\top\mathbf x_e,\qquad
o_e=\sigma(S_e)=\frac1{1+e^{-S_e}}.
$$

> The difference is in the error derivative which due to the use of the sigmoidal function $\sigma(s)$ becomes: [p. 20](../ISA305/W3/Lecture3.pdf#page=20)

$$
\frac{do_e}{dS_e}=\frac{e^{-S_e}}{(1+e^{-S_e})^2}
=\frac1{1+e^{-S_e}}\left(1-\frac1{1+e^{-S_e}}\right)
=o_e(1-o_e).
$$

The derivative reaches its maximum $1/4$ when $S=0$ and becomes small in either saturated tail. For the same squared-error objective,

> The Gradient descent training rule for training sigmoidal Perceptrons is: [p. 21](../ISA305/W3/Lecture3.pdf#page=21)

$$
\begin{aligned}
\frac{\partial E_e}{\partial w_i}
&=\frac{\partial E_e}{\partial o_e}
\frac{\partial o_e}{\partial S_e}
\frac{\partial S_e}{\partial w_i}
=(o_e-y_e)o_e(1-o_e)x_{ie},\\
\Delta w_i&=\eta\sum_e(y_e-o_e)o_e(1-o_e)x_{ie}.
\end{aligned}
$$

对 **sigmoid + squared error**，链式法则比线性输出多出 $\sigma'(S_e)=o_e(1-o_e)$。如果损失函数变了，就要重新检查这一项。

### Example 2 · Same Inputs, Sigmoid Output 同一组样本换激活函数

> update the weights with the accumulated error from all examples [p. 22](../ISA305/W3/Lecture3.pdf#page=22)

> If there are no more examples in the batch, the weights will be [p. 24](../ISA305/W3/Lecture3.pdf#page=24)

Use the original weights again. The two net inputs remain 0.3 and 0.1 because the forward calculation starts from the same weights. Apply $\sigma$ before computing the residual.

| Quantity | A | B |
| --- | ---: | ---: |
| $S$ | 0.3 | 0.1 |
| $o=\sigma(S)$ | 0.574443 | 0.524979 |
| $y-o$ | −0.574443 | 0.475021 |
| $(y-o)o(1-o)$ | −0.140427 | 0.118459 |
| $\Delta\mathbf w$ | $(-0.140427,-0.280855,-0.140427)$ | $(0.118459,0.118459,0.236918)$ |

Adding the full-precision corrections and rounding only at the end gives

$$
\boxed{\mathbf w_{\rm batch}\approx(-1.0220,0.3376,0.3965)}.
$$

The slide's rounded intermediate values give approximately $(-1.0219,0.3377,0.3965)$. If the question instead requests an immediate update after A, B receives net input $-0.602136$ and output $0.353855$, giving final weights $(-0.9927,0.3669,0.4550)$.

末位不同常来自舍入。若第二个样本的输出从 0.525 变为 0.354，则是因为采用了逐样本更新，已经换了参数。

### Perceptron vs. Gradient Descent 三种修正量

> - Gradient descent finds the decision boundary which minimizes the sum squared error of the (**target - net**) value rather than the (target - output) value
> - Perceptron rule (**target - thresholded output**) guaranteed to converge to a separating hyperplane if the problem is linearly separable. [p. 26](../ISA305/W3/Lecture3.pdf#page=26)

| Model | Signal multiplied by $\eta x_i$ for one example | Consequence |
| --- | --- | --- |
| Hard perceptron | $t-X$ with discrete $X$ | A correct label gives zero correction. |
| Linear unit, squared loss | $t-S$ | A score can still be adjusted after it is on the correct side. |
| Sigmoid, squared loss | $(t-o)o(1-o)$ | Saturation reduces the gradient. |

A single sigmoid with a threshold of 0.5 predicts positive exactly when $S\ge0$. The smooth output changes optimization, but its decision surface is still a hyperplane. To solve XOR using learned intermediate features we next introduce hidden units.

> - Unless input categories were “linearly separable”, a perceptron could not learn to discriminate between them.
> - E.g., those inputs to an XOR gate that give an output of 1 (namely 10 & 01) are not linearly separable from those that do not (00 & 11). [p. 30](../ISA305/W3/Lecture3.pdf#page=30)

<a id="quiz-w3-l3"></a>

### Self-check 补充自测 · Loss Scaling · 总损失与平均损失

The two-sample linear example uses $\frac12\sum_e(y_e-o_e)^2$ and $\eta=1$. Change the loss to its average over the two samples, keeping the learning rate fixed. What are the new batch weights? What learning rate would reproduce the original update?

<details><summary>Show answer · 展开答案与中文提示</summary>

The summed correction was $(0.6,0.3,1.5)$. Averaging halves it to $(0.3,0.15,0.75)$. Adding this to $(-1,0.5,0.3)$ gives $(-0.7,0.65,1.05)$. A learning rate of 2 on the averaged loss restores the original step.

损失整体除以样本数时，梯度也要除以相同的数。题目已经给出平均损失，就不要再除一次。

</details>

<a id="w4-l4"></a>

## L4 Multi-Layer Perceptron 多层感知机

[Lecture slides](../ISA305/W4/Lecture%204.pdf) · [逐页译文](../ISA305/W4/L4.zh.md) · [Self-check](#quiz-w4-l4) · [Contents](#contents)

### Multilayer Perceptrons 多层感知机

> - The multilayer perceptron (MLP) is a **hierarchical structure** of several perceptrons, which overcomes the shortcomings of the single-layer networks.
> - The MLP neural network is able to learn **nonlinear function mappings**.
> - Nonlinear functions can be represented by MLPs with units that use nonlinear activation functions.
> - Multiple layers of cascaded linear units still produce only linear mappings! [p. 2](../ISA305/W4/Lecture%204.pdf#page=2)

#### Differentiable Activation Functions 可微激活函数

> - Training algorithms for MLP require differentiable, continuous nonlinear activation functions.
> - Such a function is the sigmoid function: [p. 3](../ISA305/W4/Lecture%204.pdf#page=3)

> - Another nonlinear function often used in practice is the hyperbolic tangent:
> - The mean of tanh is 0 [p. 4](../ISA305/W4/Lecture%204.pdf#page=4)

| Activation | Output $o$ | Derivative in terms of $o$ | Range |
| --- | --- | --- | --- |
| Logistic sigmoid | $1/(1+e^{-s})$ | $o(1-o)$ | $(0,1)$ |
| Hyperbolic tangent | $(e^s-e^{-s})/(e^s+e^{-s})$ | $1-o^2$ | $(-1,1)$ |
| Linear | $s$ | 1 | $\mathbb R$ |

The tanh curve is odd and centred on zero. Its output mean depends on the input distribution. Both sigmoid and tanh can saturate at large absolute inputs.

为什么只叠加线性单元仍然不够？取恒等激活函数，两次运算可以合并为一次仿射变换。

$$
W_2(W_1x+b_1)+b_2=(W_2W_1)x+(W_2b_1+b_2).
$$

### Multilayer Network Structure 多层网络结构

> - The **hidden units** enable the multilayer network to learn complex tasks by extracting progressively more meaningful information from the input examples.
> - The input signals, initially these are the input examples, propagate through the neural network in a forward direction on a layer-by-layer basis, that is why they are often called **feedforward multilayer networks**. [p. 7](../ISA305/W4/Lecture%204.pdf#page=7)

![The two sets of weights in a fully connected feedforward network](../ISA305/W4/image/L4/multilayer-network.png)

> - $x$ is the input vector,
> - $w_{0j}$ and $w_{0k}$ are the bias terms,
> - $w_{ij}$ are the weights connecting the input with the hidden nodes
> - $w_{jk}$ are the weights connecting the hidden with output nodes
> - $\sigma$ is the sigmoid activation function. [p. 6](../ISA305/W4/Lecture%204.pdf#page=6)

本讲按 $i\to j\to k$ 的顺序写 $w_{ij}$ 和 $w_{jk}$，与 L1 的 $w_{ji}$ 顺序不同。把图中两次加权求和展开，令 $f=g=\sigma$ 即为第 6 页的网络。

$$
\begin{aligned}
o_i&=x_i,\qquad o_0=1,\\
s_j&=w_{0j}+\sum_{i=1}^I w_{ij}o_i,\quad o_j=f(s_j),\\
s_k&=w_{0k}+\sum_{j=1}^J w_{jk}o_j,\quad o_k=g(s_k).
\end{aligned}
$$

There are $(I+1)J+(J+1)K$ trainable weights including biases. For three inputs, four hidden units and two outputs, this is $4(4)+5(2)=26$. Each non-input neuron has one bias.

### Representation Power of MLP 表示能力

> - **learning continuous functions**: every bounded continuous function can be learned with a small error by a two-layer network (the number of hidden units depends on the function to be approximated);
> - **learning Boolean functions**: every Boolean function can be learned exactly by a two-layer network although the number of hidden units grows exponentially with the input dimension. [p. 8](../ISA305/W4/Lecture%204.pdf#page=8)

足够宽、具有合适激活函数的网络可以在紧集上逼近连续函数。表示能力讨论某组参数是否存在，训练讨论如何找到它们，泛化则关心在新数据上是否准确。

#### A Hidden Representation for XOR 补充例题

For binary inputs and the step $H(z)=1$ at $z\ge0$, construct one hidden unit for OR and one for AND.

$$
h_1=H(x_1+x_2-0.5),\quad h_2=H(x_1+x_2-1.5),\quad
o=H(h_1-2h_2-0.5).
$$

| Inputs | $(h_1,h_2)$ | Output |
| --- | --- | ---: |
| $(0,0)$ | $(0,0)$ | 0 |
| $(1,0)$ or $(0,1)$ | $(1,0)$ | 1 |
| $(1,1)$ | $(1,1)$ | 0 |

The hidden layer has made the output decision separable. The construction uses hard thresholds to demonstrate **representation**. Gradient training below uses differentiable activations.

### Backpropagation Learning Algorithm 反向传播

> The error backpropagation algorithm includes two passes through the network: forward pass, and backward pass. [p. 9](../ISA305/W4/Lecture%204.pdf#page=9)

> - During the backward pass the weights are adjusted in accordance with the **error correction rule**. The actual network output is subtracted from the given output in the example and the weights are adjusted so as to make the network output close to the desired one.
> - The backpropagation algorithm does gradient descent as it moves in **direction opposite to the gradient** of the error, that is in direction of the steepest decrease of the error. [p. 10](../ISA305/W4/Lecture%204.pdf#page=10)

> By gradient descent search, backpropagation training algorithm minimizes a cost function E (the mean square difference between the desired and actual net outputs). [p. 11](../ISA305/W4/Lecture%204.pdf#page=11)

#### Derivation of Backpropagation 误差导数

For one example let $E=\frac12\sum_k(y_k-o_k)^2$. The slides call the local correction signal a **benefit** and write

$$
\beta_j=-\frac{\partial E}{\partial s_j}.
$$

The minus sign is built into $\beta$. An incoming weight is updated by **adding** the corresponding correction.

#### 1. From Hidden Unit $j$ to Output $k$ 输出层连接

> compute the benefit $\beta_k$ at the node $k$ in the output layer: [p. 13](../ISA305/W4/Lecture%204.pdf#page=13)

$$
\beta_k=o_k(1-o_k)[y_k-o_k],\qquad \Delta w_{jk}=\eta\beta_k o_j,\qquad \Delta w_{0k}=\eta\beta_k.
$$

**Chain rule 补充推导** · 保留一般形式 $g'(s_k)$，方便切换输出激活函数。

$$
\begin{aligned}
\frac{\partial E}{\partial o_k}&=o_k-y_k,\\
\frac{\partial o_k}{\partial s_k}&=g'(s_k),&
\frac{\partial s_k}{\partial w_{jk}}&=o_j,\\
\frac{\partial E}{\partial w_{jk}}&=(o_k-y_k)g'(s_k)o_j,\\
\beta_k&=(y_k-o_k)g'(s_k),&
\Delta w_{jk}&=\eta\beta_k o_j.
\end{aligned}
$$

For a sigmoid output, $\beta_k=(y_k-o_k)o_k(1-o_k)$. For a linear output, $\beta_k=y_k-o_k$. The bias has input 1, so $\Delta w_{0k}=\eta\beta_k$.

#### 2. From Input $i$ to Hidden Unit $j$ 隐藏层连接

> In this case the error depends on the errors committed by **all output units**: [p. 20](../ISA305/W4/Lecture%204.pdf#page=20)

> compute the benefit $\beta_j$ for the hidden node $j$ with the formula: [p. 13](../ISA305/W4/Lecture%204.pdf#page=13)

$$
\beta_j=o_j(1-o_j)\left[\sum_k\beta_k w_{jk}\right].
$$

There is no supplied target for a hidden unit. Its output can affect the loss through **every downstream output**. The chain rule adds those paths.

$$
\begin{aligned}
\frac{\partial E}{\partial o_j}
&=\sum_k\frac{\partial E}{\partial s_k}
       \frac{\partial s_k}{\partial o_j}
=-\sum_k\beta_k w_{jk},\\
\beta_j&=-\frac{\partial E}{\partial o_j}f'(s_j)
=f'(s_j)\sum_k w_{jk}\beta_k,\\
\Delta w_{ij}&=\eta\beta_j o_i,\qquad
\Delta w_{0j}=\eta\beta_j.
\end{aligned}
$$

Use all outgoing weights from the **same forward pass**. Compute every $\beta$ before changing the weights that transmit those signals.

**Two-path check 补充验算.** A sigmoid hidden unit has $o_j=0.5$. Its outgoing weights are 2 and $-1$, and the downstream signals are $0.10$ and $0.06$. Then $\beta_j=0.5(1-0.5)[2(0.10)-0.06]=0.035$. A negative edge reverses the contribution of that path.

### One Complete Training Step 补充手算例题

Use one input $x=1$, one sigmoid hidden unit and one sigmoid output. Let input weight $u=0$, output weight $v=1$, both biases equal to zero, $y=1$ and $\eta=0.1$.

| Stage | Calculation | Value |
| --- | --- | ---: |
| Hidden activation | $h=\sigma(ux+b_h)=\sigma(0)$ | 0.500000 |
| Network prediction | $o=\sigma(vh+b_o)=\sigma(0.5)$ | 0.622459 |
| Loss before update | $(1-o)^2/2$ | 0.071268 |
| Output signal | $\beta_o=(1-o)o(1-o)$ | 0.088723 |
| Hidden signal | $\beta_h=h(1-h)v\beta_o$ | 0.022181 |
| New output weight | $v'=1+0.1h\beta_o$ | 1.004436 |
| New output bias | $b_o'=0+0.1\beta_o$ | 0.008872 |
| New input weight | $u'=0+0.1x\beta_h$ | 0.002218 |
| New hidden bias | $b_h'=0+0.1\beta_h$ | 0.002218 |

A second forward pass gives $o'\approx0.625323$ and $E'\approx0.070191$. The prediction moved towards 1 and the loss decreased.

若定义 $\delta=\partial E/\partial s$，更新写成减号。若用本讲的 $\beta=-\partial E/\partial s$，更新写成加号。两种记法只要前后一致就会得到相同的新权重。

### On-line Training and Batch Learning 在线与批量训练

> Revision by example is called on-line (incremental) learning. [p. 15](../ISA305/W4/Lecture%204.pdf#page=15)

> - This means that the error derivative is taken to be the sum of the error derivatives for all examples.
> - Revision by epoch is called Batch Learning. [p. 22](../ISA305/W4/Lecture%204.pdf#page=22)

> - The epoch is the fundamental unit for training, and the length of training often is measured in terms of epochs.
> - During a training epoch with revision after a particular example, the examples can be presented in the same sequential order, or the examples could be presented in a different random order for each epoch.
> - The random presentation usually yields better results [p. 24](../ISA305/W4/Lecture%204.pdf#page=24)

$$
\Delta w_{ij}^{\text{batch}}=\eta\sum_e\beta_{je}o_{ie}.
$$

Divide by the batch size when using the average loss. The signal and the input factor must belong to the same example. Shuffling individual observations is appropriate for independent cases. Sequence order matters for recurrent examples.

#### Initialization and Hidden Layer 初始化与隐藏层

> Even with identical learning conditions, the random initial weights can lead to results that differ from one training session to another. [p. 25](../ISA305/W4/Lecture%204.pdf#page=25)

> - A heuristic to start with:
> - One hidden layer, with $n$ hidden neurons, $n=(\mathrm{inputs}+\mathrm{output\_neurons})/2$ [p. 26](../ISA305/W4/Lecture%204.pdf#page=26)

第 26 页给的是起始经验值，之后仍要检验欠拟合和过拟合情况。

### Learning Rate and Momentum 学习率与动量

> Backpropagation training with too small a learning rate will make agonizingly slow progress. Too large a learning rate will proceed much faster, but may simply produce oscillations between relatively poor solutions. [p. 29](../ISA305/W4/Lecture%204.pdf#page=29)

> The momentum is to stabilize the weight change using a combination of the gradient decreasing term with a fraction of the previous weight change: [p. 30](../ISA305/W4/Lecture%204.pdf#page=30)

> - If $\alpha=0$, this is the same as the regular backpropagation, where the weight update is determined purely by the gradient descent
> - If $\alpha=1$, the gradient descent is completely ignored, and the update is based on the ‘momentum’, previous weight update rule
> - Typical value for $\alpha$ is generally between 0.6 and 0.9 [p. 31](../ISA305/W4/Lecture%204.pdf#page=31)

令 $g_t=\partial E_e/\partial w(t)$。第 31 页在第 30 页原式上用红色箭头补了 $(1-\alpha)$。上面关于 $\alpha=1$ 的说明对应加了该因子的形式。

| Source | Update | Setting $\alpha=1$ |
| --- | --- | --- |
| p. 30 | $\Delta w_t=-\eta g_t+\alpha\Delta w_{t-1}$ | Current gradient and previous change both remain. |
| p. 31, weighted form | $\Delta w_t=-(1-\alpha)\eta g_t+\alpha\Delta w_{t-1}$ | Only the previous change remains. |

Both reduce to ordinary gradient descent at $\alpha=0$. With $g_t=0.4$, $\eta=0.1$, $\alpha=0.8$ and $\Delta w_{t-1}=0.05$, the first expression gives $-0.04+0.04=0$. The second gives $-0.008+0.04=0.032$.

动量累积方向持续一致的修正，也能部分抵消来回振荡。两页公式在当前梯度项前相差一个系数，解题时连同公式写清所用约定。

### Generalization and Overfitting 泛化与过拟合

> - Based on them the network should be able to generalize what it has learned to the total population of examples
> - **Overtraining (overfitting)**: the error on the training set is very small but when a new data is presented to the network, the error is high
> - the network has memorized the training examples but has not learned to generalize to new situations! [p. 33](../ISA305/W4/Lecture%204.pdf#page=33)

![A model fitting noise and the divergence of training and holdout errors](../ISA305/W4/image/L4/overfitting-training-holdout.png)

| Observation | Likely explanation | What to test |
| --- | --- | --- |
| Training and validation errors remain high | Insufficient capacity, poor learning rate or incomplete training | Inspect the learning curve, adjust the rate or add hidden units. |
| Training error falls while validation error rises | The model is fitting details that fail to transfer | Restore the best validation epoch, reduce capacity or regularize. |
| Hidden neurons remain identical | Symmetric initialization gives identical signals | Break symmetry with different small initial weights. |
| Loss oscillates strongly | Updates may be too large | Reduce the learning rate and inspect momentum. |

> - Use network that is just large enough to provide an adequate fit
> - Don’t use a bigger network when a smaller one will work [p. 36](../ISA305/W4/Lecture%204.pdf#page=36)

#### Weight Decay 权重衰减

> - Weight decay : Decrease each weight by some small factor during each iteration.
> - The motivation: to keep weight values small.
> - Add penalty term to the error function
> - Penalizes large weights to reduce variance [p. 38](../ISA305/W4/Lecture%204.pdf#page=38)

**Weight decay 补充推导.** With $E_{\rm reg}=E+\lambda\lVert w\rVert^2/2$ and ordinary gradient descent,

$$
w'=(1-\eta\lambda)w-\eta\nabla E(w).
$$

The first term shrinks the old weight for $0<\eta\lambda<1$. The data gradient can still increase its magnitude. The penalty acts on the specified parameters only.

#### Stopping Criteria 停止条件

> - The stopping criteria is checked at the end of each epoch:
> - The error (mean absolute or mean square) at the end of an epoch is below a threshold
> - Maximum number of epochs is reached
> - Early stopping using a validation set (explain later) [p. 27](../ISA305/W4/Lecture%204.pdf#page=27)

> - The algorithm monitors the error w.r.t. this validation data while using the training set to drive the gradient descent search.
> - It should use the number of iterations that produces the lowest error over the validation set. [p. 40](../ISA305/W4/Lecture%204.pdf#page=40)

> Two copies of the weights are kept: one copy for training and a separate copy of the best weights thus far, measured by their error over the validation set. [p. 40](../ISA305/W4/Lecture%204.pdf#page=40)

梯度由训练集决定。验证集选出最佳轮次，保留那一轮的权重。最后用未参与选择的测试集评估。

#### K-Fold and Leave-One-Out Cross-Validation 交叉验证

> - In K-fold cross-validation, the original sample is randomly partitioned into K subsamples. Of the K subsamples, a single subsample is retained as the validation data for testing the model, and the remaining K − 1 subsamples are used as training data.
> - The cross-validation process is then repeated K times (the folds), with each of the K subsamples used **exactly once** as the validation data. [p. 42](../ISA305/W4/Lecture%204.pdf#page=42)

> - leave-one-out cross-validation (**LOOCV**) involves using a single observation from the original sample as the validation data, and the remaining observations as the training data.
> - This is the same as a K-fold cross-validation with K being equal to the number of observations in the original sample. [p. 43](../ISA305/W4/Lecture%204.pdf#page=43)

若有 80 个样本，四折验证的每一轮训练 60 个、验证 20 个。留一法训练 80 次，每次训练 79 个、验证 1 个。每折都要重新初始化并在当前训练折拟合预处理步骤。

<a id="quiz-w4-l4"></a>

### Self-check 补充自测 · Cancelling Paths · 两条路径的梯度抵消

A hidden sigmoid unit outputs 0.5. Its two outgoing weights are 2 and $-1$. The two output signals $\beta_k$ are 0.05 and 0.10. What is the hidden signal? Can the outgoing weights still change?

<details><summary>Show answer · 展开答案与中文提示</summary>

The hidden signal is $0.5(1-0.5)[2(0.05)-0.10]=0$. This example therefore contributes zero to the incoming weight corrections. The outgoing corrections are $\eta(0.5)(0.05)$ and $\eta(0.5)(0.10)$, both nonzero for a positive learning rate.

分支贡献带符号相加。传回隐藏层的两个信号可以正好抵消，各条输出边仍有自己的梯度。

</details>

<a id="w5-l5"></a>

## L5 Introduction to Convolutional Neural Network 卷积神经网络

[Lecture slides](../ISA305/W5/Lecture%205.pdf) · [逐页译文](../ISA305/W5/L5.zh.md) · [Self-check](#quiz-w5-l5) · [Contents](#contents)

### Classical Computer Vision Pipeline 传统计算机视觉

> 1. Select / develop features (e.g., HoG, SIFT, ...)
> 2. Add machine learning on top of this for recognition and train classifier [p. 2](../ISA305/W5/Lecture%205.pdf#page=2)

> Classical CV feature definition is domain-specific, hand engineered, and time-consuming [p. 2](../ISA305/W5/Lecture%205.pdf#page=2)

### Key Ideas of Deep Learning 深度学习的核心思想

> - Deal with non-linear system
> - Learn feature from data (or big data)
> - Build **feature hierarchies** (function composition)
> - **End-to-end learning** [p. 4](../ISA305/W5/Lecture%205.pdf#page=4)

> - Deep architectures can be representationally efficient.
> - Natural progression from low level to high level structures.
> - Can share the lower-level representations for multiple tasks. [p. 6](../ISA305/W5/Lecture%205.pdf#page=6)

![Examples of features learned at increasing depths](../ISA305/W5/image/L5/feature-hierarchy.png)

> - How to use data to optimize features for the given task?
> - Everything becomes adaptive.
> - No distinction between feature extractor and classifier.
> - Big non-linear system trained from raw pixels to labels [p. 7](../ISA305/W5/Lecture%205.pdf#page=7)

> - **Function composition** is at the core of deep learning methods.
> - Each “simple function” will have parameters subject to training. [p. 9](../ISA305/W5/Lecture%205.pdf#page=9)

课件把从原始像素到标签的系统看成一组函数的复合。低层表示可以被多个任务复用。

### Convolutional NN (CNN) 卷积神经网络

> Convolutional Neural Networks is extension of traditional Multi-layer Perceptron, based on 3 ideas: [p. 16](../ISA305/W5/Lecture%205.pdf#page=16)

> 1. Local receive fields
> 2. Shared weights
> 3. Spatial / temporal sub-sampling [p. 16](../ISA305/W5/Lecture%205.pdf#page=16)

第 16 页写作 *Local receive fields*，第 22 页展开时用 *receptive fields*（感受野）。

> - Convolutional layer
> - Sub-sampling layer
> - Fully connected layers [p. 20](../ISA305/W5/Lecture%205.pdf#page=20)

#### Sparse Connectivity 局部连接

> Each hidden neuron applies the same localized, linear filter to the input [p. 21](../ISA305/W5/Lecture%205.pdf#page=21)

> CNNs exploit **spatially-local correlation** by enforcing a local connectivity pattern between neurons of adjacent layers, i.e., the inputs of hidden units in layer m are from a subset of units in layer m-1, units that have **spatially contiguous receptive fields** [p. 22](../ISA305/W5/Lecture%205.pdf#page=22)

![Local receptive fields grow as successive layers combine neighbourhoods](../ISA305/W5/image/L5/local-receptive-fields.png)

> We say that their receptive field with respect to the layer below is also 3, but their receptive field with respect to the input is larger (5). [p. 22](../ISA305/W5/Lecture%205.pdf#page=22)

With stride 1 and no dilation, two successive $3\times3$ convolutions have a $5\times5$ receptive field. A unit one layer up reads three neighbouring responses whose input windows overlap. The combined span is $3+3-1=5$.

#### Shared Weights 权重共享

> - In CNNs, each filter is replicated across the entire visual field.
> - These replicated units share the **same parameterization** (weight vector and bias) and form a **feature map** [p. 23](../ISA305/W5/Lecture%205.pdf#page=23)

> - Replicating units in this way allows for features to be detected regardless of their position in the visual field.
> - Additionally, weight sharing increases learning efficiency by greatly reducing the number of free parameters being learnt. [p. 23](../ISA305/W5/Lecture%205.pdf#page=23)

| Property | Meaning | Consequence |
| --- | --- | --- |
| Local connectivity | Each output depends on a spatial neighbourhood of the preceding layer. | A unit has fewer incoming connections than a dense unit viewing the whole image. |
| Weight sharing | Every location in one feature map applies the same kernel and bias. | The same pattern can be recognized at different positions with one parameter set. |
| Filter bank | Multiple kernels learn different response patterns. | Each output channel represents the spatial response of one filter. |

“每个神经元只看局部”回答连接到哪里，“同一卷积核反复使用”回答有多少组独立参数。局部连接本身并不要求共享权重。

### Convolutional Layers 卷积计算

> A **feature map** is obtained by repeated application of a function across sub-regions of the entire image, in other words, by convolution of the input image with a linear filter, **adding a bias term** and then **applying a non-linear function**. [p. 24](../ISA305/W5/Lecture%205.pdf#page=24)

$$
h_{ij}^k=\tanh\left((W^k*x)_{ij}+b_k\right).
$$

> If we use an $m$ x $m$ filter $\omega$, our convolutional layer output will be of size $(N-m+1)$ x $(N-m+1)$. (stride=1, padding=0) [p. 25](../ISA305/W5/Lecture%205.pdf#page=25)

按第 25 页的记号，$x_{ij}^{\ell}$ 是激活前的值。图中滤波器和窗口直接对齐相乘，在信号处理的术语中也称 cross-correlation。

$$
x_{ij}^{\ell}=\sum_{a=0}^{m-1}\sum_{b=0}^{m-1}\omega_{ab}\,y^{\ell-1}_{(i+a)(j+b)}.
$$

下例把输入写成 $X$，滤波器写成 $K$，卷积结果写成 $S$。如果再加入偏置 $b$ 并应用激活函数 $g$，可写成

$$
S_{ij}=b+\sum_{a=0}^{m-1}\sum_{b'=0}^{m-1}
K_{ab'}X_{i+a,j+b'},\qquad Y_{ij}=g(S_{ij}).
$$

The input patch and the filter have the same shape. The sum produces **one scalar**. Repeating this calculation at all valid locations produces one map.

#### The $5\times5$ Lecture Example 课件例题

![Sliding the same three-by-three filter across the image](../ISA305/W5/image/L5/convolution-example.png)

$$
X=\begin{bmatrix}
1&1&1&0&0\\0&1&1&1&0\\0&0&1&1&1\\0&0&1&1&0\\0&1&1&0&0
\end{bmatrix},
\qquad
K=\begin{bmatrix}1&0&1\\0&1&0\\1&0&1\end{bmatrix}.
$$

The filter selects the four corners and the centre of each patch. At the top-left location the sum is $1+1+1+0+1=4$. Sliding right by one column gives $1+0+1+0+1=3$. Complete all nine positions with no bias or padding.

$$
S=\begin{bmatrix}4&3&4\\2&4&3\\2&3&4\end{bmatrix}.
$$

#### Output Dimensions and Parameters 补充推导

For a standard dense convolution across channels with square kernel size $K$, stride $s$, symmetric padding $p$ and dilation 1,

$$
H_{\rm out}=\left\lfloor\frac{H+2p-K}{s}\right\rfloor+1,\qquad
W_{\rm out}=\left\lfloor\frac{W+2p-K}{s}\right\rfloor+1.
$$

Each filter spans $C_{\rm in}$ channels and has one bias. The number of trainable scalars is

$$
C_{\rm out}(K^2 C_{\rm in}+1).
$$

A $32\times32\times3$ image, eight $5\times5$ filters, stride 1 and no padding give $28\times28\times8$ outputs. Each filter has $5(5)(3)+1=76$ parameters, so the layer has $8(76)=608$. The 6,272 output values are activations computed using those 608 parameters.

### Benefits of Using ReLU 激活函数

> - ReLUs are much simpler computationally
> - The forward and backward passes through an ReLU are both just a simple if statement
> - The sigmoid activation requires computing an exponent [p. 29](../ISA305/W5/Lecture%205.pdf#page=29)

> - Sigmoid activations are easier to saturate
> - There is a comparatively narrow interval of inputs for which the sigmoid's derivative is sufficiently nonzero
> - ReLUs only saturate when the input is less than 0
> - Even this saturation can be eliminated using leaky ReLUs [p. 30](../ISA305/W5/Lecture%205.pdf#page=30)

**ReLU** applies $g(s)=\max(0,s)$ separately to each score. The derivative equals 1 for positive inputs and 0 for negative inputs. At the kink use the convention specified by the calculation, often 0. A unit whose inputs always lie in the negative region can stop receiving useful gradients.

### Local Pooling Operation 局部池化

> In order to reduce variance, pooling layers compute the max or average value of a particular feature over a region of the image. [p. 31](../ISA305/W5/Lecture%205.pdf#page=31)

> Reduce spatial resolution – Reduce sensitivity to shift and distortion [p. 32](../ISA305/W5/Lecture%205.pdf#page=32)

> - Max pooling is a form of **non-linear down-sampling**, which partitions the input image into a set of non-overlapping rectangles and, for each such sub-region, outputs the maximum value
> - By eliminating non-maximal values, it reduces computation for upper layers
> - It provides a form of **translation invariance** [p. 34](../ISA305/W5/Lecture%205.pdf#page=34)

**Equivariance 等变性.** Away from boundaries, shifting the input by one pixel shifts the stride-1 convolution response by one pixel. **Invariance 不变性** would require an unchanged output. Pooling can make a response less sensitive to small shifts, but a shift across a pooling boundary can still change it.

![How bright and dark lines survive max pooling and average pooling](../ISA305/W5/image/L5/max-average-pooling.png)

In the diagonal-line example, a mixed window contains two values of 0 and two of 255.

$$
\operatorname{max}=255,\qquad
\operatorname{average}=\frac{0+255+255+0}{4}=127.5.
$$

A black line on white can vanish under max pooling because the surrounding white pixels win. A white line on black survives for exactly the same reason. Local contrast normalization adjusts responses relative to their neighbourhood to make local differences easier to compare.

### Forward Propagation (FP) and Loss Function 前向传播与损失

> Softmax output probability that input x belongs to one of the predefined classes [p. 44](../ISA305/W5/Lecture%205.pdf#page=44)

A simplified classifier computes $h_1=f_1(x)$, $h_2=f_2(h_1)$ and final scores $z=W_3h_2+b_3$. Softmax produces a class distribution,

$$
p_i=\frac{e^{z_i}}{\sum_k e^{z_k}}.
$$

> - This is the typical processing at test time.
> - At training time, we need to compute an error measure and tune the parameters to decrease the error. [p. 45](../ISA305/W5/Lecture%205.pdf#page=45)

> - The measure of how well the model fits the training set can be given by a suitable loss function: $L(x,y;\theta)$
> - The loss depends on the input $x$, the target label $y$, and the parameters $\theta$ [p. 46](../ISA305/W5/Lecture%205.pdf#page=46)

### Backward Propagation (BP) and Optimization 反向传播与优化

> - Q.: how to tune the parameters to decrease the loss?
> - If loss is differentiable we can compute gradients.
> - We can use back-propagation, to compute the gradients w.r.t. parameters at the lower layers [p. 47](../ISA305/W5/Lecture%205.pdf#page=47)

#### A Shared Filter Gradient 补充手算

Use a different, asymmetric filter so that flipping it would change the answer. Take stride 1, no padding and no activation between the convolution and the specified scalar objective.

$$
X=\begin{bmatrix}1&2&0\\0&1&3\\2&1&1\end{bmatrix},\qquad
K=\begin{bmatrix}1&0\\0&-1\end{bmatrix}.
$$

Every output is the top-left entry minus the bottom-right entry of its window. Therefore

$$
S=\begin{bmatrix}1-1&2-3\\0-1&1-1\end{bmatrix}
=\begin{bmatrix}0&-1\\-1&0\end{bmatrix}.
$$

Let $L=\sum_{ij}S_{ij}$. Each upstream gradient $G_{ij}=\partial L/\partial S_{ij}$ equals 1. A single coefficient $K_{ab}$ was reused at every location, so its derivative adds the corresponding patch entries.

$$
\frac{\partial L}{\partial K_{ab}}=\sum_{i,j}G_{ij}X_{i+a,j+b},
\qquad
\frac{\partial L}{\partial K}
=\begin{bmatrix}1+2+0+1&2+0+1+3\\0+1+2+1&1+3+1+1\end{bmatrix}
=\boxed{\begin{bmatrix}4&6\\4&6\end{bmatrix}}.
$$

If a shared scalar bias were present, its gradient would be $1+1+1+1=4$. For the input gradient, scatter one copy of $G_{ij}K$ back to each window and sum overlaps.

$$
\frac{\partial L}{\partial X}
=\begin{bmatrix}1&1&0\\1&0&-1\\0&-1&-1\end{bmatrix}.
$$

At the centre, $+1$ from one patch and $-1$ from another cancel. If the objective changed to a sum **after ReLU** with $g'(0)=0$, all four upstream paths would be blocked in this particular example.

反向传播先算梯度。参数更新还需要优化器，例如 $\theta\leftarrow\theta-\eta\nabla_\theta L$。共享卷积核只更新一份参数，所有位置使用它产生的贡献都要累加。

**Stochastic Gradient Descent with Momentum** · 第 51 页的两个式子写为

$$
\theta\leftarrow\theta-\eta\Delta,\qquad \Delta\leftarrow0.9\Delta+\frac{\partial L}{\partial\theta}.
$$

这里 $\Delta$ 累积梯度，学习率 $\eta$ 写在参数更新式中。与 L4 对照时，先看动量项累积的是梯度还是权重变化量。

### Transfer Learning (TL) 迁移学习

> - The ability of a system to recognize and apply knowledge and skills learned in previous tasks to **novel tasks (in new domains)**
> - TL is motivated by human learning: people can often transfer knowledge learnt previously to novel situations [p. 52](../ISA305/W5/Lecture%205.pdf#page=52)

> A pre-trained network for image classification can be used for many different vision tasks. [p. 39](../ISA305/W5/Lecture%205.pdf#page=39)

![Source network parameters reused by a target classifier](../ISA305/W5/image/L5/knowledge-transfer.png)

> - The network is trained on the **source task** (top row) with a large amount of available labelled images.
> - Pre-trained parameters of the internal layers of the network (C1-FC7) are then transferred to the **target tasks** (bottom row). To compensate for the different image statistics (type of objects, typical viewpoints, imaging conditions) of the source and target data, an **adaptation layer** (fully connected layers FCa and FCb) is added and trained on the labelled data of the target task. [p. 54](../ISA305/W5/Lecture%205.pdf#page=54)

**Choosing what to train 补充应用**

- With few labelled target examples and similar images, freeze the early layers and fit a new classifier first.
- If the new task needs different high-level features, unfreeze later layers and fine-tune with a smaller learning rate.
- Compare the frozen and fine-tuned models on target validation examples. A large source–target mismatch can make transfer harmful.

<a id="quiz-w5-l5"></a>

### Self-check 补充自测 · A Reused Bias · 共享偏置的梯度

In the $5\times5$ image example, add one scalar bias to every entry of the $3\times3$ output. If the loss is the mean of those nine outputs, what is the bias gradient? What changes if the loss is their sum?

<details><summary>Show answer · 展开答案与中文提示</summary>

Each output depends on the same bias with derivative 1. For the mean, each path contributes $1/9$, giving $\partial L/\partial b=9(1/9)=1$. For the sum, the nine paths each contribute 1 and the gradient is 9. There is still only one bias parameter.

参数数量看独立变量有几个，梯度要把同一变量出现的所有路径加起来。最后还要看损失取和还是平均。

</details>

<a id="w6-l6"></a>

## L6 Radial-Basis Function Networks 径向基函数网络

[Lecture slides](../ISA305/W6/Lecture%206.pdf) · [逐页译文](../ISA305/W6/L6.zh.md) · [Self-check](#quiz-w6-l6) · [Contents](#contents)

### The Interpolation Problem 插值问题

> - The most common tasks performed by neural networks are **classification and prediction**.
> - Thus, the design of a neural network can be viewed as a **curve-fitting or function approximation** problem. [p. 2](../ISA305/W6/Lecture%206.pdf#page=2)

> For the problem of curve-fitting (approximation in high-dimensional spaces), learning is equivalent to finding **an interpolating surface** in the space that provides a best fit to the training data, measured by preselected statistical criteria. [p. 3](../ISA305/W6/Lecture%206.pdf#page=3)

给定 $(\mathbf x_e,d_e)$，精确插值要求每个训练点都满足 $F(\mathbf x_e)=d_e$。较少的基函数通常只能做到近似，这时要看残差。

#### Radial-Basis Functions 径向基函数

> - A radial basis function (RBF) is a real-valued function whose value depends **only on the distance** from the origin
> - Alternative form: depends on the distance from **a center c** [p. 4](../ISA305/W6/Lecture%206.pdf#page=4)

$$
r_i=\lVert\mathbf x-\mathbf t_i\rVert_2,\qquad
\phi_i(\mathbf x)=\phi(r_i).
$$

Two points at equal distance from $\mathbf t_i$ produce the same response in this unit. Other units with different centres may distinguish them.

> - Several widely used basis functions:
> - multiquadratics
> - inverse multiquadratics
> - Gaussian [p. 5](../ISA305/W6/Lecture%206.pdf#page=5)

| Basis | Formula | Behaviour as $r$ increases |
| --- | --- | --- |
| Multiquadratics | $\sqrt{r^2+c^2}$, $c>0$ | Increases |
| Inverse multiquadratics | $1/\sqrt{r^2+c^2}$ | Decreases towards zero |
| Gaussian | $\exp[-r^2/(2\sigma^2)]$, $\sigma>0$ | Falls from 1 towards zero |

### Gaussian Function 高斯函数

> A Gaussian RBF **monotonically decreases** with distance from the center. Gaussian--like RBFs are **local** (give a significant response only in a neighborhood near the center) and are more commonly used. [p. 6](../ISA305/W6/Lecture%206.pdf#page=6)

![A Gaussian basis function is largest at its centre](../ISA305/W6/image/L6/gaussian-response.png)

$$
\phi_i(\mathbf x)=\exp\left(-\frac{\lVert\mathbf x-\mathbf t_i\rVert^2}{2\sigma_i^2}\right).
$$

- The **centre** $\mathbf t_i$ determines where the response peaks.
- The **width** $\sigma_i$ controls the rate of decay. At distances $0,\sigma_i,2\sigma_i$ the responses are $1,e^{-1/2}\approx0.607,e^{-2}\approx0.135$.
- The **output coefficient** $w_i$ determines the sign and size of the contribution to $F$. It can be negative even though the basis response is positive.

如果题面写成 $\exp[-(r/a)^2]$，则 $a=\sqrt2\sigma$。核对分母中有没有 2，也要分清给定的是标准差 $\sigma$ 还是方差 $\sigma^2$。距离已经平方后不需要再平方一次。

#### Regularization Networks 正则化网络

> The regularization network models the interpolation function F as **a linear superposition** of multivariate Gaussian functions, which number is **equal to the number** of the given input examples N: [p. 7](../ISA305/W6/Lecture%206.pdf#page=7)

> it is a **universal approximator** in that it can approximate arbitrarily well any multivariate continuous function on a **compact set**, given a sufficiently large number of units. [p. 8](../ISA305/W6/Lecture%206.pdf#page=8)

> - The one-to-one correspondence between the number of Gaussian functions and the number of the training examples often become computationally inefficient, in the sense that it may require combining a very large number of basis functions (since often a large number of training examples are provided).
> - In order to avoid such problems the network topology should be reduced. [p. 9](../ISA305/W6/Lecture%206.pdf#page=9)

### RBF Network Structure 网络结构

![Input vector transformed into radial responses and combined by a linear layer](../ISA305/W6/image/L6/rbf-network.png)

> An RBF network architecture consists of 3 layers: [p. 10](../ISA305/W6/Lecture%206.pdf#page=10)

> - **input layer**: which passes the example vectors to the next layers
> - **hidden layer**: applies a non-linear transformation function to the inputs, and expands them in the usually very high-dimensional hidden space
> - **output layer**: applies a linear transformation to the given vector [p. 10](../ISA305/W6/Lecture%206.pdf#page=10)

> - Rationale behind RBF: when the examples are cast in higher-dimensional space they are **more likely to be linearly separable** there than in a lower-dimensional space.
> - A nonlinear function can be taken to transform a difficult nonlinear interpolation problem into an easier one that involves linear mapping. [p. 12](../ISA305/W6/Lecture%206.pdf#page=12)

> The radial-basis function network models the interpolation function $F$ as a linear superposition of a finite number of multivariate Gaussians as follows: [p. 13](../ISA305/W6/Lecture%206.pdf#page=13)

$$
F(\mathbf x)=\sum_{i=1}^{n}w_i\phi_i(\mathbf x).
$$

> - where: $w_i$ are the weights, and the number of basis functions $n$ is less than the number of points in the training set, i.e., $n<N$.
> - The basis function centers $\mathbf t_i$ are determined in advance. [p. 13](../ISA305/W6/Lecture%206.pdf#page=13)

从第 7 页到第 13 页，中心数由 $N$ 减到 $n$。隐层算到各中心的距离并做非线性变换，输出层对这些响应做线性组合。

#### Forward Calculation 补充例题

Take $x=1$, $t_1=0$, $t_2=3$, $\sigma_1=\sigma_2=1$ and $w=(2,-1)$. Distances are $|1-0|=1$ and $|1-3|=2$.

$$
\phi_1=e^{-1/2},\qquad \phi_2=e^{-2},\qquad
F(1)=2e^{-1/2}-e^{-2}\approx\boxed{1.07773}.
$$

The output is a linear combination. It need not lie between 0 and 1.

### RBF Training Algorithm 训练算法

> - **Initialization**: Examples $\{(\mathbf x_e,d_e)\}_{e=1}^{N}$
> - **Determine**: the network structure with a number $n$ of basis functions $\phi_i$, $i=1,2,\ldots,n$
> - the basis function centers $\mathbf t_i$, $i=1,2,\ldots,n$
> - e.g.: using k-means clustering algorithm
> - the basis function variances $\sigma_i^2$, $i=1,2,\ldots,n$ [p. 38](../ISA305/W6/Lecture%206.pdf#page=38)

> - **Compute**: the outputs from each example with the Gaussian basis functions:
> - the weights: [p. 38](../ISA305/W6/Lecture%206.pdf#page=38)

#### RBF Learning · Design Matrix 设计矩阵

> $\Phi$ is the nxn design matrix of basis functions [p. 16](../ISA305/W6/Lecture%206.pdf#page=16)

第 16 页文字写作 *nxn*，对照同页矩阵下标，最后一个元素是 $\phi_{Nn}$。下例按图取 $N$ 个样本、$n$ 个中心，$\Phi$ 有 $N$ 行、$n$ 列。第 38 页把 $2\sigma_i^2$ 排在指数函数外，以下采用第 13、16 页指数内的写法。

$$
\Phi_{ei}=\exp\left(-\frac{\lVert\mathbf x_e-\mathbf t_i\rVert^2}{2\sigma_i^2}\right),\qquad
\underbrace{\begin{bmatrix}
\phi_1(\mathbf x_1)&\cdots&\phi_n(\mathbf x_1)\\
\vdots&\ddots&\vdots\\
\phi_1(\mathbf x_N)&\cdots&\phi_n(\mathbf x_N)
\end{bmatrix}}_{N\times n}
\underbrace{\begin{bmatrix}w_1\\ \vdots\\w_n\end{bmatrix}}_{n\times1}
\approx
\underbrace{\begin{bmatrix}d_1\\ \vdots\\d_N\end{bmatrix}}_{N\times1}.
$$

Row $e$ holds the responses of **all centers to one sample**. Column $i$ holds the responses of **one center to all samples**. 这里的方阵是 $\Phi^\top\Phi$。

> Weights can be computed by the pseudo-inverse method. [p. 14](../ISA305/W6/Lecture%206.pdf#page=14)

> The unknown weights can be found by solving the following linear matrix equation using pseudo-inverse: [p. 17](../ISA305/W6/Lecture%206.pdf#page=17)

$$
W=(\Phi^\top\Phi)^{-1}\Phi^\top d.
$$

> If $\Phi^+$ is the pseudo-inverse of the matrix $\Phi$ we obtain the weights using the following formula [p. 18](../ISA305/W6/Lecture%206.pdf#page=18)

$$
[w_1\ldots w_n]^\top=\Phi^+[d_1\ldots d_N]^\top.
$$

> $\Phi$ has a unique pseudo-inverse $\Phi^+$ satisfying the conditions: [p. 18](../ISA305/W6/Lecture%206.pdf#page=18)

$$
\Phi\Phi^+\Phi=\Phi,\qquad
\Phi^+\Phi\Phi^+=\Phi^+,\qquad
(\Phi\Phi^+)^\top=\Phi\Phi^+,\qquad
(\Phi^+\Phi)^\top=\Phi^+\Phi.
$$

#### Deriving the Least-Squares Solution 补充推导

下式用小写 $w$ 表示整列权重 $W$。先写平方误差，再对输出权重求导。

$$
E(w)=\tfrac12\lVert\Phi w-d\rVert_2^2,\qquad
\nabla_w E=\Phi^\top(\Phi w-d).
$$

Set the gradient to zero. The normal equations are $\Phi^\top\Phi w=\Phi^\top d$. If $\Phi$ has full column rank, then

$$
\boxed{w=(\Phi^\top\Phi)^{-1}\Phi^\top d=\Phi^+d.}
$$

| Object | Shape |
| --- | --- |
| $\Phi$ | $N\times n$ |
| $\Phi^\top\Phi$ | $n\times n$ |
| $\Phi^+$ | $n\times N$ |
| $\Phi^\top d$ | $n\times1$ |
| $w$ | $n\times1$ |

The Moore–Penrose pseudoinverse exists even if the columns are dependent. It gives the minimum-norm least-squares solution. The inverse expression above requires full column rank. Duplicated centres with identical widths give duplicated columns and make that ordinary inverse unavailable.

#### Worked Fit · Three Samples and Two Centres 补充完整例题

Take $x=0,1,2$, targets $d=(1,1,1)^\top$ and centres $0,2$ with common width $\sigma=1/\sqrt{2\ln2}$. The Gaussian becomes $2^{-r^2}$, so the responses at distances 0, 1 and 2 are $1,1/2,1/16$.

$$
\Phi=\begin{bmatrix}
1&1/16\\1/2&1/2\\1/16&1
\end{bmatrix},\quad
\Phi^\top\Phi=\frac1{256}\begin{bmatrix}321&96\\96&321\end{bmatrix},
\quad \Phi^\top d=\frac1{16}\begin{bmatrix}25\\25\end{bmatrix}.
$$

By symmetry the two weights are equal. Multiplying through by 256 gives $(321+96)w_1=400$. Thus

$$
w_1=w_2=\frac{400}{417},\qquad
\Phi w=\frac1{417}\begin{bmatrix}425\\400\\425\end{bmatrix}.
$$

The residual $\Phi w-d=(8,-17,8)^\top/417$ is nonzero. Its inner product with either design column is zero, since $8-17/2+8/16=0$. This verifies the least-squares condition.

输出层是在已有两个基函数的组合里找到最合适的参数。三个样本不一定能全部精确通过，检查 $\Phi^\top(\Phi w-d)=0$ 可以验证解是否达到最小二乘条件。

### Finding RBF Centers 选择中心

> - **Random Selection** · The simplest approach is to choose the centers randomly from the given training examples.
> - If the training examples are distributed in representative way this approach gives good results. [p. 22](../ISA305/W6/Lecture%206.pdf#page=22)

> - The use of the K-means clustering algorithm for the selection of the centers ti relies on the assumption that **similar inputs should produce similar outputs**, and these similar input pairs should be bundled together into clusters within the training set.
> - The K-means clustering places the RBF centers only in regions of the input space where there are significant amounts of training examples. [p. 23](../ISA305/W6/Lecture%206.pdf#page=23)

#### What is Cluster Analysis? 聚类分析

> - Cluster: a collection of data objects
> - Similar to one another within the same cluster
> - Dissimilar to the objects in other clusters
> - **Cluster analysis** · Finding similarities between data according to the characteristics found in the data and grouping similar data objects into clusters [p. 24](../ISA305/W6/Lecture%206.pdf#page=24)

> - **high intra-class similarity** · similar to one another within the same cluster
> - **low inter-class similarity** · dissimilar to the objects in other clusters [p. 26](../ISA305/W6/Lecture%206.pdf#page=26)

> - Distances are normally used to measure the similarity or dissimilarity between two data objects
> - A popular one: **Minkowski distance**:
> - If q = 1, d is **Manhattan distance**
> - If q = 2, d is **Euclidean distance**: [p. 27](../ISA305/W6/Lecture%206.pdf#page=27)

$$
d(i,j)=\left(\sum_{k=1}^p |x_{ik}-x_{jk}|^q\right)^{1/q}.
$$

#### K-means Algorithm Description 聚类步骤

![Alternating assignment and centre updates in K-means](../ISA305/W6/image/L6/kmeans-iterations.png)

> - Choose the number of clusters - K
> - Randomly choose initial positions of K centroids
> - Assign each of the points to the “nearest centroid” (depends on distance measure)
> - Re-compute centroid positions
> - If solution converges → Stop! [p. 32](../ISA305/W6/Lecture%206.pdf#page=32)

$$
J=\sum_{j=1}^K\sum_{x\in S_j}\lVert x-c_j\rVert^2,\qquad
c_j=\frac1{|S_j|}\sum_{x\in S_j}x.
$$

固定分组 $S_j$ 后，$J$ 对 $c_j$ 的导数为 $2\sum_{x\in S_j}(c_j-x)$，令其为零即得非空簇的均值。把最终的 $c_j$ 当成 $\mathbf t_j$，再选宽度、构造 $\Phi$、求权重。

**Small trace 补充例题.** With points $0,2,8,10$ and initial centres 0 and 8, the first groups are $\{0,2\}$ and $\{8,10\}$. Updating the centres gives 1 and 9. The assignments remain unchanged and $J$ falls from $0+4+0+4=8$ to $1+1+1+1=4$.

> - The numbers of clusters must be specified in advance
> - This method is not suitable for clusters with non-convex shapes
> - This method is sensitive to noise and outlier elements [p. 34](../ISA305/W6/Lecture%206.pdf#page=34)

> - **Repeated k-means** · Try several random initializations and take the best.
> - **Better initialization** · Use some better heuristic to allocate the initial distribution of code vectors. [p. 36](../ISA305/W6/Lecture%206.pdf#page=36)

宽度过小会在中心之间留下响应很弱的区域。宽度过大则可能让 $\Phi$ 的各列接近相同，难以区分。

### RBF Networks vs. MLP 两类前馈网络的比较

> - The RBF Networks and the MLP are **layered feedforward networks** that produce nonlinear function mappings;
> - They are both proven to be **universal approximators**; [p. 37](../ISA305/W6/Lecture%206.pdf#page=37)

> - An RBF network has **only one hidden layer**, while MLP networks have one or more hidden layers depending on the application task;
> - The nodes in the hidden and output layers of MLP use the same activation function, while RBF uses different activation functions at each node (Gaussians parameterized by different centers and variances);
> - The hidden and output layers of MLP are both nonlinear, while only the hidden layer of RBF is nonlinear (the output layer is linear);
> - The activation functions in the RBF nodes compute the **Euclidean distance** between the input examples and the centers, while the activation functions of MLP compute **inner products** from the input examples and the incoming weights;
> - MLP constructs **global approximations** while RBF construct **local approximations**. [p. 37](../ISA305/W6/Lecture%206.pdf#page=37)

这里的 MLP 沿用 L4 的隐层和输出层都使用 sigmoid 的例子。若题目另外指定了线性输出层，按题设计算。

| Property | Gaussian RBF network | MLP in L4 |
| --- | --- | --- |
| Hidden operation | Distance from a centre | Weighted inner product followed by activation |
| Typical response | Local around a centre | A sigmoid varies across a hyperplane and extends over a wide region. |
| Hidden depth | One basis layer | One or more hidden layers |
| Output used here | Linear combination | Sigmoid in the derivation |
| Training | Choose centres and widths, then solve a linear problem | Backpropagate the loss and update the layers jointly |

<a id="quiz-w6-l6"></a>

### Self-check 补充自测 · Duplicated RBF Centres · 重复的径向基

Use two Gaussian units with the same centre and width. What happens to the design matrix and the ordinary least-squares inverse? If the combined coefficient must be 6, which pair has minimum Euclidean norm?

<details><summary>Show answer · 展开答案与中文提示</summary>

The two columns of $\Phi$ are identical. Predictions depend only on $w_1+w_2$, so $\Phi^\top\Phi$ is singular. Under $w_1+w_2=6$, the squared norm is $w_1^2+(6-w_1)^2=2(w_1-3)^2+18$. The minimum-norm pair is $(3,3)$, the choice made by the pseudoinverse.

重复基函数使两列线性相关。能够确定预测结果，并不保证能唯一确定每个系数。

</details>

<a id="w8-l7"></a>

## L7 Time-Series Prediction and Elman Network 时间序列与 Elman 网络

[Lecture slides](../ISA305/W8/L7.pdf) · [逐页译文](../ISA305/W8/L7.md) · [Self-check](#quiz-w8-l7) · [Contents](#contents)

### Time Series 时间序列

> - **What is a time series?**
> - Time Series is a series of **timely ordered, comparable observations** $y_t$ recorded in **equidistant time intervals**
> - Examples: Stock prices
> - Temperature readings [p. 2](../ISA305/W8/L7.pdf#page=2)

> - In statistics and machine learning, a time-series is often described by a sequence of vectors (or scalars) which depend on time t:
> - It’s the output of some process P that we are interested in: [p. 6](../ISA305/W8/L7.pdf#page=6)

> The continuous signal x(t) is sampled at discrete points to get a series [p. 7](../ISA305/W8/L7.pdf#page=7)

If a continuous process $x(t)$ is observed every $\Delta t$ seconds, write the sampled sequence as $x[n]=x(n\Delta t)$. The index $n$ counts observations. A forecast $s$ steps ahead corresponds to a physical time interval $s\Delta t$.

#### Problem of Predicting the Future 预测问题

> - $s$ is called the **horizon of prediction**. At beginning, let's predict just one time sample into the future, ⇒ $s=1$.
> - This is a function approximation problem. [p. 8](../ISA305/W8/L7.pdf#page=8)

$$
\hat x[t+s]=f\big(x[t],x[t-1],x[t-2],\ldots\big).
$$

> 1. Assume a generative model.
> 2. For every point $x[t_i]$ in the past, train the generative model with what preceded $t_i$ as the inputs and what followed $t_i$ as the desired.
> 3. Now run the model to predict $\hat{x}[t+s]$ from $(x[t],x[t-1],\cdots)$ [p. 8](../ISA305/W8/L7.pdf#page=8)

时间序列的相邻值可以相关。打乱顺序后，单个数值都还在，但“哪个值发生在另一个值之前”的信息丢失了。

#### Why Is It Difficult? 预测的困难

> - **Limited quantity of data** · observed data series sometimes too short to partition
> - **Noise** · erroneous data points
> - **Non-stationarity** · fundamentals change over time, nonstationary
> - **Forecasting method selection** · statistics, artificial intelligence [p. 10](../ISA305/W8/L7.pdf#page=10)

### WSS (Wide-Sense Stationarity) 广义平稳

> - Values of a time series at successive time indices are often correlated. Otherwise, prediction is impossible.
> - The statistical properties do not change with respect to time
> - WSS (wide-sense stationarity) random process
> - **The mean and autocovariance** do not vary with respect to time
> - **Variance is finite** for all times [p. 5](../ISA305/W8/L7.pdf#page=5)

第二个条件要固定时间差 $k$ 再移动起点 $t$。自协方差可以随 $k$ 改变。

$$
\mathbb E[X_t]=\mu,\qquad
\mathbb E[X_t^2]<\infty,\qquad
\operatorname{Cov}(X_t,X_{t+k})=\gamma(k).
$$

The covariance depends only on the lag $k$. In particular, $\operatorname{Var}(X_t)=\gamma(0)$ is finite and constant over time. Dependence between successive observations is compatible with WSS.

#### Worked Test 补充判断题

Let $\varepsilon_t$ be independent noise of mean 0 and variance $\sigma^2$. Put $X_t=\varepsilon_t+\tfrac12\varepsilon_{t-1}$.

$$
\begin{aligned}
\mathbb E[X_t]&=0,\\
\gamma(0)&=\sigma^2+\tfrac14\sigma^2=1.25\sigma^2,\\
\gamma(1)&=\operatorname{Cov}(\varepsilon_t+\tfrac12\varepsilon_{t-1},
\varepsilon_{t+1}+\tfrac12\varepsilon_t)=0.5\sigma^2.
\end{aligned}
$$

At $|k|>1$ the two expressions have no common noise term, so $\gamma(k)=0$. This process is WSS. Adding a deterministic linear trend, $Y_t=X_t+2t$, changes the mean to $2t$, violating the first condition.

平稳性说的是过程的统计性质，单条曲线仍然可以上下波动。非平稳时应检查趋势、季节变化或采集环境，不能直接假设历史规律一直适用。

### Time Series Prediction with ANN 神经网络预测

> Neural networks have been widely used as time series forecasters: most often these are feed-forward networks which employ **a sliding window** over the input sequence. [p. 10](../ISA305/W8/L7.pdf#page=10)

> - A number of adjoining data points of the time series (the input window $X_{t-s}, X_{t-s+1},\ldots,X_t$) are mapped to the interval $[0,1]$ and used as activations for the input of the input layer.
> - The size $s$ of the input window corresponds to the number of input units of the neural network. [p. 11](../ISA305/W8/L7.pdf#page=11)

> - In the forward path, the activations are propagated over hidden layers to output units. The error used for the BP training is computed by comparing the value of the output unit with the value of the time series at time $t+1$.
> - Training a MLP network with BP learning algorithm usually requires that all representations of the input set (called one epoch) are presented many times. [p. 11](../ISA305/W8/L7.pdf#page=11)

**Index check 下标核对** · 第 8 页的 $s$ 是预测步长，第 11 页用同一个字母表示窗口大小。第 11 页列出的 $X_{t-s}$ 到 $X_t$ 含首尾共有 $s+1$ 项。下例把输入个数写作 $w$，保留 $s$ 表示预测步长，以 $t$ 为最后一次观测。

$$
\mathbf u_t=[x[t-w+1],\ldots,x[t-1],x[t]]^\top,\qquad d_t=x[t+s].
$$

For a sequence indexed from 1 to $N$, valid end times are $w,w+1,\ldots,N-s$. With unit stride this gives

$$
N_{\rm pairs}=\max(0,N-w-s+1).
$$

#### Constructing the Training Set 补充例题

Take the sequence $(2,5,4,7,9,8)$, a width of 3 and a one-step horizon.

| Last index $t$ | Input window | Target $x[t+1]$ |
| ---: | --- | ---: |
| 3 | $(2,5,4)$ | 7 |
| 4 | $(5,4,7)$ | 9 |
| 5 | $(4,7,9)$ | 8 |

For $s=2$ the inputs are $(2,5,4)$ and $(5,4,7)$ with targets 9 and 8. A wider window changes the number of input units. A longer horizon changes which future value supplies the target.

**Scaling.** The lecture maps inputs to $[0,1]$. If the training minimum and maximum are 2 and 7, then $(2,5,4)$ becomes $(0,0.6,0.4)$. A later value 9 would map to 1.4 with those fixed statistics. Fitting on all future observations would reveal information about the test period.

**Validation.** Split by forecast time and check when the training labels become available. An observed value from the end of training may legitimately be input to the first test forecast. Randomly shuffling heavily overlapping windows can put future information into the fit.

### Sequence Learning 序列学习

> - Sometimes, we require our model to be sensitive to inputs that were presented some time ago.
> - Which applications need memory?
> - sequential input (e.g. language understanding, robot exploration, ...),
> - sequential output (e.g. speech, route planning, ...),
> - or combinations of the above. [p. 14](../ISA305/W8/L7.pdf#page=14)

> - MLP & RBF networks are **static networks**, i.e., they learn a mapping from a single input signal to a single output response for an arbitrary large number of pairs.
> - **Dynamic networks** learn a mapping from a single input signal to a sequence of response signals, for an arbitrary number of pairs (signal, sequence). [p. 15](../ISA305/W8/L7.pdf#page=15)

> To learn sequences we need to include some form of memory (short term memory) to the network. [p. 15](../ISA305/W8/L7.pdf#page=15)

> - We can introduce memory effects with two principal ways:
> - **Implicit**: e.g., Time lagged signal as input to a static network or as recurrent connections
> - **Explicit**: e.g., Temporal Backpropagation Method [p. 16](../ISA305/W8/L7.pdf#page=16)

#### Time Delayed Networks 时延网络

> - Signals can be **buffered externally** and presented at additional input nodes (input banks).
> - Time Delayed Networks illustrate the implicit representation approach for sequence learning, which combine **a static network** (e.g. MLP / RBF) with a memory structure. [p. 17](../ISA305/W8/L7.pdf#page=17)

#### Dynamical Neural Networks 动态神经网络

> - Recurrent networks are fundamentally different from feed forward networks in that they not only operate upon an input but also **a state**.
> - The ability of the net to reverberate and sustain activity can serve as **a working memory**. [p. 18](../ISA305/W8/L7.pdf#page=18)

> - At least one connection cycle
> - Activation can "reverberate", persist even with no input
> - System with memory
> - Mathematically, RNNs implement dynamical systems. [p. 19](../ISA305/W8/L7.pdf#page=19)

| Network | Where history is kept | What happens at the next step |
| --- | --- | --- |
| Ordinary MLP or RBF with only the current observation | No persistent internal state | Identical inputs give identical outputs for fixed weights. |
| Time-delay network | An external buffer of earlier inputs | Drop the oldest input, append the newest one and recompute the output. |
| Recurrent network | An internal state updated at each time step | The previous representation influences the next hidden activation. |

A fixed lag vector gives direct access to the exact observations in the window. A recurrent state is a learned summary, which may carry useful information over a longer interval but can discard details. The lecture discusses delayed inputs and recurrent connections as ways to supply memory. Backpropagation through time specifies how to train across temporal dependencies.

### Elman Network Elman 网络

> - Elman neural network was proposed by Jeffrey L. Elman, 1990.
> - It is a simple recurrent neural network [p. 20](../ISA305/W8/L7.pdf#page=20)

![An Elman network uses a delayed copy of the hidden activations](../ISA305/W8/image/L7/zh-p22.jpg)

> Elman network which typically distinguishes between **a state-output function** and **an input-state mapping**. [p. 21](../ISA305/W8/L7.pdf#page=21)

$$
y=F_w(z),\qquad z^t=F_v(z^{t-1},x).
$$

> where $y$ is the output, $x$ is the input and $z$ is the state. $t$ is an index in time. [p. 21](../ISA305/W8/L7.pdf#page=21)

> - In Elman net, the internal representations are now engaged in the next step as an additional input.
> - Note that all equations are the same as for the feed forward case. The only difference is that we have another set of weights (U) which feed activations from the hidden nodes to the hidden nodes. Importantly, **the feedback is delayed**. [p. 22](../ISA305/W8/L7.pdf#page=22)

#### Four Layers of Elman Network 四层结构

> - Input layer
> - Hidden layer forming internal representation
> - **Context layer** · The value of the context neuron is used as an extra input signal for all the neurons in the hidden layer **one time step later**. In an Elman network, the weights from the hidden layer to the context layer are **set to one and are fixed** because the values of the context neurons have to be copied exactly
> - Output layer linear combination [p. 23](../ISA305/W8/L7.pdf#page=23)

第 22 页展开隐层的 $net_j(t)$，框内是来自上一时刻的反馈。

$$
net_j(t)=\sum_i v_{ji} x_i(t)+\underbrace{\sum_h u_{jh}\, y_h(t-1)}_{\text{delayed feedback}}+\theta_j.
$$

下例用 $h_t$ 表示隐层状态 $z^t$，$c_t$ 表示上下文层刚复制来的值。$g$ 对应第 22 页输出层的激活函数，取恒等映射即可得到第 23 页的线性输出。

Use the letters from L7. $V$ maps external input to the hidden layer, $U$ maps context to hidden and $W$ maps hidden to output.

$$
\begin{aligned}
c_t&=h_{t-1},\\
h_t&=f(Vx_t+Uc_t+b_h),\\
y_t&=g(Wh_t+b_y).
\end{aligned}
$$

For input dimension $d$, hidden dimension $m$ and output dimension $p$, the trainable matrices have shapes $m\times d$, $m\times m$ and $p\times m$ respectively. The fixed copy operation adds no trainable parameters.

隐藏层到上下文层的复制边固定为 1。上下文层再连回隐藏层用的是可学习矩阵 $U$。两条路径作用不同，不能把整个循环矩阵都设成单位阵。

#### Learning Algorithm for Elman Network 学习算法

> - Elman network adopts BP algorithm
> - The error function: [p. 24](../ISA305/W8/L7.pdf#page=24)

$$
E=\sum_{k=1}^n [y(k)-d(k)]^2.
$$

> where $d(k)$ is the expected output (target) [p. 24](../ISA305/W8/L7.pdf#page=24)

#### Tracking the State 补充手算

Use one hidden unit, identity activations and zero biases so that $h_t=x_t+0.5h_{t-1}$, $y_t=h_t$. Take $h_0=0$ and inputs $(2,0,0)$.

| Time | $x_t$ | Context $c_t$ | Hidden calculation | Output |
| ---: | ---: | ---: | --- | ---: |
| 1 | 2 | 0 | $2+0.5(0)$ | 2 |
| 2 | 0 | 2 | $0+0.5(2)$ | 1 |
| 3 | 0 | 1 | $0+0.5(1)$ | 0.5 |

The last two inputs are identical. Their outputs differ because their contexts differ. Expanding the recurrence shows the contribution of each earlier observation,

$$
h_t=x_t+0.5x_{t-1}+0.5^2x_{t-2}+\cdots+0.5^th_0.
$$

If the targets are $(2,1,0)$, the squared-error **sum** on p. 24 is

$$
E=\sum_{t=1}^3(y_t-d_t)^2=0^2+0^2+0.5^2=0.25.
$$

The next lecture uses a factor of $1/2$ in each time-step loss. That convention would give 0.125 and halve the gradient. When starting an unrelated sequence, initialize the context for that sequence so that the previous example does not supply an unintended history.

<a id="quiz-w8-l7"></a>

### Self-check 补充自测 · Forecast Horizon · 窗口与预测时点

A sequence has 10 observations indexed from 1. Use four consecutive inputs, unit stride and a two-step horizon. Write the first and last training pairs. If labels through time 8 are available, how many pairs can be used for fitting?

<details><summary>Show answer · 展开答案与中文提示</summary>

The first pair is $(x_1,x_2,x_3,x_4)\mapsto x_6$. The last is $(x_5,x_6,x_7,x_8)\mapsto x_{10}$. There are five possible pairs, but only the three with targets $x_6,x_7,x_8$ have available labels.

预测步长从窗口最后一个观测算起。划分训练集时还要检查目标值何时可见。

</details>

<a id="w8-l8"></a>

## L8 Recurrent Neural Network 循环神经网络

[Lecture slides](../ISA305/W8/L8.pdf) · [逐页译文](../ISA305/W8/L8.md) · [Self-check](#quiz-w8-l8) · [Contents](#contents)

### RNN Architecture 循环神经网络

> - Feed forward networks
> - accept a fixed-sized vector as input
> - produce a fixed-sized vector as output
> - usually fixed amount of computational steps
> - Recurrent networks allow us to operate over sequences of vectors [p. 3](../ISA305/W8/L8.pdf#page=3)

> - RNNs are called recurrent because they perform the same task for every element of a sequence, with the output being depended on the **previous computations** (memory).
> - **hidden state s(t)**: memory of the network
> - a delay unit is introduced to hold activation until they are processed at the next step
> - two sources of input: **the present and the recent past**, which combine to determine how they respond to new data [p. 4](../ISA305/W8/L8.pdf#page=4)

> - RNN topologies range from **partly recurrent** to **fully recurrent**
> - partly recurrent is a layered network with distinct input and output layers where the recurrence is limited to the hidden layer
> - in fully recurrent networks each node gets inputs from all other nodes [p. 5](../ISA305/W8/L8.pdf#page=5)

#### Sequence Input and Sequence Output 输入输出组合

> - Vanilla mode of processing without RNN, from fixed-sized input to fixed-sized output (e.g. image classification).
> - **Sequence output** (e.g. image captioning takes an image and outputs a sentence of words).
> - **Sequence input** (e.g. sentiment analysis where a given sentence is classified as expressing positive or negative sentiment)
> - **Sequence input and sequence output** (e.g. machine translation: an RNN reads a sentence in English and then outputs a sentence in French).
> - **Synced sequence input and output** (e.g. video classification where we wish to label each frame of the video). [p. 6](../ISA305/W8/L8.pdf#page=6)

| Mapping | Output timing | Example |
| --- | --- | --- |
| One-to-one | One output for one input | Image classification |
| One-to-many | A sequence follows one input | Caption a picture |
| Many-to-one | One output after reading a sequence | Sentence sentiment |
| Many-to-many, delayed | Encode a sequence, then generate a new sequence | Translation |
| Many-to-many, aligned | One output per input position | Label each video frame |

### RNN Forward Pass 前向传播

> - The network input at time $t$:
> - The activation of hidden unit at time $t$:
> - The hidden to the output at time $t$:
> - The output of the network at time $t$ is: [p. 7](../ISA305/W8/L8.pdf#page=7)

$$
\begin{aligned}
a_h(t)&=Ux(t)+Ws(t-1), & s(t)&=f_h(a_h(t)),\\
a_o(t)&=Vs(t), & o(t)&=f_o(a_o(t)).
\end{aligned}
$$

| Path | L7 · Elman, p. 21 | L8 · RNN, p. 7 |
| --- | --- | --- |
| Input → hidden | $V$ | $U$ |
| Previous state → hidden | $U$ | $W$ |
| Hidden → output | $W$ | $V$ |

> If a network training sequence starts at time $t_0$ and ends at $t_1$, one possible choice of the total loss function is the **sum over time of the square error function** [p. 8](../ISA305/W8/L8.pdf#page=8)

$$
[e(t)]_k=[d(t)]_k-[o(t)]_k,\qquad E(t)=\frac12 e(t)^\top e(t),\qquad E_{total}=\sum_{t=t_0}^{t_1}E(t).
$$

#### Unfolding over Time 时间展开

> - The recurrent network can be converted into a feed forward network by **unfolding over time**
> - The above diagram shows a RNN being unrolled (or unfolded) into a full network. By unrolling we simply mean that we write out the network for the complete sequence. [p. 9](../ISA305/W8/L8.pdf#page=9)

![An RNN unfolded into a computation at each successive time](../ISA305/W8/image/L8/zh-p09.jpg)

> - In an unfolded RNN, recurrent weight is duplicated for arbitrary number of time steps
> - The above diagram has outputs at each time step, but depending on the task this may not be necessary. [p. 10](../ISA305/W8/L8.pdf#page=10)

> For example: when predicting the sentiment of a sentence we may only care about the final output, not the sentiment after each word. [p. 10](../ISA305/W8/L8.pdf#page=10)

沿时间展开之后，图上出现多个 $W$。每个位置使用同一份权重，反向传播时所有位置对这份权重的贡献都要相加。

### Back Propagation Through Time (BPTT) 随时间反向传播

> - BPTT learning algorithm is an extension of standard backpropagation that performs gradients descent on **an unfolded network**.
> - The gradient descent weight updates have **contributions from each time step**.
> - The errors have to be back-propagated through time as well as through the network
> - For recurrent networks, the loss function depends on the activation of the hidden layer through **its influence on the output layer** and through its influence on the hidden layer at the next step. [p. 11](../ISA305/W8/L8.pdf#page=11)

#### Gradient Calculation 补充推导

为便于求导，简写 $a_t=a_h(t)$，$z_t=a_o(t)$。把偏置也写出来，令 $b_h=b_o=0$ 就回到第 7 页。若只有部分时刻有监督信号，就用集合 $\mathcal T$ 记录这些时刻。

$$
\begin{aligned}
a_t&=Ux_t+Ws_{t-1}+b_h, & s_t&=f_h(a_t),\\
z_t&=Vs_t+b_o, & o_t&=f_o(z_t).
\end{aligned}
$$

The slide omits the biases, recovered by taking $b_h=b_o=0$. For input dimension $d$, hidden dimension $m$ and output dimension $p$, the three matrices contain $md+m^2+pm$ weights. Extending the sequence from 5 to 50 steps reuses those same parameters.

For squared error at supervised positions $\mathcal T$,

$$
E_t=\frac12(d_t-o_t)^\top(d_t-o_t),\qquad
E_{\rm total}=\sum_{t\in\mathcal T}E_t.
$$

Let $r_t=\partial E_{\rm total}/\partial z_t$ and $\delta_t=\partial E_{\rm total}/\partial a_t$. For elementwise activations,

$$
\begin{aligned}
r_t&=(o_t-d_t)\odot f_o'(z_t),\\
\delta_t&=(V^\top r_t+W^\top\delta_{t+1})\odot f_h'(a_t),\qquad\delta_{T+1}=0.
\end{aligned}
$$

Set $r_t=0$ at a position with no direct output loss. A future loss can still give a nonzero $\delta_t$. For a linear output $r_t=o_t-d_t$ at a supervised time.

$$
\frac{\partial E}{\partial W}=\sum_{t=1}^{T}\delta_t s_{t-1}^\top,\qquad
\frac{\partial E}{\partial U}=\sum_{t=1}^{T}\delta_t x_t^\top,\qquad
\frac{\partial E}{\partial V}=\sum_{t=1}^{T}r_t s_t^\top.
$$

#### One Weight Used Twice 补充手算

Use a scalar linear recurrence $s_t=x_t+ws_{t-1}$ with $s_0=0$, inputs $(1,0,0)$ and final target 0. Only the last state contributes to $E=s_3^2/2$.

$$
s_1=1,\quad s_2=w,\quad s_3=w^2,\quad E=\tfrac12w^4.
$$

At $w=0.5$, the states are $1,0.5,0.25$ and $E=0.03125$. Backpropagate in reverse order.

| Time | Gradient arriving at the state | Contribution to $\partial E/\partial w$ |
| ---: | --- | --- |
| 3 | $\delta_3=s_3=0.25$ | $\delta_3s_2=0.125$ |
| 2 | $\delta_2=w\delta_3=0.125$ | $\delta_2s_1=0.125$ |
| 1 | $\delta_1=w\delta_2=0.0625$ | $\delta_1s_0=0$ |

The sum is 0.25. Differentiating the expanded loss directly gives $2w^3=0.25$. With learning rate 0.1 the shared weight becomes $0.5-0.1(0.25)=0.475$.

如果只用最后一步的局部贡献会得到 0.125，刚好漏掉循环权重通过第二步产生的另一半影响。可以先把标量递推展开成多项式，再直接求导验算。

### Vanishing Gradients 梯度消失

> - RNNs trained with BPTT have difficulties learning **long-term dependencies** (e.g. dependencies between steps that are far apart) due to what is called the vanishing gradients problem.
> - Vanishing gradients can become too small for computers to work with or for networks to learn. [p. 12](../ISA305/W8/L8.pdf#page=12)

> - Sigmoid functions have derivatives of 0 at both ends
> - When this happens we say the corresponding neurons are **saturated**
> - Gradient contributions from “far away” steps become zero, and the state at those steps doesn’t contribute to what you are learning [p. 13](../ISA305/W8/L8.pdf#page=13)

这里的 *both ends* 指 sigmoid 曲线的饱和区，两端导数趋向于零。

#### Vanishing and Exploding Gradients 补充推导

For a tanh state,

$$
J_t=\frac{\partial s_t}{\partial s_{t-1}}=
\operatorname{diag}(1-s_t^2)W,\qquad
\frac{\partial s_T}{\partial s_k}=J_TJ_{T-1}\cdots J_{k+1}.
$$

The square on a state vector is elementwise. Backward propagation uses the corresponding transposed Jacobians. Products over many time steps can strongly decrease or amplify a signal.

- A scalar derivative of 0.5 repeated ten times gives $0.5^{10}\approx0.000977$.
- A scalar derivative of 2 repeated ten times gives $2^{10}=1024$.
- Sigmoid and tanh have small derivatives in saturated regions. This can weaken the influence of distant events.
- Gradient clipping caps a large update. Once a distant contribution has become tiny, clipping cannot recover it.

### LSTM Architecture 长短期记忆网络

> - LSTM was invented to solve the vanishing gradients problem.
> - LSTM maintain a more constant error flow in the back propagation process.
> - LSTM can handle large sequences that are linked remotely. [p. 14](../ISA305/W8/L8.pdf#page=14)

> - The basic unit in the hidden layer of an LSTM network is **a memory block**, it replaces the hidden unit in a traditional RNN.
> - A memory block contains one or more memory cell and **a pair of adaptive multiplicative gating units** which gates input and output to all cells in the block.
> - Memory blocks allow cells to share the same gates thus reducing the number of parameters. [p. 16](../ISA305/W8/L8.pdf#page=16)

![The candidate input, writing gate, cell state and reading gate in the early LSTM](../ISA305/W8/image/L8/zh-p17.jpg)

#### Input Gate, CEC and Output Gate 写入、保持与读出

> **input** · The layer decides which information from the input should be forwarded into the LSTM cell. [p. 18](../ISA305/W8/L8.pdf#page=18)

> - The input gate controls **write accesses** to memory cells.
> - This is realized by using the result of the squashing function σ as a factor which will be later multiplied by the squashed cell input z(t). [p. 19](../ISA305/W8/L8.pdf#page=19)

> - Each memory cell contains a node with a self-connected recurrent edge of **fixed weight one**, ensuring that the gradient can pass across many time steps without vanishing – which is called **CEC (constant error carousel)**
> - The CEC solves the vanishing error problem. In the absence of new input or error signals to the cell the CEC local error back flow remains constant, neither growing or decaying. [p. 20](../ISA305/W8/L8.pdf#page=20)

> - The output gate controls **read accesses** from memory cells.
> - This is realized by using the result of the squashing function σ as a factor which will be later multiplied by the squashed cell content h(c(t)). [p. 21](../ISA305/W8/L8.pdf#page=21)

> The value stored in the cell c(t) is squashed by function h, and whether this information gets output is decided by the output gate via o(t). [p. 22](../ISA305/W8/L8.pdf#page=22)

#### LSTM Forward Pass 前向计算

> The cell state $c$ is updated based on its current state and 3 inputs: $a_z$, $a_{in}$, $a_{out}$ [p. 23](../ISA305/W8/L8.pdf#page=23)

$$
\begin{aligned}
a_z(t)&=W_zx(t)+R_zy(t-1), & z(t)&=g(a_z(t)),\\
a_{in}(t)&=W_{in}x(t)+R_{in}y(t-1), & i(t)&=\sigma(a_{in}(t)),\\
c(t)&=z(t)\odot i(t)+c(t-1),\\
a_{out}(t)&=W_{out}x(t)+R_{out}y(t-1), & o(t)&=\sigma(a_{out}(t)),\\
y(t)&=h(c(t))\odot o(t).
\end{aligned}
$$

写入量为 $z(t)\odot i(t)$。输入门接近 0 时，几乎不写入新内容。输出门接近 0 时，记忆可以保留，外部却几乎读不到。

#### LSTM Backward Pass 反向传播

> - Errors arriving at cell outputs are propagated to the CEC
> - Errors can stay for a long time inside the CEC
> - This ensures non-decaying error
> - Can bridge time lags between input events and target signals [p. 24](../ISA305/W8/L8.pdf#page=24)

Here $\odot$ is elementwise multiplication. The direct path $c_{t-1}\to c_t$ has derivative 1. This is the **constant error carousel (CEC)**. A local signal following only that path can persist for many steps. The total gradient also includes paths through the gates and recurrent inputs.

#### Advantages and Limitations 优点与局限

> - Non-decaying error backpropagation.
> - For long time lag problems, LSTM can handle noise and continuous values.
> - No parameter fine tuning.
> - Memory for long time periods [p. 25](../ISA305/W8/L8.pdf#page=25)

> - This potential strength however, can contribute to a weakness: the cells states c(t) often tend to **grow linearly** during the presentation of a time series.
> - If we present a continuous input stream, the cell state may grow in unbounded fashion causing **saturation** of the output squashing function h(c(t)). [p. 26](../ISA305/W8/L8.pdf#page=26)

如果每一步都写入 $0.2$，旧状态完整保留，则 $c_T=c_0+0.2T$。这就是第 26 页图中的线性增长。

### Adding a Forget Gate 加入遗忘门

> - LSTM without forget gate (1997):
> - LSTM with forget gate (2000): [p. 27](../ISA305/W8/L8.pdf#page=27)

右图的旧状态经过遗忘门。沿用第 23 页记号改写为下标形式，便于和左图逐项比较。

$$
f_t=\sigma(W_fx_t+R_fy_{t-1}+b_f),\qquad
c_t=f_t\odot c_{t-1}+i_t\odot z_t,\qquad
y_t=o_t\odot\tanh(c_t).
$$

The direct retention path now contributes a factor $f_t$ per step. A value near 1 preserves information. A value near 0 clears most previous content. Over several steps, the direct factors multiply.

#### Same Inputs, Two Cells 补充对照计算

Let $c_{t-1}=0.8$, $i_t=0.2$, $z_t=-0.5$, $o_t=0.6$ and use tanh for the exposed content. Both architectures write $0.2(-0.5)=-0.1$.

| Architecture | New state $c_t$ | Exposed output $y_t$ |
| --- | --- | --- |
| Original CEC | $0.8-0.1=0.7$ | $0.6\tanh(0.7)=0.3626$ |
| With $f_t=0.75$ | $0.75(0.8)-0.1=0.5$ | $0.6\tanh(0.5)=0.2773$ |

看题图先找自循环边。边上写 1，就按原版直接保留旧状态。经过遗忘门才乘 $f_t$。$o_t$ 在前半讲普通 RNN 里指输出，在 LSTM 这一节则表示输出门，本节真正对外传出的量是 $y_t$。

<a id="quiz-w8-l8"></a>

### Self-check 补充自测 · Truncating BPTT · 截断后少了哪一项

In the scalar example $s_t=x_t+ws_{t-1}$ with $x=(1,0,0)$, $s_0=0$, $w=0.5$ and $E=s_3^2/2$, treat $s_2$ as a constant during the backward pass. What derivative remains?

<details><summary>Show answer · 展开答案与中文提示</summary>

The forward values are still $s_2=0.5$ and $s_3=0.25$. The remaining derivative is $s_3s_2=0.125$. Full BPTT also includes the route through $s_2$, worth $s_3ws_1=0.125$. The full derivative is therefore 0.25.

截断改变的是反向传播的路径。前向计算仍带着之前的状态，较早时刻的参数贡献却不再传回。

</details>

<a id="w9-l9"></a>

## L9 Introduction to Principal Component Analysis (PCA) 主成分分析

[Lecture slides](../ISA305/W9/L9.pdf) · [逐页译文](../ISA305/W9/L9.md) · [Self-check](#quiz-w9-l9) · [Contents](#contents)

### Eigenvalues and Eigenvectors 特征值与特征向量

> If $v$ is a **nonzero vector** and $\lambda$ is a number such that $Av=\lambda v$ then $v$ is said to be an eigenvector of $A$ with eigenvalue $\lambda$. [p. 2](../ISA305/W9/L9.pdf#page=2)

> - How many eigenvalues are there at most?
> - $Sv=\lambda v\Longleftrightarrow(S-\lambda I)v=0$ only has a non-zero solution if $\lvert S-\lambda I\rvert=0$ with at most $m$ distinct $\lambda$ values [p. 3](../ISA305/W9/L9.pdf#page=3)

> - For symmetric matrices, eigenvectors for **distinct eigenvalues** are **orthogonal**
> - All eigenvalues of a real symmetric matrix are real. [p. 4](../ISA305/W9/L9.pdf#page=4)

| Property | Consequence |
| --- | --- |
| Real symmetric matrix | Real eigenvalues and a complete orthonormal eigenbasis |
| Distinct eigenvalues of a symmetric matrix | Their eigenvectors are orthogonal. |
| Positive semidefinite matrix | $v^\top Sv\ge0$, so each eigenvalue is nonnegative. |
| Repeated eigenvalue | Any orthonormal basis of its eigenspace may be used. |

For a symmetric $S$, $v_i^\top Sv_j$ can be written as either $\lambda_jv_i^\top v_j$ or $\lambda_iv_i^\top v_j$. Their difference gives $(\lambda_i-\lambda_j)v_i^\top v_j=0$. Thus distinct eigenvalues force orthogonality.

#### Diagonal Decomposition 对角分解

> - Let $S\in\mathbb R^{m\times m}$ be a **square** matrix with $m$ **linearly independent eigenvectors**
> - Theorem: Exists an eigen decomposition
> - Columns of $U$ are eigenvectors of $S$
> - Diagonal elements of $\Lambda$ are eigenvalues of $S$ [p. 6](../ISA305/W9/L9.pdf#page=6)

$$
SU=U\Lambda,\qquad U^{-1}SU=\Lambda,\qquad S=U\Lambda U^{-1}.
$$

> - Theorem: If $S\in\mathbb R^{m\times m}$ is a symmetric matrix, there exists an eigen decomposition, where $Q$ is orthogonal: $S=Q\Lambda Q^\top$
> - $Q^{-1}=Q^\top$
> - Columns of $Q$ are normalized eigenvectors
> - Columns are orthogonal. [p. 10](../ISA305/W9/L9.pdf#page=10)

#### The Two-Dimensional Matrix from p. 5 二维特征对

$$
S=\begin{bmatrix}2&1\\1&2\end{bmatrix},\qquad
\det(S-\lambda I)=(2-\lambda)^2-1=(\lambda-3)(\lambda-1).
$$

> - The eigenvalues are 1 and 3 (nonnegative, real).
> - The eigenvectors are orthogonal (and real): [p. 5](../ISA305/W9/L9.pdf#page=5)

依课件顺序，$\lambda=1$ 时 $v_1+v_2=0$，$\lambda=3$ 时 $-v_1+v_2=0$。取 $(1,-1)^\top$ 和 $(1,1)^\top$，分别除以 $\sqrt 2$。

> Let’s divide $U$ (and multiply $U^{-1}$) by $\sqrt{2}$ [p. 9](../ISA305/W9/L9.pdf#page=9)

$$
S=Q\Lambda Q^\top=\begin{bmatrix}1/\sqrt2&1/\sqrt2\\-1/\sqrt2&1/\sqrt2\end{bmatrix}
\begin{bmatrix}1&0\\0&3\end{bmatrix}
\begin{bmatrix}1/\sqrt2&-1/\sqrt2\\1/\sqrt2&1/\sqrt2\end{bmatrix}.
$$

这里的列顺序与第 9 页相同。后面做 PCA 时会把最大特征值对应的列移到最前面，$\Lambda$ 中的次序要跟着换。

### Singular Value Decomposition 奇异值分解

> For an $m\times n$ matrix $A$ of rank $r$, there exists a factorization (Singular Value Decomposition = SVD) as follows: [p. 11](../ISA305/W9/L9.pdf#page=11)

$$
A=U\Sigma V^\top,\qquad \sigma_i=\sqrt{\lambda_i}.
$$

> - The columns of $U$ are orthogonal eigenvectors of $AA^\top$.
> - The columns of $V$ are orthogonal eigenvectors of $A^\top A$.
> - Eigenvalues $\lambda_1\ldots\lambda_r$ of $AA^\top$ are the eigenvalues of $A^\top A$. [p. 11](../ISA305/W9/L9.pdf#page=11)

| Matrix | Full shape | Interpretation |
| --- | --- | --- |
| $U$ | $m\times m$ | Orthonormal eigenvectors of $AA^\top$ |
| $\Sigma$ | $m\times n$ | Rectangular diagonal matrix with $r$ positive singular values |
| $V$ | $n\times n$ | Orthonormal eigenvectors of $A^\top A$ |

The nonzero eigenvalues of $A^\top A$ and $AA^\top$ coincide. If $A^\top A v_i=\sigma_i^2 v_i$ and $\sigma_i>0$, then $u_i=Av_i/\sigma_i$. This gives $Av_i=\sigma_i u_i$ and $A^\top u_i=\sigma_i v_i$.

#### Rectangular Example from p. 13 矩形矩阵例题

$$
A=\begin{bmatrix}1&-1\\0&1\\1&0\end{bmatrix},\qquad
A^\top A=\begin{bmatrix}2&-1\\-1&2\end{bmatrix}.
$$

> Thus $m=3$, $n=2$. Its SVD is [p. 13](../ISA305/W9/L9.pdf#page=13)

$$
A=\begin{bmatrix}0&2/\sqrt6&1/\sqrt3\\1/\sqrt2&-1/\sqrt6&1/\sqrt3\\1/\sqrt2&1/\sqrt6&-1/\sqrt3\end{bmatrix}
\begin{bmatrix}1&0\\0&\sqrt3\\0&0\end{bmatrix}
\begin{bmatrix}1/\sqrt2&1/\sqrt2\\1/\sqrt2&-1/\sqrt2\end{bmatrix}.
$$

**Check the columns 验算** · $A^\top A$ 的非对角元素是 $-1$，因此特征值 $1$ 对应相加方向，$3$ 对应相减方向。按 $u_i=Av_i/\sigma_i$ 核对前两列。

$$
\begin{aligned}
v_1&=(1,1)^\top/\sqrt2,&\sigma_1&=1,& u_1&=(0,1,1)^\top/\sqrt2,\\
v_2&=(1,-1)^\top/\sqrt2,&\sigma_2&=\sqrt3,& u_2&=(2,-1,1)^\top/\sqrt6.
\end{aligned}
$$

One possible third column is $u_3=(1,1,-1)^\top/\sqrt3$, perpendicular to both $u_1$ and $u_2$. Its corresponding row of $\Sigma$ is zero. The thin representation is

$$
A=u_1v_1^\top+\sqrt3\,u_2v_2^\top.
$$

若按大到小排列奇异值，两侧对应的奇异向量要一起换列。如果把 $v_i$ 改成相反数，也要同时改 $u_i$ 的符号才能重构同一个 $A$。

### Dimensionality Reduction 降维

> - One approach to deal with high dimensional data is by reducing their dimensionality.
> - Project high dimensional data onto a **lower dimensional subspace** using linear or non-linear transformations.
> - Linear transformations are simple to compute [p. 14](../ISA305/W9/L9.pdf#page=14)

### Principal Component Analysis (PCA) 主成分分析

> The goal of PCA is to reduce the dimensionality of the data while **retaining as much as possible of the variation present in the dataset**. [p. 17](../ISA305/W9/L9.pdf#page=17)

> - Find bases which has high variance in data
> - Encode data with small number of bases with low MSE
> - First PC is direction of **maximum variance**
> - Subsequent PCs are orthogonal to 1st PC and describe **maximum residual variance** [p. 18](../ISA305/W9/L9.pdf#page=18)

![Centred observations and the two directions of principal variation](../ISA305/W9/image/L9/zh-p20.jpg)

#### Maximizing the Projected Variance 最大化投影方差

> - Find q’s maximizing variance!!
> - It can be shown that variance is maximized when q is the principal component of R.
> - Principal component q can be obtained by eigenvector decomposition: [p. 19](../ISA305/W9/L9.pdf#page=19)

Let $x$ be a centred column vector, $\mathbb E[x]=0$, with covariance $R=\mathbb E[xx^\top]$. Its scalar projection onto a unit direction $q$ is $a=q^\top x$.

$$
\begin{aligned}
\operatorname{Var}(a)
&=\mathbb E[(q^\top x)^2]-(q^\top\mathbb E[x])^2\\
&=q^\top\mathbb E[xx^\top]q=q^\top Rq.
\end{aligned}
$$

**Lagrange multiplier 补充推导**

The constraint $q^\top q=1$ prevents the variance from being increased just by lengthening $q$. Introduce a Lagrange multiplier.

$$
\mathcal L(q,\lambda)=q^\top Rq-\lambda(q^\top q-1),
\qquad \frac{\partial\mathcal L}{\partial q}=2Rq-2\lambda q=0.
$$

Thus $Rq=\lambda q$, and the variance along this direction is $q^\top Rq=\lambda$. The maximum is the largest eigenvalue. Each subsequent principal direction maximizes the remaining variance subject to orthogonality to the earlier directions.

### From Observations to Scores 补充计算

Let $X$ contain $N$ observations in **rows** and $d$ variables in columns. Write $\mu$ for the vector of feature means, $X_c=X-\mathbf1\mu^\top$ and $Q_k=[q_1,\ldots,q_k]$.

| Step | Expression | Dimensions |
| --- | --- | --- |
| Sample covariance | $S=X_c^\top X_c/(N-1)$ | $d\times d$ |
| Directions | $Q_k$ | $d\times k$ |
| All scores | $Z=X_cQ_k$ | $N\times k$ |
| One column-vector observation | $z=Q_k^\top(x-\mu)$ | $k\times1$ |
| Reconstruction | $\hat x=\mu+Q_k z$ | $d\times1$ |

The lecture also uses a projection matrix whose directions are **rows**. That matrix equals $Q_k^\top$ in the notation above. Use dimensions to decide which side of the vector it multiplies.

#### Complete Projection Example 补充手算

Take three observations $(2,3),(2,0),(-1,0)$ and compare the two common covariance conventions. Their mean is $(1,1)$. Using the sample divisor $N-1=2$ gives

$$
X_c=\begin{bmatrix}1&2\\1&-1\\-2&-1\end{bmatrix},
\quad
S=\frac12\begin{bmatrix}6&3\\3&6\end{bmatrix}
=\begin{bmatrix}3&1.5\\1.5&3\end{bmatrix}.
$$

With the **population** divisor $N=3$, $R=X_c^\top X_c/3=\begin{bmatrix}2&1\\1&2\end{bmatrix}$. The sample and population eigenvalues are $(4.5,1.5)$ and $(3,1)$ respectively. Both conventions give the same principal directions and the same ratio $3/(3+1)=75\%$.

下面按方差从大到小排列，第一主轴对应第 9 页 $Q$ 的第二列。

$$
q_1=\frac1{\sqrt2}\begin{bmatrix}1\\1\end{bmatrix},\qquad
q_2=\frac1{\sqrt2}\begin{bmatrix}1\\-1\end{bmatrix}.
$$

For a new observation $x=(3,1)^\top$, retain only the leading direction.

$$
\begin{aligned}
x-\mu&=(2,0)^\top,\\
z_1&=q_1^\top(x-\mu)=\sqrt2,\\
\hat x&=\mu+q_1 z_1=(2,2)^\top,\\
\lVert x-\hat x\rVert^2&=1^2+(-1)^2=2.
\end{aligned}
$$

The residual is orthogonal to the retained direction. It has exactly the discarded score's squared magnitude, $z_2^2=2$. Changing $q_1$ to $-q_1$ flips the sign of $z_1$, leaving $q_1z_1$ unchanged.

### PCA via SVD 补充推导

If $X_c=U\Sigma V^\top$, then

$$
S=\frac{X_c^\top X_c}{N-1}
=V\frac{\Sigma^\top\Sigma}{N-1}V^\top.
$$

The right singular vectors give the principal directions, and the sample variances are $\sigma_i^2/(N-1)$. With $k$ components, the retained fraction is $\sum_{i=1}^k\lambda_i/\sum_i\lambda_i$. The total squared reconstruction error over centred training rows equals the sum of the discarded squared singular values.

### Advantage and Limitation 优点与局限

> - **Reduce the dimension of the original data** · reduce time consumption in the training process, and improve efficiency
> - **Discard some information of the original data** · if this information is noise [p. 22](../ISA305/W9/L9.pdf#page=22)

> - **Discard some information of the original data** · if the discarded information is important, it is not appropriate to apply PCA
> - **The meaning of the principal component** · PC or basis may not be interpretable
> - **Linear model of PCA** · not suitable for nonlinear problem
> - Assume first PC has higher importance [p. 23](../ISA305/W9/L9.pdf#page=23)

小方差方向有时是噪声，有时恰好是区分类别的方向。PCA 按方差排列主轴，计算时没有使用类别标签。

手算最后检查三点。中心化后每列和为零。单位主轴互相正交。所有特征值的和等于协方差矩阵的迹。

<a id="quiz-w9-l9"></a>

### Self-check 补充自测 · Reconstruction Error · 丢弃方向的代价

The three centred training observations have sample covariance eigenvalues 4.5 and 1.5. If only the first principal component is kept, what fraction of variance remains, and what is the total squared reconstruction error over the three observations?

<details><summary>Show answer · 展开答案与中文提示</summary>

The retained fraction is $4.5/(4.5+1.5)=75\%$. The discarded eigenvalue is a sample variance, so the **total** squared residual is $(3-1)(1.5)=3$. Averaging that squared residual over observations gives 1.

特征值是按协方差分母缩放过的方差。还原三行数据的总平方误差时，样本协方差需要乘回 $N-1$。

</details>

<a id="w10-l10"></a>

## L10 Unsupervised Learning 无监督学习

[Lecture slides](../ISA305/W10/L10.pdf) · [逐页译文](../ISA305/W10/L10.md) · [Self-check](#quiz-w10-l10) · [Contents](#contents)

### Unsupervised Learning 无监督学习

> Unsupervised learning discovers **significant features or patterns** in the input data through **general rules that operate locally** [p. 3](../ISA305/W10/L10.pdf#page=3)

### Hebbian Learning 赫布学习

> - **Hebbian principle** · When a neuron repeatedly excites another neuron, then the threshold of the latter neuron is decreased, or the synaptic weight between the neurons is increased, in effect increasing the likelihood of the second neuron to excite
> - There is **no desired or target signal** required in the Hebb rule, hence it is unsupervised learning [p. 4](../ISA305/W10/L10.pdf#page=4)

> Hebbian learning rule $\Delta w_{ji}=\eta y_jx_i$ [p. 4](../ISA305/W10/L10.pdf#page=4)

> - Consider the update of a single weight $w$ ($x$ and $y$ are the pre- and post-synaptic activities)
> - $w(n+1)=w(n)+\eta x(n)y(n)$
> - Hebbian learning is **intrinsically unstable**, unlike error-correction learning with BP algorithm [p. 5](../ISA305/W10/L10.pdf#page=5)

> - Consider a single linear neuron with $p$ inputs
> - $y=w^\top x=x^\top w$
> - The dot product can be written as $y=\lVert w\rVert\lVert x\rVert\cos(\alpha)$ [p. 6](../ISA305/W10/L10.pdf#page=6)

$$
\Delta w=\eta yx,\qquad
y=\lVert w\rVert\lVert x\rVert\cos\alpha.
$$

> - A network trained with Hebbian learning creates a **similarity measure (inner product)** in its input space according to the information contained in the weights
> - During operation, when the weights are fixed, a large output y signifies that the present input is "similar" to the inputs x that created the weights during training [p. 7](../ISA305/W10/L10.pdf#page=7)

**Instability 补充计算**

For fixed lengths the response is largest when the two vectors point in the same direction. With a linear output, increasing the weight length itself also increases future responses. For a scalar example with $x=2$, $y=2w$ and repeated presentations,

$$
w^{k+1}=w^k+4\eta w^k=(1+4\eta)w^k.
$$

For $\eta>0$ and a nonzero starting value, the magnitude grows geometrically. The issue is visible even with a single unchanging input.

### Oja's Rule 归一化赫布规则

> - The simple Hebbian rule causes the weights to increase (or decrease) without bounds
> - The weights need to be normalized to one as [p. 8](../ISA305/W10/L10.pdf#page=8)

$$
w'=\frac{w+\eta yx}{\lVert w+\eta yx\rVert}.
$$

> Oja proves that, for small $\eta\ll1$, the above normalization can be approximated as: [p. 8](../ISA305/W10/L10.pdf#page=8)

$$
w_{ji}(n+1)=w_{ji}(n)+\eta y_j(n)[x_i(n)-y_j(n)w_{ji}(n)].
$$

> - This is Oja’s rule, or **the normalized Hebbian rule**
> - It involves a ‘**forgetting term**’ that prevents the weights from growing without bounds [p. 8](../ISA305/W10/L10.pdf#page=8)

#### First-Order Approximation 补充推导

For $\lVert w\rVert=1$ and $y=w^\top x$, the squared denominator is

$$
\lVert w+\eta yx\rVert^2=1+2\eta y^2+\eta^2y^2\lVert x\rVert^2.
$$

For small $\eta$, use $(1+u)^{-1/2}\approx1-u/2$ and keep first-order terms.

$$
\begin{aligned}
w'&\approx(w+\eta yx)(1-\eta y^2)\\
&\approx w+\eta yx-\eta y^2w,\\
\boxed{\Delta w}&=\eta y(x-yw).
\end{aligned}
$$

The first term strengthens a correlation. The second is a weight-dependent forgetting term. For a unit vector, $w^\top\Delta w=\eta y(y-y)=0$. The first-order change is perpendicular to $w$.

#### Hebb, Exact Normalization and Oja 补充计算

For $w=(1,0)^\top$, $x=(2,1)^\top$ and $\eta=0.1$, the output is $y=2$.

| Rule | Calculation | Next weights |
| --- | --- | --- |
| Hebb | $(1,0)+0.2(2,1)$ | $(1.4,0.2)$ |
| Exact normalization | $(1.4,0.2)/\sqrt{1.4^2+0.2^2}$ | $(0.98995,0.14142)$ |
| Oja | $(1,0)+0.2[(2,1)-2(1,0)]$ | $(1,0.2)$ |

The Oja result has norm $\sqrt{1.04}\approx1.0198$. It approximates normalization for small steps. It does not enforce exact unit length after every update.

#### Why a Principal Component? 为什么能学到主方向

> - It has been proved that using Lyapunov function analysis, Oja’s rule converges asymptotically, unlike Hebbian rule which is unstable
> - Oja’s rule creates a **principal component** in the input space as the weight vector when applied to a single neuron [p. 9](../ISA305/W10/L10.pdf#page=9)

For centred inputs with covariance $R=\mathbb E[xx^\top]$, treating the current $w$ as fixed gives

$$
\mathbb E[\Delta w\mid w]=\eta\left(Rw-(w^\top Rw)w\right).
$$

At a nonzero stationary direction with unit norm, $Rw=(w^\top Rw)w$. This is an eigenvector equation. Under suitable learning rates, a distinct largest eigenvalue and a nondegenerate start, the leading direction is the stable solution up to sign.

#### Deflation Method 消去法

> - How to find the projection onto orthogonal direction?
> - Deflation method: subtract the principal component from the input
> - Oja’s rule can be extended to extract multiple principal components [p. 11](../ISA305/W10/L10.pdf#page=11)

> - Assume that the first component is already obtained, compute the projection of the first eigenvector on the input
> - Generate the modified input as [p. 12](../ISA305/W10/L10.pdf#page=12)

$$
y=w_1^\top x,\qquad \hat{x}=x-w_1y=x-w_1w_1^\top x.
$$

> Repeat Oja’s rule on the modified data [p. 12](../ISA305/W10/L10.pdf#page=12)

把修改后的输入 $\hat{x}$ 记为 $x_\perp$，检查它是否与第一条主轴正交。

$$
x_{\perp}=x-w_1(w_1^\top x),\qquad
w_1^\top x_{\perp}=0.
$$

Train another unit on the residuals to seek the next direction. With $w_1=(1,1)^\top/\sqrt2$ and $x=(3,1)^\top$, the score is $2\sqrt2$, the projected vector is $(2,2)^\top$ and the residual is $(1,-1)^\top$.

减掉的是主轴方向上的投影向量。$w_1^\top x$ 是一个标量，只有再乘 $w_1$ 才能与输入向量相减。

### PCA in Neural Networks 神经网络中的 PCA

> - Train using auto-associative output: $e=x-y$
> - $W_L$ spans the subspace of the first $m$ principal eigenvectors. [p. 13](../ISA305/W10/L10.pdf#page=13)

> - Try to make the output be the same as the input in a network with a **central bottleneck**.
> - The activities of the hidden units in the bottleneck form an **efficient code**.
> - The bottleneck does not have room for redundant features. [p. 14](../ISA305/W10/L10.pdf#page=14)

> - Back-propagation algorithm can be used for unsupervised learning to discover significant features that characterise input patterns.
> - This can be achieved by learning the **identity mapping**, passing the data through a bottleneck: auto-encoders [p. 15](../ISA305/W10/L10.pdf#page=15)

A bottleneck of $m<d$ units limits the representation. With centred data, linear maps and squared loss, a globally optimal rank-$m$ reconstruction can project onto the leading PCA subspace. Its code coordinates need not be the individual principal scores. A change of code basis can be undone in the decoder.

### Auto-encoders 自编码器

> - An Auto**encoder** is a feedforward neural network that learns to **predict the input itself** in the output.
> - The input-to-hidden part corresponds to an encoder
> - The hidden-to-output part corresponds to a **decoder**. [p. 16](../ISA305/W10/L10.pdf#page=16)

![Encoder, low-dimensional code and decoder](../ISA305/W10/image/L10/zh-p16.jpg)

$$
h=f(W_1x+b_1),\qquad
\hat x=g(W_2h+b_2),\qquad
L=\lVert x-\hat x\rVert^2.
$$

> A deep auto-encoder is constructed by extending the encoder and decoder of autoencoder with **multiple hidden layers**. [p. 18](../ISA305/W10/L10.pdf#page=18)

> By adding **stochastic noise**, it can force auto-encoder to learn more robust features. [p. 19](../ISA305/W10/L10.pdf#page=19)

| Variant | Network input | Reconstruction target | Main idea |
| --- | --- | --- | --- |
| Basic | $x$ | $x$ | Compress through a bottleneck. |
| Deep | $x$ | $x$ | Learn a sequence of encodings and decodings. |
| Denoising | Corrupted $\tilde x$ | Clean $x$ | Recover stable structure from a disturbed input. |

For the denoising example on p. 19, the reconstruction term is evaluated against the clean input and the weight matrices also receive a penalty.

$$
h^{(\ell)}=\sigma(W_1\tilde{x}^{(\ell)}+b_1),\qquad \hat x^{(\ell)}=\sigma(W_2 h^{(\ell)}+b_2).
$$

$$
L=\sum_e\lVert x_e-\hat x_e\rVert^2+
\lambda(\lVert W_1\rVert_F^2+\lVert W_2\rVert_F^2).
$$

没有外部类别标签，也能用反向传播。这里的误差信号来自重构目标。去噪时如果把带噪输入同时当目标，训练目的就变成复现噪声。

> - This encoding retains the maximum amount of information about the input in a smaller dimensional space such that the input can be reconstructed.
> - Auto-encoder networks can be used for dimensionality reduction, compression, etc. [p. 20](../ISA305/W10/L10.pdf#page=20)

### Clustering Revisit 聚类回顾

> - Clustering analysis is the process of grouping a set of data into clusters
> - A cluster is a collection of data points where each observation is
> - Similar to other observations in the same cluster;
> - Dissimilar to observations in other clusters [p. 22](../ISA305/W10/L10.pdf#page=22)

> Clustering is unsupervised. There are no category labels and other information about the source of data. [p. 23](../ISA305/W10/L10.pdf#page=23)

> The k-means algorithm partitions the data into k mutually exclusive clusters [p. 24](../ISA305/W10/L10.pdf#page=24)

> Objective: minimize the sum of squared distance to its “representative object” in each cluster [p. 25](../ISA305/W10/L10.pdf#page=25)

> - Minimizing intra-cluster variance
> - Maximizing inter-cluster variance [p. 26](../ISA305/W10/L10.pdf#page=26)

### Unsupervised Competitive Learning 无监督竞争学习

> - In Hebbian networks, all neurons can “fire” at the same time
> - Competitive learning means that **only a single neuron** from each group fires at each time step
> - Output units compete with one another. These are **winner-takes-all (WTA)** units [p. 29](../ISA305/W10/L10.pdf#page=29)

> Easiest way to realize WTA: have an external, central arbitrator (a program) to decide the winner by comparing the current outputs of the competitors (**break the tie arbitrarily**) [p. 33](../ISA305/W10/L10.pdf#page=33)

#### Simple Competitive Learning (SCL) 简单竞争学习

> - initialize K prototype vectors
> - present a single example
> - identify the closest prototype, i.e., the so-called winner
> - move the winner even closer towards the example [p. 34](../ISA305/W10/L10.pdf#page=34)

> Winner = output node whose incoming weights are the **shortest Euclidean distance** from the input vector [p. 35](../ISA305/W10/L10.pdf#page=35)

把胜出单元 $j^*$ 记为 $c$。只有 $y_c=1$，其余 $y_j=0$。

$$
c=\arg\min_j\lVert x-w_j\rVert,\quad
y_j=\mathbf1[j=c],\quad
w_j'=w_j+\eta y_j(x-w_j).
$$

The winner moves a fraction $\eta$ of the way toward the sample. For $0<\eta<1$, the new distance to that sample is $(1-\eta)\lVert x-w_c\rVert$. All other prototypes remain unchanged.

**When can we maximize the dot product?**

$$
\lVert x-w_j\rVert^2=\lVert x\rVert^2+\lVert w_j\rVert^2-2w_j^\top x.
$$

For a fixed input and equal prototype norms the first two terms are constant across units. Without that condition the choices can differ. For $x=1$ and prototypes 1 and 10, distance selects 1 while the larger dot product selects 10.

### SCL Examples 竞争学习逐步计算

> - 6 Cases:
> - Learning Rate: 0.5
> - Initial Randomly-Generated Weight Vectors: [p. 40](../ISA305/W10/L10.pdf#page=40)

$$
w_1=(0.14,0.75,0.71),\quad
w_2=(0.99,0.51,0.37),\quad
w_3=(0.73,0.81,0.87).
$$

For $x_1=(0,1,1)$ the distances are

$$
d_1=\sqrt{0.14^2+0.25^2+0.29^2}=0.4077,\qquad
d_2=1.2717,\qquad d_3=0.7654.
$$

Unit 1 wins. Its new location is the midpoint $\tfrac12(w_1+x_1)=(0.070,0.875,0.855)$. Use this new location when processing $x_2$.

| Step | Input | Winner | Distance before update | Updated winning prototype |
| ---: | --- | ---: | ---: | --- |
| 1 | $(0,1,1)$ | 1 | 0.4077 | $(0.070,0.875,0.855)$ |
| 2 | $(1,1,0.5)$ | 3 | 0.4959 | $(0.865,0.905,0.685)$ |
| 3 | $(0.2,0.2,0.2)$ | 2 | 0.8655 | $(0.595,0.355,0.285)$ |
| 4 | $(0.5,0.5,0.5)$ | 2 | 0.2762 | $(0.5475,0.4275,0.3925)$ |
| 5 | $(0.4,0.6,0.5)$ | 2 | 0.2511 | $(0.47375,0.51375,0.44625)$ |
| 6 | $(0,0,0)$ | 2 | 0.8292 | $(0.236875,0.256875,0.223125)$ |

> - Clusters after epoch 1:
> - Weight vector # 1: [ 0.07 0.87 0.85 ]
> - Weight vector # 2: [ 0.24 0.26 0.22 ]
> - Weight vector # 3: [ 0.87 0.90 0.69 ]
> - Weight Vectors after epoch 2: [ 0.03 0.94 0.93 ] [ 0.19 0.24 0.21 ] [ 0.93 0.95 0.59 ]
> - Clusters after epoch 2: unchanged. [p. 42](../ISA305/W10/L10.pdf#page=42)

A second pass in the same order gives the same winners and final prototypes approximately $(0.035,0.9375,0.9275)$, $(0.1898,0.2411,0.2139)$ and $(0.9325,0.9525,0.5925)$. The memberships are stable while the coordinates still move.

这里从课件显示的两位小数初值重新计算，中途保留精度。课件表格展示的最后一位可能不同。第 2 步尤其容易选错，原型 3 的距离 0.4959 略小于原型 2 的 0.5071。

> - Run same case twice, but with different initial randomly-generated weight vectors.
> - The clusters formed are **highly sensitive to the initial weight vectors**. [p. 43](../ISA305/W10/L10.pdf#page=43)

### Enforcing Fairer Competition 更公平的竞争

> - Initial position of weight vector of an output unit may be in region with few (if any) patterns
> - Some units may never or rarely become a winner, and so weight vector may not be updated, thus preventing it finding richer part of pattern space
> - →**DEAD UNIT** [p. 38](../ISA305/W10/L10.pdf#page=38)

#### Leaky Learning 泄漏学习

> - Modify weights of both winning and losing units but at different learning rates
> - which has the effect of slowly moving losing units towards denser regions pattern space. [p. 39](../ISA305/W10/L10.pdf#page=39)

Leaky learning moves losers towards a sample at a much smaller rate. For $0<\eta_L\ll\eta_w$,

$$
w_j'=w_j+
\begin{cases}
\eta_w(x-w_j),&j=c,\\
\eta_L(x-w_j),&j\ne c.
\end{cases}
$$

This gives a distant prototype a chance to approach a populated region. Excessive movement of all units would reduce specialization.

### Maxnet 侧向抑制

> - **Lateral inhibition** · output of each node feeds to others through inhibitory connections (with negative weights)
> - A specific competitive net that performs Winner Take All (WTA) competition is the Maxnet [p. 46](../ISA305/W10/L10.pdf#page=46)

> - Competition: iterative process until the net stabilizes (at most one node with positive activation)
> - $0<\varepsilon<1/m$, where $m$ is the # of competitors
> - $\varepsilon$ too small: takes too long to converge
> - $\varepsilon$ too big: may suppress the entire network (no winner) [p. 48](../ISA305/W10/L10.pdf#page=48)

**Maxnet** uses excitatory self-connections and inhibitory connections between different units. With self-weight $\theta$ and off-diagonal weight $-\varepsilon$, update all activations from the same previous vector.

$$
a_i^{t+1}=\max\left(0,\theta a_i^t-\varepsilon\sum_{j\ne i}a_j^t\right).
$$

**Worked example 补充例题.** For $\theta=1$, $m=3$ and $\varepsilon=0.2<1/m$, begin at $(0.9,0.6,0.3)$.

| Round | $a_1$ | $a_2$ | $a_3$ |
| ---: | ---: | ---: | ---: |
| 0 | 0.9 | 0.6 | 0.3 |
| 1 | 0.72 | 0.36 | 0 |
| 2 | 0.648 | 0.216 | 0 |
| 3 | 0.6048 | 0.0864 | 0 |
| 4 | 0.58752 | 0 | 0 |

The first unit survives. The calculation assumes a unique largest initial activation. Symmetry can preserve a tie unless another rule breaks it.

### Mexican Hat Network 墨西哥帽网络

> - **close neighbors**: cooperative (mutually excitatory , w > 0)
> - **distant neighbors**: competitive (mutually inhibitory, w < 0)
> - **too far away neighbors**: irrelevant (w = 0)
> - Need a definition of distance (neighborhood):
> - one dimensional: ordering by index (1,2,...n)
> - two dimensional: lattice [p. 50](../ISA305/W10/L10.pdf#page=50)

> - activation function
> - ramp function [p. 52](../ISA305/W10/L10.pdf#page=52)

令 $d=\mathrm{distance}(i,j)$，$M$ 表示斜坡函数的上限。第 52 页例子据此写成

$$
w_{ij}=\begin{cases} c_1&d<k,\\ c_2&d=k,\\ c_3&d>k,\end{cases}
\quad 0<c_2<c_1,\quad c_3\leq0,\qquad f(x)=\min(M,\max(0,x)).
$$

### Vector Quantization 向量量化

> - categorize a given set of input vectors into M classes using competitive learning algorithms
> - represent any vector just by the class into which it falls
> - Important application of competitive learning (esp. in data compression)
> - set of M units represent set of prototype vectors: **CODEBOOK**
> - new pattern x is assigned to a class based on its closeness to a prototype vector using **Euclidean distances** [p. 53](../ISA305/W10/L10.pdf#page=53)

> - K-means can be used to construct the codebook
> - Often, the nearest-neighbor function [p. 54](../ISA305/W10/L10.pdf#page=54)

$$
q(x)=m_{c(x)},\qquad
c(x)=\arg\min_j\lVert x-m_j\rVert^2.
$$

With a shared codebook of 256 entries, one fixed-length index uses 8 bits per input vector. The decoder looks up the prototype. The squared approximation error is $\lVert x-q(x)\rVert^2$. More prototypes can lower distortion but require a larger codebook and potentially more bits per index.

> A Voronoi diagram is a partitioning of a plane into regions based on distance to points in a specific subset of the plane. For each seed there is a corresponding region consisting of all points closer to that seed than to any other. These regions are called **Voronoi cells**. [p. 55](../ISA305/W10/L10.pdf#page=55)

<a id="quiz-w10-l10"></a>

### Self-check 补充自测 · One More Oja Update · 归一化修正项

Set $w=(1,0)^\top$, $x=(2,0)^\top$ and $\eta=0.1$. Compare one Hebbian update with one Oja update. Why do their lengths differ?

<details><summary>Show answer · 展开答案与中文提示</summary>

Here $y=2$. Hebb adds $0.1(2)(2,0)^\top$, yielding $(1.4,0)^\top$. Oja adds $\eta y(x-yw)=0$, leaving $(1,0)^\top$. All of this input already lies along the unit weight direction, so the growth term is exactly cancelled.

先求 $yw$ 再做向量减法。输入与单位权重平行时，Oja 的修正项恰好抵消这次纯粹的长度增长。

</details>

<a id="w11-l11"></a>

## L11 Self-Organizing Feature Map 自组织特征映射

[Lecture slides](../ISA305/W11/L11.pdf) · [逐页译文](../ISA305/W11/L11.md) · [Self-check](#quiz-w11-l11) · [Contents](#contents)

### Feature Maps 特征映射

> - Result of the brain’s self-organization
> - formation of feature maps in the brain that have a **linear or planar topology** (that is, they extend in one or two dimensions)
> - **tonotopic map** - sound frequencies are spatially mapped into regions of the cortex in an orderly progression from low to high frequencies.
> - **retinotopic map** - visual field is mapped in the visual cortex with higher resolution for the centre of the visual field [p. 4](../ISA305/W11/L11.pdf#page=4)

> somatosensory map - mapping of touch [p. 4](../ISA305/W11/L11.pdf#page=4)

> - The brain maps the external multidimensional representation of the world into a similar 1 or 2 dimensional internal representation.
> - That is, the brain processes the external signals in a **topology-preserving** way. [p. 5](../ISA305/W11/L11.pdf#page=5)

### Topographic Maps 拓扑映射

> - Extend the ideas of competitive learning to incorporate the neighborhood around inputs and neurons
> - We want a nonlinear transformation of input pattern space onto output feature space which **preserves neighbourhood relationship** between the inputs
> - A feature map where **nearby neurons respond to similar inputs** [p. 6](../ISA305/W11/L11.pdf#page=6)

> Spatial locations are indicative of the intrinsic statistical features of the input patterns: i.e., **close in the input close in the output** [p. 8](../ISA305/W11/L11.pdf#page=8)

> **Activity-based self-organization (von der Malsburg)** · Incorporation of competitive and cooperative mechanisms to generate feature maps using unsupervised learning networks [p. 9](../ISA305/W11/L11.pdf#page=9)

The earlier model of von der Malsburg combines Hebbian input connections with local excitation and more distant inhibition. The **Kohonen self-organizing map (SOM)** simplifies this idea into competition, cooperation and adaptation. It can map high-dimensional observations onto a one- or two-dimensional array.

> - Kohonen simplified this model and called it Kohonen’s self-organizing map (SOM) algorithm
> - more general as it can perform **dimensionality reduction**
> - SOM can be viewed as a vector quantization type algorithm [p. 11](../ISA305/W11/L11.pdf#page=11)

### Self-Organizing Map (SOM) 自组织映射

> - The idea in an SOM is to transform an input of **arbitrary dimension** into a **1 or 2 dimensional discrete map**
> - Again, 2 layers of neurons with all inputs connecting to each output. Output neurons are held in a one or (usually) 2D lattice, where **position in the lattice** defines the distance between the neurons [p. 14](../ISA305/W11/L11.pdf#page=14)

### Two Spaces, Two Distances 输入空间与网格空间

A map neuron $j$ has both a position $r_j$ on the grid and a prototype $w_j$ in the input space.

| Quantity | Space | What changes during training? |
| --- | --- | --- |
| $x\in\mathbb R^p$ | Input space | A new pattern is presented. |
| $w_j\in\mathbb R^p$ | Input space | The prototype moves towards selected observations. |
| $r_j$ | One- or two-dimensional lattice | The unit's grid location stays fixed. |
| $\lVert x-w_j\rVert$ | Feature distance | Determines the winner for this input. |
| $d_{jc}=\lVert r_j-r_c\rVert$ | Lateral or grid distance | Determines the neighbourhood around winner $c$. |

For a $6\times8$ map processing 20-dimensional inputs, there are 48 prototypes and $48(20)=960$ trainable prototype components. The two grid coordinates of each unit describe its location. They do not reduce its weight vector to length two.

### SOM Training Algorithm 自组织映射训练

> Once weights of net initialized, algorithm comprises 3 processes: [p. 15](../ISA305/W11/L11.pdf#page=15)

> 1. Competition
> 2. Cooperation
> 3. Synaptic Adaptation [p. 15](../ISA305/W11/L11.pdf#page=15)

> Competitive learning where winning ”spills over” to neighbors [p. 16](../ISA305/W11/L11.pdf#page=16)

> Grid: size and structure fixed a priori (most of the times, 2-dimensional grid are used) [p. 17](../ISA305/W11/L11.pdf#page=17)

#### 1. Competition 竞争

> Given an input pattern, outputs compete to see who is winner based on a **discriminant function** (e.g. similarity of input vector and weight vector) [p. 15](../ISA305/W11/L11.pdf#page=15)

> A continuous input space of activation patterns is mapped onto a discrete output space of neurons by a process of competition among the neurons in the network. [p. 18](../ISA305/W11/L11.pdf#page=18)

> - Initialization
> - Draw an input sample $x$
> - Winner neuron $j^*$ $\arg\max_j(w_j^\top x)=\arg\min_j(\lVert x-w_j\rVert)$
> - Update [p. 26](../ISA305/W11/L11.pdf#page=26)

用 $c$ 表示第 26 页的胜者 $j^*$。先在输入空间里求距离。

$$
c=\arg\min_j\lVert x-w_j\rVert^2.
$$

As in L10, maximizing $w_j^\top x$ gives the same winner if the prototypes have equal norms. Squared and unsquared Euclidean distances always order the candidates in the same way.

#### 2. Cooperation 合作

> Winning neuron determines spatial location of a **topological neighborhood** within which output neurons excited [p. 15](../ISA305/W11/L11.pdf#page=15)

> - “ The winning neuron locates the center of a topological neighborhood of cooperating neurons”
> - “ ... a neuron that is firing tends to excite the neurons in its immediate neighborhood more than those further away from it ...” [p. 19](../ISA305/W11/L11.pdf#page=19)

> - symmetric around the winning neuron and achieve its maximum value at the winning neuron
> - the amplitude decreases monotonically with the increasing **lateral distance** [p. 20](../ISA305/W11/L11.pdf#page=20)

> - The topological neighborhood $h_{j,i}$ shrinks with time
> - Neighbors of the winning node are also allowed to update, even if they are not close to winning! [p. 21](../ISA305/W11/L11.pdf#page=21)

$$
\sigma(t)=\sigma_0\exp(-t/\tau_1),\qquad h_{j,i}(t)=\exp\left(-\frac{d_{j,i}^2}{2\sigma^2(t)}\right).
$$

这里 $i$ 是胜者，后面的手算记作 $c$。$d_{j,c}$ 取网格距离，在平面直角坐标下可写作 $\lVert r_j-r_c\rVert$。

The winner has $h_{cc}=1$. Equally distant grid neighbours receive the same factor. Rectangular and hexagonal grids give different neighbourhoods.

![The winner at the centre of a Gaussian neighbourhood](../ISA305/W11/image/L11/zh-p20.jpg)

#### 3. Synaptic Adaptation 突触适应

> Excite neurons adapt weights so that value of discriminant function increases (a similar input would result in enhanced response from winner) [p. 15](../ISA305/W11/L11.pdf#page=15)

> Update the weights in relation to the inputs [p. 24](../ISA305/W11/L11.pdf#page=24)

$$
\boxed{w_j(t+1)=w_j(t)+\eta(t)h_{jc}(t)[x-w_j(t)]}.
$$

> Possible options: [p. 25](../ISA305/W11/L11.pdf#page=25)

$$
\eta(t)=-at+b,\qquad \eta(t)=\exp(-at)+b,\qquad \eta(t)=\frac{1}{at}+b.
$$

第 25 页列出三个备选方案，第三式只在 $at\ne0$ 时有定义。第 26 页小结采用 $\eta(t)=\eta_0\exp(-t/\tau_1)$。同一次更新内胜者不变，每个单元的实际步长为 $\eta(t)h_{jc}(t)$。

#### Neighborhood 邻域

> - **Large neighborhood** · Good global ordering · Bad local fit
> - **Small neighborhood** · Bad global ordering · Good local fit
> - By gradually shrinking the neighborhood we can get the best of both!
> - **Ordering phase** (large neighborhood)
> - **Convergence phase** (small neighborhood) [p. 22](../ISA305/W11/L11.pdf#page=22)

> Using a planar array of neurons with **rectangular or hexagonal** neighborhoods, an input vector x is applied simultaneously to all nodes. [p. 23](../ISA305/W11/L11.pdf#page=23)

早期的宽邻域让较大范围的神经元一起移动，有利于形成全局顺序。后期减小邻域和学习率，减少相邻原型之间的干扰，细调各自代表的样本。学习率与邻域宽度分别控制移动幅度和参与范围。

### One Complete SOM Update 补充例题

Consider three units on a line with grid locations $r=(0,1,2)$ and scalar prototypes $w=(3,1,8)$. Present $x=4$ with $\eta=0.5$ and $\sigma=1$.

**Step 1.** The input distances are $|4-3|=1$, $|4-1|=3$ and $|4-8|=4$. Unit 1 wins.

**Step 2.** From grid location 0, the lateral distances are 0, 1 and 2. The Gaussian factors are $1,e^{-1/2},e^{-2}$.

**Step 3.** Apply the correction to every prototype.

| Unit | Old $w_j$ | Grid distance | $\eta h_{jc}$ | New prototype |
| --- | ---: | ---: | ---: | --- |
| 1 | 3 | 0 | 0.5000 | $3+0.5(4-3)=3.5000$ |
| 2 | 1 | 1 | 0.3033 | $1+0.5e^{-1/2}(4-1)=1.9098$ |
| 3 | 8 | 2 | 0.0677 | $8+0.5e^{-2}(4-8)=7.7293$ |

Every unit moves towards 4. Unit 2 travels farther in absolute terms than the winner because its original error is larger. The **fraction** of the gap closed is largest for the winner.

第 2 个原型离输入值的距离为 3，在网格上离胜者只有 1。前者进入 $x-w_j$，后者进入指数函数。若误用 3 计算邻域，邻居移动量就会小很多。

#### Effect of Neighbourhood Width 邻域宽度

For the neighbour one grid step away, reducing $\sigma$ from 1 to 0.5 changes $h$ from $e^{-1/2}\approx0.607$ to $e^{-2}\approx0.135$. The winner's factor remains 1. As $\sigma$ approaches zero, only the winning unit receives a substantial update. This approaches simple winner-only competitive learning.

### Property of SOM 自组织映射的性质

> - Approximate the input space
> - Topological ordering
> - Density matching
> - Feature selection (features of the underlying distribution) [p. 27](../ISA305/W11/L11.pdf#page=27)

- **Approximate the input space.** Each prototype can reconstruct the observations assigned to its region.
- **Topological ordering.** Adjacent grid units should respond to similar patterns. Check for neighbouring observations assigned to widely separated parts of the grid.
- **Density matching.** More frequently represented regions can attract more prototypes.
- **Feature selection.** Patterns in the prototype components show which input properties tend to vary together.

A low reconstruction error alone does not guarantee a well-ordered map. Permuting the locations of a fixed set of prototypes leaves nearest-prototype errors unchanged while destroying a meaningful neighbourhood arrangement.

### Vector Quantization and Voronoi Regions 向量量化

> - In VQ techniques, a number of local Voronoi centers are formed to represent input vectors.
> - For a set of $M$ reference vectors, $\{w_1,\ldots,w_M\}$, an input vector $x$ is considered being best matched by $w_k$ in the sense that an appropriately defined distortion measure such as the squared Euclidean distance $\lVert x-w_k\rVert^2$ is minimal. [p. 30](../ISA305/W11/L11.pdf#page=30)

> - The collection of possible reference vectors is called the **codebook** of the quantizer, and its members are called **code vectors**.
> - The SOM algorithm provides an approximation method for computing the Voronoi vectors in unsupervised manner. [p. 31](../ISA305/W11/L11.pdf#page=31)

Each reference vector $w_k$ defines a cell

$$
V_k=\{x:\lVert x-w_k\rVert\le\lVert x-w_\ell\rVert
\text{ for every }\ell\}.
$$

For two prototypes $a$ and $b$, expand $\lVert x-a\rVert^2=\lVert x-b\rVert^2$ to obtain

$$
2(b-a)^\top x=\lVert b\rVert^2-\lVert a\rVert^2.
$$

The boundary is the perpendicular bisector of the two prototypes. In one dimension, positions 2 and 8 give a boundary at 5. Moving a prototype during learning therefore also moves the decision boundary.

### Learning Vector Quantizer (LVQ) 有监督的原型调整

> LVQ is a **supervised learning technique** that uses **class information** to move the Voronoi vectors slightly, so as to improve the quality of the classifier decision regions. [p. 32](../ISA305/W11/L11.pdf#page=32)

#### LVQ1 · Update the Winner

> - An input vector x is picked at random from the input space.
> - If the class labels of the input vector x and a Voronoi vector w **agree**, the Voronoi vector w is moved in the direction of the input vector x.
> - If the class labels of the input vector x and the Voronoi vector w **disagree**, the Voronoi vector w is moved away from the input vector x. [p. 33](../ISA305/W11/L11.pdf#page=33)

$$
w_c'=
\begin{cases}
w_c+\eta(x-w_c),&\text{same class},\\
w_c-\eta(x-w_c),&\text{different class}.
\end{cases}
$$

Let $x=5$, $w_c=3$ and $\eta=0.2$. A correctly labelled winner moves to 3.4 and the distance shrinks from 2 to 1.6. A wrongly labelled winner moves to 2.6 and the distance grows to 2.4. The losing prototypes stay fixed.

#### LVQ2 · A Correct and an Incorrect Prototype

> - Initialize prototype vectors (for different classes)
> - Present a single example
> - Identify **closest correct** and **closest wrong** prototypes
> - Move the corresponding winner towards / away from the example [p. 34](../ISA305/W11/L11.pdf#page=34)

同一个样本触发两次调整。同类中最近的原型靠近样本，异类中最近的原型远离样本。

**Worked example 补充例题.** A point $x=4$ has class A. Its nearest class-A representative is at 2 and the nearest class-B representative is at 5. With $\eta=0.2$,

$$
w_A'=2+0.2(4-2)=2.4,\qquad
w_B'=5-0.2(4-5)=5.2.
$$

The midpoint shifts from 3.5 to 3.8. The sample is still on the class-B side after one step. The update moves the boundary in the intended direction without guaranteeing immediate correction.

#### LVQ Discussion 停止条件与优缺点

> - **Stopping criteria** · Codebook vectors have stabilized
> - Or maximum number of epochs has been reached
> - **Advantages** · Appear plausible, intuitive, flexible
> - Fast and easy to implement
> - Frequently applied in a variety of problems involving the classification of structured data
> - **Disadvantages** · Not stable for overlapping classes
> - Very sensitive to initialization [p. 35](../ISA305/W11/L11.pdf#page=35)

| Method | Teacher labels | Units updated |
| --- | --- | --- |
| Simple competitive learning | No | Only the closest prototype |
| SOM | No | Winner and grid neighbours, scaled by neighbourhood strength |
| LVQ1 | Yes | The winner, towards or away from the sample |
| LVQ2 as presented | Yes | Nearest correct prototype towards and nearest incorrect prototype away |

<a id="quiz-w11-l11"></a>

### Self-check 补充自测 · Grid Neighbours and Labels · 对照 SOM 与 LVQ

An input of class A lies at 4. The nearest prototype is B at 5, and an A prototype lies at 2. With $\eta=0.2$, where does the winning B prototype move in a SOM and in LVQ1? Use a SOM neighbourhood factor of 1 for the winner.

<details><summary>Show answer · 展开答案与中文提示</summary>

The SOM moves the winner towards the input, giving $5+0.2(4-5)=4.8$. LVQ1 uses the class mismatch to move the winning prototype away, giving $5-0.2(4-5)=5.2$. LVQ1 leaves the other prototype fixed. A SOM neighbour may also move, depending on grid distance.

先看算法是否使用类别标签，再判断获胜原型向哪个方向移动。SOM 的邻域由网格位置决定。

</details>

<a id="w12-l12"></a>

## L12 Implementing Memory with Dynamical Systems 动力系统与联想记忆

[Lecture slides](../ISA305/W12/L12.pdf) · [逐页译文](../ISA305/W12/L12.md) · [Self-check](#quiz-w12-l12) · [Contents](#contents)

### Associative Memory & Pattern Association 联想记忆与模式关联

> Standard computer memory is accessed through assigned addresses. [p. 3](../ISA305/W12/L12.pdf#page=3)

> - An associative memory is a **content-addressable structure** that maps a set of input patterns to a set of output patterns.
> - That is, memory can be directly accessed **by the content**, rather than the physical address in the memory. [p. 4](../ISA305/W12/L12.pdf#page=4)

> - **Auto-association** · retrieves a previously stored pattern that most closely resembles the current pattern.
> - **Hetero-association** · the retrieved pattern is, in general, different from the input pattern not only in content but possibly also in type and format. [p. 6](../ISA305/W12/L12.pdf#page=6)

| Association | Training pairs | Retrieval goal |
| --- | --- | --- |
| Hetero-association 异联想 | $(s^{(p)},t^{(p)})$ | Produce the associated target, which may have a different dimension. |
| Auto-association 自联想 | $(s^{(p)},s^{(p)})$ | Restore a stored pattern from a partial or noisy version. |

There are two separate operations. **Storage** builds the weights from training patterns. **Retrieval** freezes those weights and applies the network to a cue. In a recurrent memory it is the node state that changes during recall.

### Simple AM · Outer Product 外积存储

> **Goal of learning**: to obtain a set of weights $w_{ij}$ from a set of training pattern pairs $\{s:t\}$ such that when $s$ is applied to the input layer, $t$ is computed at the output layer [p. 9](../ISA305/W12/L12.pdf#page=9)

> - Outer product: Let s and t be **row vectors**.
> - It involves 3 nested loops p, i, j (**order of p is irrelevant**) [p. 11](../ISA305/W12/L12.pdf#page=11)

取 $s^{(p)}\in\mathbb R^{1\times n}$ 和 $t^{(p)}\in\mathbb R^{1\times m}$。权重从零开始累加。

$$
\boxed{W=\sum_{p=1}^P(s^{(p)})^\top t^{(p)}}\in\mathbb R^{n\times m},\qquad
y=f(xW).
$$

The entry $w_{ij}$ accumulates $\sum_p s_i^{(p)} t_j^{(p)}$. The sum is independent of the order of the training pairs. Retrieval of the $k$th stored input produces

$$
\begin{aligned}
s^{(k)}W
&=\sum_{p=1}^P s^{(k)}(s^{(p)})^\top t^{(p)}\\
&=\underbrace{\lVert s^{(k)}\rVert^2t^{(k)}}_{\text{principal term}}
+\underbrace{\sum_{p\ne k}\langle s^{(k)},s^{(p)}\rangle t^{(p)}}_{\text{cross-talk}}.
\end{aligned}
$$

> - **Principal term** gives the association between $s(k)$ and $t(k)$.
> - **Cross-talk** represents correlation between $s(k):t(k)$ and other training pairs. When cross-talk is large, $s(k)$ will recall something other than $t(k)$.
> - However, there are at most $n$ orthogonal vectors in an $n$-dimensional space.
> - Cross-talk increases when $P$ increases. [p. 13](../ISA305/W12/L12.pdf#page=13)

若所有输入向量两两正交，$p\ne k$ 时内积为零，第二项消失。

外积产生一个权重矩阵，内积得到一个标量。推导串扰时会同时出现这两种乘法。输入非正交时串扰可能存在，阈值判定仍有机会给出正确输出。

### Binary Hetero-Association · Pages 14–16 二值异联想

> - Binary pattern pairs $s:t$ with $\lvert s\rvert=4$ and $\lvert t\rvert=2$.
> - Activation function: threshold
> - Weights are computed by Hebbian rule (sum of outer products of all training pairs) [p. 14](../ISA305/W12/L12.pdf#page=14)

Store four pairs using an output function that produces 1 for a **strictly positive** input and 0 otherwise.

| $p$ | Input $s^{(p)}$ | Target $t^{(p)}$ |
| ---: | --- | --- |
| 1 | $(1,0,0,0)$ | $(1,0)$ |
| 2 | $(1,1,0,0)$ | $(1,0)$ |
| 3 | $(0,0,0,1)$ | $(0,1)$ |
| 4 | $(0,0,1,1)$ | $(0,1)$ |

Pairs 1 and 2 contribute to the first column and pairs 3 and 4 to the second. Adding the four outer products gives

$$
W=\begin{bmatrix}
2&0\\1&0\\0&1\\0&2
\end{bmatrix}.
$$

| Cue $x$ | Net input $xW$ | Output | Interpretation |
| --- | --- | --- | --- |
| $(1,0,0,0)$ | $(2,0)$ | $(1,0)$ | Correct stored response |
| $(0,1,0,0)$ | $(1,0)$ | $(1,0)$ | Partial cue retrieves the first class |
| $(0,1,1,0)$ | $(1,1)$ | $(1,1)$ | Both units fire, so the two-class interpretation is ambiguous |

### Auto-Association and the Diagonal 自联想与对角线

> - Same as hetero-associative nets, except $t(p)=s(p)$.
> - Used to recall a pattern by its noisy or incomplete version. (**pattern completion/pattern recovery**)
> - A single pattern $s=(1,1,1,-1)$ is stored (weights computed by Hebbian rule – outer product) [p. 17](../ISA305/W12/L12.pdf#page=17)

For the stored bipolar row $s=(1,1,1,-1)$, $W=s^\top s$. For any cue $x$, $xW=(xs^\top)s$. The scalar $xs^\top$ controls direction and magnitude.

| Cue | $xs^\top$ | Net input using the full outer product |
| --- | ---: | --- |
| $(1,1,1,-1)$ | 4 | $(4,4,4,-4)$ |
| $(-1,1,1,-1)$ | 2 | $(2,2,2,-2)$ |
| $(0,0,1,-1)$ | 2 | $(2,2,2,-2)$ |
| $(-1,-1,1,-1)$ | 0 | $(0,0,0,0)$ |

> - W is always a symmetric matrix
> - Diagonal elements will dominate the computation when multiple patterns are stored (= P).
> - **Replace diagonal elements by zero**: [p. 18](../ISA305/W12/L12.pdf#page=18)

For $P$ bipolar patterns each diagonal entry of the unscaled outer-product sum is $P$, since every component squares to 1. Large self-weights encourage the input to reproduce itself, including errors. Remove the diagonal by subtracting $PI$.

For the single pattern above,

$$
W'=s^\top s-I=\begin{bmatrix}
0&1&1&-1\\1&0&1&-1\\1&1&0&-1\\-1&-1&-1&0
\end{bmatrix}.
$$

The corrupted cue $(-1,1,1,-1)$ now gives $xW'=(3,1,1,-1)$. Its signs recover $s$. For $(-1,-1,1,-1)$, $xW'=(1,1,-1,1)$, which still fails to recover the intended pattern.

### Discrete Hopfield Network 离散 Hopfield 网络

> - A **fully connected, symmetrically weighted network** where each node functions both as input and output node.
> - Treating a network as a dynamic system
> - Introduced the notion of **energy function and attractors** into NN research [p. 20](../ISA305/W12/L12.pdf#page=20)

![Symmetric pairwise connections and external inputs in a Hopfield network](../ISA305/W12/image/L12/zh-p23.jpg)

> - single layer (units serve as both input and output)
> - nodes are threshold units (binary or bipolar)
> - weights: fully connected, symmetric, and zero diagonal [p. 22](../ISA305/W12/L12.pdf#page=22)

> - In the discrete model, the output of each neuron is either 1 or –1.
> - In its simplest form, the output function is the **sign function**, which yields 1 for arguments ≥ 0 and –1 otherwise. [p. 21](../ISA305/W12/L12.pdf#page=21)

#### Storage 存储

> - Storage is performed according to the following equation:
> - The weight matrix is symmetrical, i.e., $w_{ij}=w_{ji}$. [p. 24](../ISA305/W12/L12.pdf#page=24)

$$
w_{ij}=\frac1N\sum_{p=1}^P x_i^p x_j^p\quad(i\ne j),\qquad w_{ii}=0.
$$

第 24 页的 $x^p$ 在下例记为列向量 $\xi^{(p)}$。先对不同节点求权重，再把对角线置零。状态向量 $v$ 的各项取 $\pm1$，初始线索中的 0 表示缺失。

For full bipolar patterns this is equivalent to $W=(\sum_p\xi^{(p)}(\xi^{(p)})^\top-PI)/N$. Other exercises use the unscaled sum or a supplied matrix. Positive rescaling of the entire recurrent matrix preserves the sign decision with **zero threshold and zero external field**. It can change decisions when another term stays fixed.

#### Recall · Asynchronous Mode Update Rule 异步检索

> - Use an input vector to recall a stored vector
> - Each time, **randomly select a unit** for update
> - Periodically check for **convergence** (stable state) [p. 27](../ISA305/W12/L12.pdf#page=27)

$$
H_i(t+1)=\sum_{j\ne i}w_{ij}v_j(t)+I_i,\qquad v_i(t+1)=\operatorname{sgn}[H_i(t+1)].
$$

第 27 页采用零阈值。若题目另给阈值 $\theta_i$，可把判定写成

$$
H_i=\sum_{j\ne i}w_{ij}v_j+I_i-\theta_i,\qquad
v_i'=\begin{cases}+1,&H_i\ge0,\\-1,&H_i<0.\end{cases}
$$

This is the sign convention on p. 27. If a question specifies that a tie keeps the old state, replace the equality case accordingly.

| Choice | Meaning for the next calculation |
| --- | --- |
| Transient cue | Set $v(0)$ from the input. Use $I=0$ afterwards. |
| Sustained input | Add $I_i$ every time that unit is selected. |
| Asynchronous update | Write back one component immediately. Later units see the changed state. |
| Synchronous update | Compute all new components from the same old state, then replace them together. |

做检索题先在纸上写四项。权重是否除以 $N$，外部输入是否持续存在，零场如何处理，更新顺序是什么。只要其中一项不同，后续轨迹就可能不同。

#### Image Reconstruction 图像恢复

> Therefore, Hopfield networks can be used to restore incomplete or noisy input patterns. [p. 26](../ISA305/W12/L12.pdf#page=26)

> After providing only one fourth of the “face” image as initial input, the network is able to perfectly reconstruct that image within only two iterations. [p. 31](../ISA305/W12/L12.pdf#page=31)

> - Adding noise by changing each pixel with a probability p = 0.3 does not impair the network’s performance.
> - After two steps the image is perfectly reconstructed. [p. 32](../ISA305/W12/L12.pdf#page=32)

> - However, for noise created by p = 0.4, the network is unable to restore the original image.
> - Instead, it converges against one of the 19 random patterns. [p. 33](../ISA305/W12/L12.pdf#page=33)

$p=0.3$ 和 $p=0.4$ 是这一组图像实验的结果，不能直接当作所有 Hopfield 网络的噪声阈值。

### Constructing a Memory Matrix 从训练模式算权重

#### Three Units · Pages 35–38

> Suppose, for instance, that the network is required to memorize two opposite states, (1, 1, 1) and (-1, -1, -1). [p. 35](../ISA305/W12/L12.pdf#page=35)

Store $\xi^{(1)}=(1,1,1)^\top$ and $\xi^{(2)}=(-1,-1,-1)^\top$ with the unscaled convention. A pattern and its negative give identical outer products.

$$
W=2\begin{bmatrix}1&1&1\\1&1&1\\1&1&1\end{bmatrix}-2I
=\begin{bmatrix}0&2&2\\2&0&2\\2&2&0\end{bmatrix}.
$$

> - Activate the Hopfield network by applying input vector X and calculate the actual output vector Y
> - Compare the result with the initial input vector X [p. 37](../ISA305/W12/L12.pdf#page=37)

The positive pattern produces $(4,4,4)^\top$ and the negative one produces $(-4,-4,-4)^\top$. Both are fixed points. There are $2^3=8$ bipolar states. In any of the other six, the minority bit sees two neighbours of the opposite sign and can change.

> - The remaining six states are all unstable. However, stable states (also called **fundamental memories**) are capable of attracting states that are close to them.
> - Thus, the Hopfield network can act as an error correction network. [p. 38](../ISA305/W12/L12.pdf#page=38)

#### Four Units · Page 39

> Example 1: Weights Matrix [p. 39](../ISA305/W12/L12.pdf#page=39)

Store $a=(1,-1,-1,1)^\top$ and $b=(-1,1,-1,1)^\top$. The connection $w_{12}=1(-1)+(-1)(1)=-2$ while $w_{13}=1(-1)+(-1)(-1)=0$. Repeat for the remaining pairs.

$$
W=aa^\top+bb^\top-2I=
\begin{bmatrix}
0&-2&0&0\\-2&0&0&0\\0&0&0&-2\\0&0&-2&0
\end{bmatrix}.
$$

Both pairs of units prefer opposite signs. In zero field, four states satisfy those pairwise conditions, including the negatives of the two stored vectors. Stability by itself cannot certify that the intended memory was recovered.

### Example 2 · Spurious State 伪稳定状态与更新顺序

> - Use a 4-node Hopfield network to store 3 patterns: $(1\ 1\ {-1}\ {-1})$, $(1\ 1\ 1\ 1)$ and $(-1\ {-1}\ 1\ 1)$
> - Corrupted input pattern: $(-1\ {-1}\ {-1}\ {-1})$
> - if node 4 is randomly selected: $(-1/3\ {-1/3}\ 1\ 0)(-1\ {-1}\ {-1}\ {-1})^\top+(-1)=1/3+1/3-1-0-1=-4/3$
> - no change of state for node 4
> - same for all other nodes, net stabilized at $(-1\ {-1}\ {-1}\ {-1})$
> - **a spurious state** is recalled [p. 40](../ISA305/W12/L12.pdf#page=40)

第 40 页加上了节点 4 的外部输入 $-1$。下面两种更新顺序都用同一权重矩阵。

$$
W=\begin{bmatrix}
0&1&-1/3&-1/3\\
1&0&-1/3&-1/3\\
-1/3&-1/3&0&1\\
-1/3&-1/3&1&0
\end{bmatrix}.
$$

> - For input pattern (-1 -1 -1 0)
> - **if node 4 is selected first**
> - node 4 changes state to -1: (-1 -1 -1 -1)
> - network stabilizes at (-1 -1 -1 -1)
> - however, if the node selection sequence is 1>2>3>4, the net stabilizes at state (-1 -1 1 1): **a correct pattern** [p. 41](../ISA305/W12/L12.pdf#page=41)

#### Reproducing the Two Trajectories 复算两条路径

The cue is $v^0=(-1,-1,-1,0)^\top$. First use it for initialization only, with $I=\theta=0$ during updates.

**Order A.** Update node 4 first. Its field is $1/3+1/3-1=-1/3$. The state becomes $(-1,-1,-1,-1)^\top$. Every field is then $-1/3$, so all four nodes remain negative. This is a **spurious stable state 伪稳定状态** for the listed training set.

**Order B.** Update nodes in order $1\to2\to3\to4$.

| Node | Field using the most recent state | State after updating |
| ---: | --- | --- |
| 1 | $-1+1/3+0=-2/3$ | $(-1,-1,-1,0)$ |
| 2 | $-1+1/3+0=-2/3$ | $(-1,-1,-1,0)$ |
| 3 | $1/3+1/3+0=2/3$ | $(-1,-1,1,0)$ |
| 4 | $1/3+1/3+1=5/3$ | $(-1,-1,1,1)$ |

The final fields are $(-5/3,-5/3,5/3,5/3)$, confirming a fixed point. This is one of the stored patterns.

**Sustained-input check.** If the original cue is also added as $I$ on every step, the third field in Order B becomes $2/3-1=-1/3$. Node 3 stays negative. The stored-pattern trajectory printed on p. 41 is reproduced by using a transient cue.

同一个损坏输入，两种顺序可以进入不同的吸引子。第 4 个节点最后更新时必须使用已经翻到正值的第 3 个节点。旧状态全读完再写回属于同步更新。

### Energy and Convergence 补充推导

For symmetric $W$, zero diagonal and fixed $I,\theta$, use

$$
E(v)=-\tfrac12v^\top Wv+(\theta-I)^\top v.
$$

The half avoids double counting symmetric pairs. If only node $i$ changes, its contribution gives

$$
\Delta E=-(v_i'-v_i)\left(\sum_{j\ne i}w_{ij}v_j+I_i-\theta_i\right)
=-(v_i'-v_i)H_i.
$$

A flip aligned with a nonzero field strictly lowers the energy. With ties preserving their current state and every unit eventually reconsidered, a finite bipolar system must reach a fixed point. A sign-at-zero convention can allow zero-energy changes, so equality requires separate attention.

**Numerical check 补充例题.** Store $\xi=(1,1,-1)^\top$ with the normalized rule and zero external field.

$$
W=\tfrac13\begin{bmatrix}0&1&-1\\1&0&-1\\-1&-1&0\end{bmatrix}.
$$

From $(1,-1,-1)^\top$ update node 2 first. Its field is $2/3$, and the state becomes $(1,1,-1)^\top$. The energy changes from $1/3$ to $-1$. The single-node formula gives the same difference, $-(1-(-1))(2/3)=-4/3$.

**Why update mode matters.** With two units, $w_{12}=w_{21}=1$, zero diagonal and zero field, a synchronous update sends $(1,-1)$ to $(-1,1)$ and back again. Updating only the first unit instead produces $(-1,-1)$, a fixed point.

### Limitations of Hopfield Network 局限

> - The number of patterns that can be stored and accurately recalled is severely limited
> - net may converge to a novel spurious pattern
> - Exemplar pattern will be unstable if it shares many bits in common with another exemplar pattern [p. 42](../ISA305/W12/L12.pdf#page=42)

稳定只说明继续更新时状态不再改变。要判断检索是否正确，还需把稳定状态和题目给的存储模式逐项比较。

**Final comparison.** L1 changes weights through co-activity. L10 controls the growth of such a learning rule. L11 moves prototype vectors. In a Hopfield recall problem the storage phase is already complete, and repeated updates move the **state** while the weights stay fixed.

<a id="quiz-w12-l12"></a>

### Self-check 补充自测 · A Zero Local Field · 平局与能量

Two bipolar units have zero diagonal weights, $w_{12}=w_{21}=1$, no external input and thresholds $(1,0)$. Start at $(-1,1)$ and select unit 1. Compare the two tie conventions and calculate the energy change.

<details><summary>Show answer · 展开答案与中文提示</summary>

The field is $H_1=1-1=0$. Keeping the old bit leaves $(-1,1)$. Taking $+1$ at zero gives $(1,1)$. Either way $\Delta E=-(v'_1-v_1)H_1=0$. The same energy can therefore accompany a change of state under one convention.

局部场为零时，先确认等号落在哪一支。能量没有下降，仍可能发生状态变化。

</details>
