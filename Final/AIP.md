# AIP304 Machine Learning 机器学习

**Final Exam** · [Assessment](#w1-l1) · [Decision Trees](#w8-l8) · [Bagging & Boosting](#w9-l8)

课件在第 8 周和第 9 周都标作 Lecture 8，目录按周次区分。第 6 周的逐页译文附有普通版与 Present 版的页码对照。每讲末尾的 **Self-check** 可展开核对答案。

带页码的英文引文摘自各讲课件，点击页码可回看原页。加粗和数学排版方便复习。引文外的推导、例题、中文提示及自测是辅助笔记。

<a id="contents"></a>

| Week | Lecture | 中文逐页翻译 |
| --- | --- | --- |
| W1 | [L1 Preliminaries and Nearest Neighbor Methods 机器学习与近邻](#w1-l1) | [第 1–46 页](../AIP304/W1/L1.zh.md) |
| W2 | [L2 Linear Methods for Regression, Optimization 线性回归与优化](#w2-l2) | [第 1–44 页](../AIP304/W2/L2.zh.md) |
| W3 | [L3 Linear Classifiers, Logistic Regression, Multiclass Classification 线性分类、逻辑回归与多分类](#w3-l3) | [第 1–41 页](../AIP304/W3/L3.zh.md) |
| W4 | [L4 Support Vector Machine, SVM Loss and Softmax Loss 支持向量机与损失函数](#w4-l4) | [第 1–44 页](../AIP304/W4/L4.zh.md) |
| W5 | [L5 Neural Network and Back Propagation 神经网络与反向传播](#w5-l5) | [第 1–68 页](../AIP304/W5/L5.md) |
| W6 | [L6 Convolutional Neural Network 卷积神经网络](#w6-l6) | [第 1–50 页](../AIP304/W6/L6.md) |
| W8 | [L8 (W8) Decision Trees 决策树](#w8-l8) | [第 1–58 页](../AIP304/W8/L8.md) |
| W9 | [L8 (W9) Bagging & Boosting 集成学习](#w9-l8) | [第 1–44 页](../AIP304/W9/L8.md) |
| W10 | [L10 Probabilistic Models 概率模型](#w10-l10) | [第 1–65 页](../AIP304/W10/L10.md) |
| W11 | [L11 K-Means and EM Algorithm 聚类与期望最大化](#w11-l11) | [第 1–94 页](../AIP304/W11/L11.md) |
| W12 | [L12 Recurrent Neural Networks, LSTM 循环神经网络与长短期记忆](#w12-l12) | [第 1–93 页](../AIP304/W12/L12.md) |
| W13 | [L13 Attention and Transformer 注意力与 Transformer](#w13-l13) | [第 1–91 页](../AIP304/W13/L13.md) |

<a id="w1-l1"></a>

## L1 Preliminaries and Nearest Neighbor Methods 机器学习与近邻

[Lecture slides](../AIP304/W1/AIP304_2026_Lecture_1.pdf) · [逐页译文](../AIP304/W1/L1.zh.md) · [Self-check](#quiz-w1-l1) · [Contents](#contents)

### Assessment 期末考试

> - **Final Exam : 70%**
> - **Only 1 A4 sheet of notes** can be brought to the exam room. University-approved calculator is allowed.
> - Cover content from **all lectures across the module**. The types of the problems include calculations and short-answer questions. [p. 7](../AIP304/W1/AIP304_2026_Lecture_1.pdf#page=7)

这一页只说明可带一张 A4 笔记，没有说明单双面。

### What Is Learning? 什么是学习

> ‘A computer program is said to learn from **experience E** with respect to some class of **tasks T** and **performance measure P**, if its performance at tasks in T, as measured by P, improves with experience E.’ **Tom Mitchell** [p. 9](../AIP304/W1/AIP304_2026_Lecture_1.pdf#page=9)

**Handwritten digit recognition 补充例题**

| Component | Handwritten digit recognition |
| --- | --- |
| Task $T$ | Map an image of one digit to one of ten labels. |
| Experience $E$ | Images of digits together with their correct labels. |
| Performance $P$ | Fraction of unseen images classified correctly. |

### What Is Machine Learning? 什么是机器学习

> - For many problems, it‘s difficult to program the correct behavior by hand.
> - Machine learning approach: program an algorithm to **automatically learn from data, or from experience**. [p. 11](../AIP304/W1/AIP304_2026_Lecture_1.pdf#page=11)

> - Why might you want to use a learning algorithm?
> - Hard to code up a solution by hand (e.g. vision, speech)
> - System needs to adapt to a changing environment (e.g. spam detection)
> - Want the system to perform better than the human programmers
> - Privacy/Fairness (e.g. ranking search results) [p. 11](../AIP304/W1/AIP304_2026_Lecture_1.pdf#page=11)

> - Both fields try to uncover patterns in data
> - Stats is more concerned with helping scientists and policymakers draw good conclusions; ML is more concerned with building autonomous agents.
> - Stats puts more emphasis on **interpretability and mathematical rigor**; ML puts more emphasis on **predictive performance, scalability, and autonomy** [p. 12](../AIP304/W1/AIP304_2026_Lecture_1.pdf#page=12)

> - AI does not always imply a learning based system.
> - Symbolic reasoning
> - Rule based system
> - Tree search [p. 13](../AIP304/W1/AIP304_2026_Lecture_1.pdf#page=13)

#### Types of Machine Learning 三种学习方式

> - **Supervised learning**: have labeled examples of the correct behavior
> - **Reinforcement learning**: learning system (agent) interacts with the world and learns to maximize a scalar reward signal
> - **Unsupervised learning**: no labeled examples – instead, looking for “interesting” patterns in the data [p. 15](../AIP304/W1/AIP304_2026_Lecture_1.pdf#page=15)

同一批图片可以用来做不同的任务。给定数字标签去预测类别属于监督学习，隐藏标签后根据外观分组属于无监督学习。强化学习中，行动还会影响之后能看到的状态和奖励。

### ML Workflow 机器学习流程

> 1. Should I use ML on this problem?
> 2. Gather and organize data.
> 3. Establishing a baseline.
> 4. Choosing a model, loss, regularization, ...
> 5. Optimization (could be simple, could be a Phd...).
> 6. Hyperparameter search.
> 7. Analyze performance & mistakes and iterate back to step 4 (or 2). [p. 24](../AIP304/W1/AIP304_2026_Lecture_1.pdf#page=24)

> - Is there a pattern to detect?
> - Can I solve it analytically?
> - Do I have data?
> - Preprocessing, cleaning, visualizing. [p. 24](../AIP304/W1/AIP304_2026_Lecture_1.pdf#page=24)

> You will often need to derive an algorithm (with pencil and paper), and then translate the math into code. [p. 25](../AIP304/W1/AIP304_2026_Lecture_1.pdf#page=25)

课件第 7 步会回到第 4 步或第 2 步。检查错误后，既可能需要换模型，也可能需要重新整理数据。

#### Input Vectors 输入向量

> - Common strategy: represent the input as an input vector in $\mathbb R^d$
> - **Representation** = mapping to another space that’s easy to manipulate
> - Vectors are a great representation since we can do linear algebra! [p. 30](../AIP304/W1/AIP304_2026_Lecture_1.pdf#page=30)

> - Can use raw pixels:
> - Can do much better if you compute a vector of meaningful features. [p. 31](../AIP304/W1/AIP304_2026_Lecture_1.pdf#page=31)

第 31 页把 $4\times4$ 的灰度图按行展开为一个 16 维向量。前三行均为 $(60,60,255,255)$，末行为 $(128,128,128,128)$。

> - Mathematically, our training set consists of a collection of pairs of an input vector $x\in\mathbb R^d$ and its corresponding target, or label, $t$
> - **Regression**: $t$ is a real number (e.g., stock price)
> - **Classification**: $t$ is an element of a discrete set $\{1,\cdots,C\}$
> - These days, $t$ is often a highly structured object (e.g. image)
> - Note: these superscripts have nothing to do with exponentiation! [p. 32](../AIP304/W1/AIP304_2026_Lecture_1.pdf#page=32)

$$
\mathcal D=\{(x^{(i)},t^{(i)})\}_{i=1}^{N},\qquad
x^{(i)}=(x_1^{(i)},\ldots,x_d^{(i)})^\top.
$$

$N$ 是样本数，$d$ 是每个样本的特征数。$x_j^{(i)}$ 表示样本 $i$ 的第 $j$ 个特征。

一张图片展开后仍是一个样本。若有 100 张这样的图片，设计矩阵有 100 行、16 列。训练和预测时要采用相同的像素排列顺序。

### Nearest Neighbors 最近邻

> - Suppose we’re given a novel input vector $x$ we’d like to classify.
> - The idea: find the nearest input vector to $x$ in the training set and **copy its label**.
> - Can formalize “nearest” in terms of Euclidean distance [p. 33](../AIP304/W1/AIP304_2026_Lecture_1.pdf#page=33)

$$
\lVert x^{(a)}-x^{(b)}\rVert_2=\sqrt{\sum_{j=1}^{d}(x_j^{(a)}-x_j^{(b)})^2},\qquad i^*=\arg\min_i\lVert x-x^{(i)}\rVert_2,\qquad y=t^{(i^*)}.
$$

> Note: we don’t need to compute the square root. Why? [p. 33](../AIP304/W1/AIP304_2026_Lecture_1.pdf#page=33)

For Euclidean distance, taking a square root preserves the order of nonnegative numbers. Ranking by **squared distance** therefore gives the same neighbours. If the task asks for an actual distance, restore the square root.

#### Nearest Neighbors · Decision Boundaries 分类边界

> We can visualize the behavior in the classification setting using a **Voronoi diagram**. [p. 34](../AIP304/W1/AIP304_2026_Lecture_1.pdf#page=34)

> **Decision boundary**: the boundary between regions of input space assigned to different categories. [p. 35](../AIP304/W1/AIP304_2026_Lecture_1.pdf#page=35)

![Thin Voronoi edges and the thicker boundary between predicted classes](../AIP304/W1/image/L1/zh-p35.jpg)

图中越过细线可能只换了最近的样本。越过粗线，预测类别也随之改变。多个局部线段拼起来，可以形成很复杂的分类边界。

**Where is the boundary? 补充推导**

A Voronoi cell contains all locations for which a particular training example is nearest. Consider the boundary between examples $a$ and $b$. Setting their squared distances equal cancels the quadratic term in the query.

$$
\begin{aligned}
\|x-a\|^2&=\|x-b\|^2,\\
x^\top x-2a^\top x+a^\top a&=x^\top x-2b^\top x+b^\top b,\\
2(b-a)^\top x&=\|b\|^2-\|a\|^2.
\end{aligned}
$$

In two dimensions this is the perpendicular bisector of the segment joining the two points. A piece of this line contributes to the **class decision boundary** only when these examples are tied for nearest and their labels differ.

#### k-Nearest Neighbors 近邻投票

> - Nearest neighbors sensitive to noise or mis-labeled data (“**class noise**”).
> - Solution?
> - Smooth by having k nearest neighbors **vote**. [p. 38](../AIP304/W1/AIP304_2026_Lecture_1.pdf#page=38)

> 1. Find $k$ examples $\{x^{(i)},t^{(i)}\}$ closest to the test instance $x$
> 2. Classification output is majority class [p. 39](../AIP304/W1/AIP304_2026_Lecture_1.pdf#page=39)

> $\mathbb I\{statement\}$ is the identity function and is equal to one whenever the statement is true. [p. 39](../AIP304/W1/AIP304_2026_Lecture_1.pdf#page=39)

第 39 页把它称作 *identity function*，按这里的定义和用法，通常称为 **indicator function**（示性函数）。公式用 $\mathbb I\{\text{statement}\}$ 为符合条件的样本计一票。把近邻下标集合写作 $\mathcal N_k(x)$，按类别计票。

$$
n_c(x)=\sum_{i\in\mathcal N_k(x)}\mathbb I[t^{(i)}=c],\qquad
y=\arg\max_{c\in\{1,\ldots,C\}}n_c(x).
$$

两个类别且 $k$ 为奇数时不会平票。三个类别下，最近的三个样本仍然可能各投一票。若第 $k$ 名的距离并列，也要明确取舍规则。

**Worked example 补充例题.** Classify the origin $x=(0,0)$.

| Training input | Label | Squared distance | Rank |
| --- | --- | ---: | ---: |
| $(1,0)$ | A | 1 | 1 |
| $(0,2)$ | B | 4 | 2 |
| $(2,1)$ | B | 5 | 3 |

1-NN predicts A. For 3-NN, $n_A=1$ and $n_B=2$, so the prediction changes to B.

**What if the first coordinate changes from metres to centimetres?** Multiply the first coordinate of every example and query by 100. The squared distances become $10\,000$, $4$ and $40\,001$. The nearest label changes to B even though the underlying objects are the same.

换单位会改变各维在欧氏距离中的相对权重。如果要标准化，应先在训练集估计均值和尺度，再把同一变换用于验证集和测试集。

### Tradeoffs in Choosing $k$ 近邻个数的权衡

> - **Small** $k$ · Good at capturing fine-grained patterns. May **overfit**, i.e. be sensitive to random idiosyncrasies in the training data.
> - **Large** $k$ · Makes stable predictions by averaging over lots of examples. May **underfit**, i.e. fail to capture important regularities. [p. 42](../AIP304/W1/AIP304_2026_Lecture_1.pdf#page=42)

> - **Balancing** $k$ · Optimal choice of $k$ depends on number of data points $n$.
> - Nice theoretical properties if $k\to\infty$ and $\frac{k}{n}\to0$.
> - Rule of thumb: choose $k<\sqrt n$.
> - We can choose $k$ using validation set (next slides). [p. 42](../AIP304/W1/AIP304_2026_Lecture_1.pdf#page=42)

$k$ 增大能让投票更稳定。$k/n$ 趋于 0 则让近邻仍集中在局部。$k<\sqrt n$ 是经验建议，实际选择要看验证误差。

#### Generalization and Validation 泛化与验证

> - We would like our algorithm to generalize to data it hasn’t seen before.
> - We can measure the **generalization error** (error rate on new examples) using a **test set**. [p. 43](../AIP304/W1/AIP304_2026_Lecture_1.pdf#page=43)

> - k is an example of a **hyperparameter**, something we can’t fit as part of the learning algorithms itself.
> - We can tune hyperparameters using a **validation set**:
> - The test set is used **only at the very end**, to measure the generalization performance of the final configuration. [p. 44](../AIP304/W1/AIP304_2026_Lecture_1.pdf#page=44)

#### Reading the Validation Example 课件第 44 页

| Candidate $k$ | Validation error, in the units on the slide | Selection |
| ---: | ---: | --- |
| 1 | 7.3 | A sensitive local classifier |
| 3 | **1.1** | Lowest validation error |
| 10 | 10.5 | A smoother classifier |

Select $k=3$. The test error for that chosen configuration is **1.2**. The value 1.1 answered the selection question. The value 1.2 estimates performance on fresh data.

#### Example · Digit Classification 数字分类

> - KNN can perform a lot better with a **good similarity measure**.
> - Example: shape contexts for object recognition. In order to achieve invariance to image transformations, they tried to warp one image to match the other image.
> - Achieved **0.63%** error on MNIST, compared with **3% for Euclidean KNN**.
> - Distance measure: average distance between corresponding points on warped images [p. 45](../AIP304/W1/AIP304_2026_Lecture_1.pdf#page=45)

#### Conclusions 小结

> - Simple algorithm that does all it work at **test time** – in a sense, no learning!
> - Can control the complexity by varying k.
> - Suffers from the **Curse of Dimensionality**.
> - Next time: parametric models, which learn a compact summary of the data rather than referring back to it at test time. [p. 46](../AIP304/W1/AIP304_2026_Lecture_1.pdf#page=46)

**Cost of prediction.** A direct search computes $N$ distances across $d$ features, taking $O(Nd)$ arithmetic before selecting the neighbours. The stored inputs occupy $O(Nd)$ space. In many dimensions, a fixed sample can become very sparse and even a nearest example may be far away. This is one effect of the **curse of dimensionality**.

近邻法把大部分计算留到预测时。下一讲改用参数描述输入和目标之间的关系，预测时只需保存已学到的参数。

<a id="quiz-w1-l1"></a>

### Self-check 补充自测 · A Tie at the Cutoff · 近邻距离并列

A query has one neighbour of class A at distance 1. Three examples at distance 2 have labels A, B and B. With $k=3$, does an odd choice of $k$ guarantee a unique prediction here?

<details><summary>Show answer · 展开答案与中文提示</summary>

No. Choosing A and B from the tied group gives two votes for A. Choosing both B examples gives two votes for B. A fixed rule for ordering equidistant points makes the selection reproducible. For two classes, an odd number of selected neighbours only rules out a tied vote after that selection.

先决定哪三个样本入选，再统计票数。距离在边界处并列和类别票数并列是两个问题。

</details>

<a id="w2-l2"></a>

## L2 Linear Methods for Regression, Optimization 线性回归与优化

[Lecture slides](../AIP304/W2/AIP304_2026_Lecture_2.pdf) · [逐页译文](../AIP304/W2/L2.zh.md) · [Self-check](#quiz-w2-l2) · [Contents](#contents)

### Linear Regression 线性回归

> - **Task**: predict scalar-valued targets (e.g. stock prices)
> - **Architecture**: linear function of the inputs [p. 2](../AIP304/W2/AIP304_2026_Lecture_2.pdf#page=2)

> - **choose a model** describing the relationships between variables of interest
> - **define a loss function** quantifying how bad the fit to the data is
> - **choose a regularizer** saying how much we prefer different candidate models (or explanations of data)
> - **fit a model** that minimizes the loss function and satisfies the constraint/penalty imposed by the regularizer, possibly using an optimization algorithm [p. 2](../AIP304/W2/AIP304_2026_Lecture_2.pdf#page=2)

#### Supervised Learning Setup 监督学习设定

> - There is input $x\in\mathcal X$, typically a vector of features (or covariates)
> - There is target $t\in\mathcal T$, (also called response, outcome, output, class)
> - Objective is to learn a function $f:\mathcal X\to\mathcal T$ such that $t\approx y=f(x)$ based on some data $\mathcal D=\{(x^{(i)},t^{(i)})\text{ for }i=1,2,\cdots,N\}$ [p. 3](../AIP304/W2/AIP304_2026_Lecture_2.pdf#page=3)

> **Model**: In linear regression, we use a linear function of the features $x=(x_1,\ldots,x_D)\in\mathbb R^D$ to make predictions $y$ of the target value $t\in\mathbb R$: [p. 4](../AIP304/W2/AIP304_2026_Lecture_2.pdf#page=4)

$$
y=f(x)=\sum_j w_j x_j+b=w^\top x+b.
$$

> - y is the **prediction**
> - w is the **weights**
> - b is the **bias** (or **intercept**)
> - w and b together are the **parameters**
> - We hope that our prediction is close to the target: y ≈ t. [p. 4](../AIP304/W2/AIP304_2026_Lecture_2.pdf#page=4)

The intercept $b$ is the prediction when all features are zero. For an untransformed feature, $w_j$ is the change in prediction for a one-unit increase in $x_j$ with other features held fixed.

With $b\ne0$ the function of $x$ is technically **affine**. Including a constant feature $x_0=1$ gives a dot product with an augmented parameter vector whose first entry is $b$.

#### Loss Function and Cost Function 单个样本与整个训练集

> - A **loss function** $\mathcal L(y,t)$ defines how bad it is if, for some example $x$, the algorithm predicts $y$, but the target is actually $t$.
> - **Squared error loss function**: $\mathcal L(y,t)=\tfrac12(y-t)^2$
> - $y-t$ is the **residual**, and we want to make this small in magnitude.
> - The $\frac12$ factor is just to make the calculations convenient. [p. 7](../AIP304/W2/AIP304_2026_Lecture_2.pdf#page=7)

> - **Cost function**: loss function averaged over all training examples.
> - Terminology varies. Some call “cost” **empirical or average loss**. [p. 7](../AIP304/W2/AIP304_2026_Lecture_2.pdf#page=7)

$$
\mathcal J(w,b)=\frac1{2N}\sum_{i=1}^N(w^\top x^{(i)}+b-t^{(i)})^2.
$$

#### Vectorization 向量化

> - The equations, and the code, will be simple and more readable. Gets rid of dummy variables/indices!
> - Vectorized code is much faster [p. 9](../AIP304/W2/AIP304_2026_Lecture_2.pdf#page=9)

> We can organize all the training examples into a **design matrix X** with **one row per training example**, and all the targets into the **target vector t**. [p. 10](../AIP304/W2/AIP304_2026_Lecture_2.pdf#page=10)

The matrix on p. 10 has three observations and four features. Before adding the constant column,

$$
X=\begin{bmatrix}8&0&3&0\\6&-1&5&3\\2&5&-2&8\end{bmatrix},\qquad
y=Xw+b\mathbf1,\qquad y^{(2)}=6w_1-w_2+5w_3+3w_4+b.
$$

For the following derivations, let $X$ **include** the constant column when an intercept is required. Write $p$ for its total column count.

| Object | Shape | Interpretation |
| --- | --- | --- |
| $X$ | $N\times p$ | A row per observation |
| $w$ | $p\times1$ | A coefficient per column |
| $y=Xw,\ t$ | $N\times1$ | Predictions and targets |
| $e=Xw-t$ | $N\times1$ | Signed residuals, using prediction minus target |
| $X^\top e$ | $p\times1$ | One sum of feature times residual per coefficient |

下文用 $J$ 表示 $\mathcal J$。合入常数列后，

$$
J(w)=\frac1{2N}\sum_{i=1}^{N}(y_i-t_i)^2
=\frac1{2N}\|Xw-t\|_2^2.
$$

这里的 $1/2$ 方便求导，$1/N$ 表示平均。加完常数列后，不能再把同一个偏置额外加一次。

### Direct Solution I · Linear Algebra 线性代数法

> - We define a cost function. This is what we’d like to minimize.
> - Solutions may be direct or iterative [p. 12](../AIP304/W2/AIP304_2026_Lecture_2.pdf#page=12)

> - We seek $w$ to minimize $\lVert Xw-t\rVert^2$, or equivalently $\lVert Xw-t\rVert$
> - Recall that the closest point $y^*=Xw^*$ in subspace $\mathrm{range}(X)$ of $\mathbb R^N$ to arbitrary point $t\in\mathbb R^N$ is found by **orthogonal projection**. [p. 13](../AIP304/W2/AIP304_2026_Lecture_2.pdf#page=13)

![Projection of the target onto the column space and the right triangle used in least squares](../AIP304/W2/image/L2/zh-p13.jpg)

For any other prediction $z=Xv$, the difference $z-y^*$ lies in that space. The cross term between $z-y^*$ and $y^*-t$ is zero. Hence

$$
\|z-t\|^2=\|z-y^*\|^2+\|y^*-t\|^2\ge\|y^*-t\|^2.
$$

> Equivalently, the columns of the design matrix $X$ are all orthogonal to $y^*-t$, and we have that: [p. 14](../AIP304/W2/AIP304_2026_Lecture_2.pdf#page=14)

$$
X^\top(Xw^*-t)=0
\quad\Longrightarrow\quad
X^\top Xw^*=X^\top t.
$$

If $X$ has full column rank, $X^\top X$ is invertible and $w^*=(X^\top X)^{-1}X^\top t$. If two columns are identical, coefficients can be transferred between them without changing predictions. A least-squares solution still exists. A pseudoinverse selects the solution of smallest Euclidean norm.

几何上要找离真实目标最近的预测向量。最优预测向量唯一，但产生它的权重可能有多组。若有常数列，残差与这一列正交，所以最优残差之和为零。

### Direct Solution II · Calculus 微积分法

> - **Partial derivative**: derivative of a multivariate function with respect to one of its arguments.
> - To compute, take the single variable derivative, pretending the other arguments are constant. [p. 15](../AIP304/W2/AIP304_2026_Lecture_2.pdf#page=15)

> - For loss derivatives, apply the **chain rule**:
> - For cost derivatives, use linearity and **average over data points**:
> - Minimum must occur at a point where **partial derivatives are zero**. [p. 16](../AIP304/W2/AIP304_2026_Lecture_2.pdf#page=16)

For one example, $\partial y/\partial w_j=x_j$ and $\partial\ell/\partial y=y-t$. The chain rule gives $\partial\ell/\partial w_j=(y-t)x_j$. For a separate bias the derivative is $y-t$.

Stacking all partial derivatives gives the gradient. An alternative derivation expands the square.

$$
\begin{aligned}
J(w)&=\frac1{2N}\left(w^\top X^\top Xw-2w^\top X^\top t+t^\top t\right),\\
\nabla J(w)&=\frac1N(X^\top Xw-X^\top t),\\
\nabla^2J(w)&=\frac1N X^\top X.
\end{aligned}
$$

For any vector $v$, $v^\top\nabla^2J\,v=\|Xv\|^2/N\ge0$. The Hessian is positive semidefinite. This makes the cost **convex**, so a zero gradient gives a global minimum. Setting the gradient to zero recovers the same normal equations.

#### Solve and Check the Residuals 补充例题

Fit $y=b+wx$ to $(0,1),(1,2),(2,2)$. The constant column comes first.

$$
X=\begin{bmatrix}1&0\\1&1\\1&2\end{bmatrix},\quad
t=\begin{bmatrix}1\\2\\2\end{bmatrix},\quad
X^\top X=\begin{bmatrix}3&3\\3&5\end{bmatrix},\quad
X^\top t=\begin{bmatrix}5\\6\end{bmatrix}.
$$

1. Solve $3b+3w=5$ and $3b+5w=6$. Subtraction gives $2w=1$, then $b=7/6$.
2. Evaluate the fitted line. $y=(7/6,10/6,13/6)^\top$.
3. The residual vector is $(1,-2,1)^\top/6$. Its dot products with both columns are zero.
4. The squared residuals sum to $6/36=1/6$. With the factor $1/(2N)$, the minimum cost is $1/36$.

### Polynomial Feature Mapping 多项式特征映射

> - The relation between the input and output may not be linear.
> - We can still use linear regression by mapping the input features to another space using **feature mapping (or basis expansion)**. [p. 19](../AIP304/W2/AIP304_2026_Lecture_2.pdf#page=19)

> - If the relationship does not look linear, we can fit a polynomial.
> - We can still use linear regression to find $w$, since $y=\phi(x)^\top w$ is linear with $w_0,w_1,\ldots$ [p. 20](../AIP304/W2/AIP304_2026_Lecture_2.pdf#page=20)

$$
\phi(x)=[1,x,x^2,\ldots,x^M]^\top,\qquad
y=\phi(x)^\top w=\sum_{j=0}^M w_jx^j.
$$

The prediction curves in $x$ but remains **linear in the coefficients**. Replace the rows of $X$ with $\phi(x^{(i)})^\top$ and the previous derivation still applies.

#### Model Complexity and Generalization 模型复杂度与泛化

> - **Underfitting** (M=0): model is too simple – does not fit the data.
> - **Overfitting** (M=9): model is too complex – fits perfectly. [p. 25](../AIP304/W2/AIP304_2026_Lecture_2.pdf#page=25)

> - As M increases, the magnitude of coefficients gets larger.
> - For M=9, the coefficients have become finely tuned to the data. [p. 26](../AIP304/W2/AIP304_2026_Lecture_2.pdf#page=26)

| Degree in pp. 21–26 | What the fitted curve does |
| ---: | --- |
| 0 | Predicts the same value everywhere. |
| 1 | Allows a slope but misses the bends in the signal. |
| 3 | Captures the main rise and fall in this example. |
| 9 | Fits the observations closely and oscillates between them. The fitted coefficients can be very large. |

![Training and test error and the polynomial fits used to illustrate model complexity](../AIP304/W2/image/L2/zh-p25.jpg)

> - The degree M of the polynomial controls the model’s complexity.
> - The value of M is a **hyperparameter** for polynomial expansion, just like k in KNN. We can tune it using a **validation set**.
> - Another approach: keep the model large, but regularize it.
> - **Regularizer**: a function that quantifies how much we prefer one hypothesis vs. another. [p. 27](../AIP304/W2/AIP304_2026_Lecture_2.pdf#page=27)

### L2 Regularized Least Squares · Ridge Regression 岭回归

> - We can encourage the weights to be small by choosing as our regularizer the $L^2$ penalty.
> - The regularized cost function makes a tradeoff between **fit to the data** and the **norm of the weights**.
> - Like $M$, $\lambda$ is a hyperparameter we can tune with a validation set. [p. 28](../AIP304/W2/AIP304_2026_Lecture_2.pdf#page=28)

$$
\mathcal R(w)=\frac12\lVert w\rVert_2^2,\qquad \mathcal J_{reg}(w)=\mathcal J(w)+\lambda\mathcal R(w).
$$

> When $\lambda>0$ (with regularization), regularized cost gives [p. 30](../AIP304/W2/AIP304_2026_Lecture_2.pdf#page=30)

$$
w_\lambda^{\mathrm{Ridge}}=\arg\min_w\left(\frac1{2N}\lVert Xw-t\rVert^2+\frac\lambda2\lVert w\rVert_2^2\right)
\overset{\text{p. 30}}{=}(X^\top X+\lambda I)^{-1}X^\top t.
$$

> The case $\lambda=0$ (no regularization) reduces to least squares solution! [p. 30](../AIP304/W2/AIP304_2026_Lecture_2.pdf#page=30)

#### Which Coefficient Multiplies $I$? 第 30 页的两种写法

**核对系数** · 上面保留了课件等号两侧的写法。左边取平均，右边对应求和形式。若 $\lambda$ 保持同一个数值，直接对左边求导，移项时会得到 $N\lambda I$。

$$
\begin{aligned}
J_\lambda(w)&=\frac1{2N}\|Xw-t\|^2+\frac\lambda2\|w\|^2,\\
\nabla J_\lambda(w)&=\frac1N X^\top(Xw-t)+\lambda w,\\
(X^\top X+N\lambda I)w^*&=X^\top t.
\end{aligned}
$$

| Data term | Penalty term | Matrix multiplying $w^*$ |
| --- | --- | --- |
| $\frac12\lVert Xw-t\rVert^2$ | $\frac\lambda2\lVert w\rVert^2$ | $X^\top X+\lambda I$ |
| $\frac1{2N}\lVert Xw-t\rVert^2$ | $\frac\lambda2\lVert w\rVert^2$ | $X^\top X+N\lambda I$ |

The slide writes the same solution for both conventions. They coincide when the regularisation coefficient for the summed loss is $N$ times the coefficient for the averaged loss.

做题先写完整目标，再求导。若只把数据项除以 $N$，正则项的相对强度发生变化。若整个目标同乘一个正常数，最优点保持不变。

For $\lambda>0$, penalising all directions makes this system positive definite even when columns are dependent. To leave an intercept unpenalised, replace $I$ in the penalty term by $\operatorname{diag}(0,1,\ldots,1)$ when the constant column is first.

### Gradient Descent 梯度下降

> - $\alpha>0$ is a **learning rate** (or step size). The larger it is, the faster $w$ changes.
> - If cost is the sum of $N$ individual losses rather than their average, smaller learning rate will be needed ($\alpha'=\alpha/N$). [p. 33](../AIP304/W2/AIP304_2026_Lecture_2.pdf#page=33)

> - Update rule in vector form:
> - So gradient descent updates w in the **direction of fastest decrease**. [p. 34](../AIP304/W2/AIP304_2026_Lecture_2.pdf#page=34)

$$
w_{\text{new}}=w-\alpha\nabla J(w)
=w-\frac\alpha N X^\top(Xw-t).
$$

> - The squared error loss of linear regression is a **convex function**.
> - Why gradient descent, if we can find the optimum directly?
> - GD can be applied to a much broader set of models
> - GD can be easier to implement than direct solutions
> - For regression in high-dimensional space, GD is more efficient than direct solution [p. 35](../AIP304/W2/AIP304_2026_Lecture_2.pdf#page=35)

求逆本身约需 $O(D^3)$ 次运算，一次全批量梯度更新约为 $O(ND)$。比较总耗时还要看构造矩阵的开销和梯度下降的迭代次数。

> The gradient descent update to minimize the $L^2$ regularized cost $J+\lambda R$ results in **weight decay**: [p. 36](../AIP304/W2/AIP304_2026_Lecture_2.pdf#page=36)

$$
w_{\text{new}}=(1-\alpha\lambda)w-\alpha\nabla J(w).
$$

#### Learning Rate (Step Size) and Training Curves 学习率与训练曲线

> - In gradient descent, the learning rate α is a hyperparameter we need to tune. Here are some things that can go wrong:
> - α too small: slow progress
> - α too large: oscillations
> - α much too large: instability
> - Good values are typically between 0.001 and 0.1. You should do a grid search if you want good performance (i.e. try 0.1, 0.03, 0.01, ...). [p. 37](../AIP304/W2/AIP304_2026_Lecture_2.pdf#page=37)

> - To diagnose optimization problems, it’s useful to look at training curves: plot the **training cost as a function of iteration**.
> - Warning: in general, it’s very hard to tell from the training curves whether an optimizer has converged. They can reveal major problems, but they **can’t guarantee convergence**. [p. 38](../AIP304/W2/AIP304_2026_Lecture_2.pdf#page=38)

### Stochastic Gradient Descent 随机梯度下降

> - Stochastic gradient descent (SGD): update the parameters based on the gradient for a **single training example**,
> - Cost of each SGD update is independent of N!
> - SGD can make significant progress before even seeing all the data!
> - Mathematical justification: if you sample a training example **uniformly at random**, the stochastic gradient is an **unbiased estimate** of the batch gradient: [p. 40](../AIP304/W2/AIP304_2026_Lecture_2.pdf#page=40)

> - Problems with using single training example to estimate gradient:
> - Variance in the estimate may be high
> - We can’t exploit efficient vectorized operations
> - Stochastic gradients computed on larger mini-batches have **smaller variance**.
> - The mini-batch size M is a hyperparameter that needs to be set.
> - **Too large**: requires more compute: e.g., it takes more memory to store the activations, and longer to compute each gradient update
> - **Too small**: can’t exploit vectorization, has high variance [p. 41](../AIP304/W2/AIP304_2026_Lecture_2.pdf#page=41)

> - Batch gradient descent moves directly downhill (locally speaking).
> - SGD takes steps in a noisy direction, but moves downhill **on average**. [p. 42](../AIP304/W2/AIP304_2026_Lecture_2.pdf#page=42)

| Method | Gradient used at one update | Consequence |
| --- | --- | --- |
| Full batch | Average over all $N$ cases | Exact training gradient at the current parameters, $O(Np)$ for this model |
| Stochastic, one example | Gradient of a uniformly sampled case $i$ | Cheap update with a noisy direction |
| Mini-batch | Average over a subset of size $M$ | Supports vectorization and usually reduces variance relative to one case |

At fixed $w$, uniform sampling gives $\mathbb E_i[\nabla\ell_i(w)]=\sum_i\nabla\ell_i(w)/N=\nabla J(w)$. An individual stochastic step can still increase the full cost. Decaying the learning rate can reduce fluctuations near the optimum.

> - Typical strategy:
> - Use a large learning rate early in training so you can get close to the optimum
> - **Gradually decay the learning rate** to reduce the fluctuations [p. 43](../AIP304/W2/AIP304_2026_Lecture_2.pdf#page=43)

#### One Gradient Step 补充例题

Take $y=wx$ without a bias, the two observations $(1,2),(2,4)$, initial $w=0$ and $\alpha=0.1$.

$$
\begin{aligned}
J(0)&=(4+16)/4=5,\\
J'(0)&=[(-2)(1)+(-4)(2)]/2=-5,\\
w_{\text{new}}&=0-0.1(-5)=0.5,\\
J(0.5)&=(1.5^2+3^2)/4=2.8125.
\end{aligned}
$$

Using the first example alone gives $w_{\text{new}}=0.2$. Using the second alone gives $0.8$. Averaging those two candidate updates gives $0.5$, exactly the full-batch result.

这里两次试算都从 $w=0$ 开始。若按顺序连续做两次 SGD，第二次要用第一次更新后的参数，结果会不同。

<a id="quiz-w2-l2"></a>

### Self-check 补充自测 · Duplicating the Training Set · 重复样本与正则化

Duplicate every row of the training set once while keeping $\lambda$ fixed. Does the ridge solution change when the data loss is averaged? What if it is summed?

<details><summary>Show answer · 展开答案与中文提示</summary>

With an average, the data term and penalty are unchanged, so the minimisers stay the same. With a sum, the data term doubles while the penalty stays fixed. Dividing the new objective by 2 shows that it has the original data term with effective penalty coefficient $\lambda/2$. The fitted weights can change.

看清数据项前面有没有 $1/N$。整份数据复制一遍，均值保持不变，总和则翻倍。

</details>

<a id="w3-l3"></a>

## L3 Linear Classifiers, Logistic Regression, Multiclass Classification 线性分类、逻辑回归与多分类

[Lecture slides](../AIP304/W3/AIP304_2026_Lecture_3.pdf) · [逐页译文](../AIP304/W3/L3.zh.md) · [Self-check](#quiz-w3-l3) · [Contents](#contents)

### Binary Linear Classification 二元线性分类

> - **Classification**: given a $D$-dimensional input $x\in\mathbb R^D$ predict a discrete-valued target
> - **Binary**: predict a binary target $t\in\{0,1\}$
> - Training examples with $t=1$ are called **positive examples**, and training examples with $t=0$ are called **negative examples**.
> - **Linear**: model prediction $y$ is a linear function of $x$, followed by a threshold $r$: [p. 3](../AIP304/W3/AIP304_2026_Lecture_3.pdf#page=3)

$$
z=w^\top x+b,\qquad y=\begin{cases}1&\text{if }z\ge r,\\0&\text{if }z<r.\end{cases}
$$

#### Simplifications 消去阈值和偏置

> - **Eliminating the threshold** · We can assume without loss of generality (WLOG) that the threshold $r=0$:
> - **Eliminating the bias** · Add a dummy feature $x_0$ which always takes the value 1. the weight $w_0=b$ is equivalent to a bias (same as linear regression) [p. 4](../AIP304/W3/AIP304_2026_Lecture_3.pdf#page=4)

先把 $r$ 移到左边，偏置变为 $b-r$。再增加常量输入 $x_0=1$，令 $w_0=b-r$。下式中的 $x,w$ 已包含常量项。

$$
z=w^\top x,\qquad y=\mathbb I[z\ge0],\qquad t\in\{0,1\}.
$$

The decision boundary is a hyperplane. In the augmented space it passes through the origin. In the original coordinates the intercept determines its position. The weight vector of the original features is normal to that boundary.

**Equality matters.** Under this lecture's convention a score of zero counts as positive. A negative example therefore requires a strict inequality.

#### NOT and AND 由逻辑表写出权重约束

> - Which conditions on $w_0,w_1$ guarantee perfect classification?
> - When $x_1=0$, need: $z=w_0x_0+w_1x_1\ge0$
> - When $x_1=1$, need: $z=w_0x_0+w_1x_1<0$
> - Example solution: $w_0=1,w_1=-2$
> - Is this the only solution? [p. 6](../AIP304/W3/AIP304_2026_Lecture_3.pdf#page=6)

NOT 要求 $w_0\ge0,\ w_0+w_1<0$。将课件的解乘以任意正数，仍然满足这两个条件。

> - Example solution: $w_0=-1.5,w_1=1,w_2=1$
> - $z=w_0x_0+w_1x_1+w_2x_2$ [p. 7](../AIP304/W3/AIP304_2026_Lecture_3.pdf#page=7)

将 AND 的四行代入后得到

| $(x_1,x_2)$ | Target | Constraint | Score |
| --- | ---: | --- | ---: |
| $(0,0)$ | 0 | $w_0<0$ | $-1.5$ |
| $(0,1)$ | 0 | $w_0+w_2<0$ | $-0.5$ |
| $(1,0)$ | 0 | $w_0+w_1<0$ | $-0.5$ |
| $(1,1)$ | 1 | $w_0+w_1+w_2\ge0$ | $0.5$ |

### The Geometric Picture 几何解释

> - Input Space, or Data Space for NOT example
> - **Training examples are points**
> - Weights (hypotheses) w can be represented by half-spaces
> - If the training examples can be perfectly separated by a linear decision rule, we say data is **linearly separable**. [p. 8](../AIP304/W3/AIP304_2026_Lecture_3.pdf#page=8)

> - Weight Space
> - **Weights (hypotheses) w are points**
> - Each training example x specifies a half-space w must lie in to be correctly classified:
> - The region satisfying all the constraints is the **feasible region**; if this region is nonempty, the problem is feasible, otw it is infeasible. [p. 9](../AIP304/W3/AIP304_2026_Lecture_3.pdf#page=9)

| View | A point represents | What produces a half-space? |
| --- | --- | --- |
| Input space | One possible input $x$ | A fixed classifier separates the two prediction regions. |
| Weight space | One candidate weight vector $w$ | A labelled training example restricts which classifiers can get it right. |

![The AND example in data space and the corresponding constraints in a slice of weight space](../AIP304/W3/image/L3/figure-11.png)

在输入空间里固定权重，问一个数据点会分到哪一类。在权重空间里固定数据，问什么权重能把这个样本分对。前者找边界，后者找所有约束的公共区域。

> - If training set is linearly separable, we could solve for w using **linear programming**
> - We could also apply an iterative procedure known as the **perceptron algorithm** (but this is primarily of historical interest). [p. 12](../AIP304/W3/AIP304_2026_Lecture_3.pdf#page=12)

### Towards Logistic Regression 从硬分类到逻辑回归

#### Attempt 1 · 0-1 Loss

> Usually, the cost J is the averaged loss over training examples; for 0-1 loss, this is the **misclassification rate**: [p. 15](../AIP304/W3/AIP304_2026_Lecture_3.pdf#page=15)

$$
\mathcal L_{0-1}(y,t)=\mathbb I[y\ne t],\qquad \mathcal J(w)=\frac1N\sum_i\mathbb I[y^{(i)}\ne t^{(i)}].
$$

> - Problem: how to optimize? In general, a hard problem (can be NP-hard)
> - This is due to the step function (0-1 loss) not being nice (continuous/smooth/convex etc) [p. 16](../AIP304/W3/AIP304_2026_Lecture_3.pdf#page=16)

对阈值判定求导，几乎处处为 0，跳变点又不可导。这样的梯度无法告诉我们怎样移动分类边界。

#### Attempt 2 · Linear Regression

> Sometimes we can replace the loss function we care about with one which is easier to optimize. This is known as **relaxation** with a **smooth surrogate loss function**. [p. 18](../AIP304/W3/AIP304_2026_Lecture_3.pdf#page=18)

> The loss function hates when you make correct predictions with high confidence! [p. 20](../AIP304/W3/AIP304_2026_Lecture_3.pdf#page=20)

举第 20 页的例子，$t=1$ 时，$z=10$ 和 $z=0$ 的平方损失分别为 $40.5$ 与 $0.5$。即使预测方向对，过大的数值也会受到很重的惩罚。

#### Attempt 3 · Logistic Activation Function

> - The **logistic function** is a kind of sigmoid, or S-shaped function:
> - $\sigma^{-1}(y)=\log(y/(1-y))$ is called the **logit**.
> - A linear model with a logistic nonlinearity is known as **log-linear**:
> - Used in this way, $\sigma$ is called an activation function. [p. 21](../AIP304/W3/AIP304_2026_Lecture_3.pdf#page=21)

令 $z=w^\top x$，继续使用已经合入偏置的输入向量。

$$
y=P(t=1\mid x)=\sigma(z)=\frac1{1+e^{-z}},\qquad
\frac{dy}{dz}=\frac{e^{-z}}{(1+e^{-z})^2}=y(1-y).
$$

Since $\sigma(0)=1/2$ and the function is increasing, a probability threshold of $1/2$ recovers the original linear boundary. The **log odds** $\log(y/(1-y))$ equal $z$.

> - For $z\ll0$, we have $\sigma(z)\approx0$.
> - If the prediction is really wrong, you should be far from a critical point (which is your candidate solution). [p. 22](../AIP304/W3/AIP304_2026_Lecture_3.pdf#page=22)

For squared error $\mathcal L_{\rm SE}=\tfrac12(y-t)^2$, the score derivative is $(y-t)y(1-y)$. With $t=1$ and $y=0.01$, its magnitude is just $0.009801$.

### Logistic Regression and Cross-Entropy Loss 逻辑回归与交叉熵

> - Because $y\in[0,1]$, we can interpret it as the estimated probability that $t=1$. If $t=0$, then we want to heavily penalize $y\approx1$.
> - **Cross-entropy loss (aka log loss)** captures this intuition: [p. 23](../AIP304/W3/AIP304_2026_Lecture_3.pdf#page=23)

$$
\mathcal L_{\rm CE}=-t\log y-(1-t)\log(1-y)
=\begin{cases}-\log y,&t=1,\\-\log(1-y),&t=0.\end{cases}
$$

> - How do we minimize the cost J for logistic regression? No direct solution.
> - However, the logistic loss is a **convex function** in w, so let’s consider the gradient descent method from the last lecture.
> - Recall: we initialize the weights to something reasonable and repeatedly adjust them in the **direction of steepest descent**.
> - A standard initialization is w = 0. (why?) [p. 25](../AIP304/W3/AIP304_2026_Lecture_3.pdf#page=25)

#### Gradient of Logistic Loss 逻辑损失的梯度

> Gradient descent (coordinatewise) update to find the weights of logistic regression: [p. 26](../AIP304/W3/AIP304_2026_Lecture_3.pdf#page=26)

$$
w_j\leftarrow w_j-\alpha\frac{\partial\mathcal J}{\partial w_j}=w_j-\frac\alpha N\sum_{i=1}^N(y^{(i)}-t^{(i)})x_j^{(i)}.
$$

**Chain rule 补充推导** · 对单个样本求导。为了同时写出偏置梯度，这里把 $b$ 单独列出，即 $z=w^\top x+b$。

Differentiate from the loss back to the score and then to the parameters.

$$
\begin{aligned}
\frac{\partial\mathcal L_{\rm CE}}{\partial z}
&=\left(-\frac{t}{y}+\frac{1-t}{1-y}\right)y(1-y)\\
&=-t(1-y)+(1-t)y=y-t,\\
\nabla_w\mathcal L_{\rm CE}&=(y-t)x,\qquad
\frac{\partial\mathcal L_{\rm CE}}{\partial b}=y-t.
\end{aligned}
$$

For $t=1$ and $y=0.01$, the score derivative is $-0.99$. A gradient step on the score would raise it. As the probability approaches the correct target, the gradient shrinks.

$y-t$ 已经包含了 sigmoid 的导数。若再乘一次 $y(1-y)$，就会错误地得到前面平方损失的梯度。

#### One Update and Its Direction 补充例题

Take $x=(2,-1)^\top$, $t=1$, $w=(0,0)^\top$, $b=0$ and $\alpha=0.2$.

1. The forward pass gives $z=0$, $y=0.5$ and loss $\log 2$.
2. The gradients are $\nabla_w\mathcal L=(-1,0.5)^\top$ and $\partial\mathcal L/\partial b=-0.5$.
3. Gradient descent gives $w'=(0.2,-0.1)^\top$ and $b'=0.1$.
4. The score becomes $0.4+0.1+0.1=0.6$. The probability becomes approximately $0.646$, so the loss falls to about $0.437$.

For the mean loss over $N$ examples with rows $x_i^\top$ in $X$, the weight gradient is $X^\top(y-t)/N$. Compare [L2](#w2-l2). Both expressions involve a residual times the input, but logistic regression applies a sigmoid before forming that residual.

### Multiclass Linear Classification 多类线性分类

> - Targets form a discrete set $\{1,\ldots,K\}$.
> - It’s often more convenient to represent them as **one-hot vectors**, or a **one-of-K encoding**: [p. 31](../AIP304/W3/AIP304_2026_Lecture_3.pdf#page=31)

> - Now there are D input dimensions and K output dimensions, so we need K×D weights, which we arrange as a **weight matrix W**.
> - Also, we have a K-dimensional vector b of **biases**. [p. 32](../AIP304/W3/AIP304_2026_Lecture_3.pdf#page=32)

> We can interpret the magnitude of $z_k$ as a measure of how much the model prefers $k$ as its prediction. [p. 33](../AIP304/W3/AIP304_2026_Lecture_3.pdf#page=33)

$\arg\max_k z_k$ 给出预测的类别。若正确类别是 $c$，则 $t_c=1$，其余分量为 0。

### Softmax Regression 多分类逻辑回归

> - We need to soften our predictions for the sake of optimization.
> - A natural activation function to use is the softmax function, a **multivariable generalization of the logistic function**:
> - Outputs can be interpreted as probabilities (**positive and sum to 1**) [p. 34](../AIP304/W3/AIP304_2026_Lecture_3.pdf#page=34)

> - If a model outputs a vector of class probabilities, we can use cross-entropy as the loss function:
> - Just like with logistic regression, we typically combine the softmax and cross-entropy into a **softmax-cross-entropy function**. [p. 35](../AIP304/W3/AIP304_2026_Lecture_3.pdf#page=35)

$$
z=Wx+b,\qquad y_k=\frac{e^{z_k}}{\sum_{j=1}^K e^{z_j}},\qquad
\mathcal L=-\sum_{k=1}^K t_k\log y_k=-\log y_c.
$$

Subtract $m=\max_j z_j$ from every score before exponentiation. The common factor $e^{-m}$ cancels and the largest exponential becomes 1. This avoids overflow and leaves the ranking unchanged.

> - Softmax regression (with dummy $x_0=1$):
> - Gradient descent updates can be derived for each row of $W$: [p. 36](../AIP304/W3/AIP304_2026_Lecture_3.pdf#page=36)

$$
\frac{\partial\mathcal L_{\mathrm{CE}}}{\partial w_k}=(y_k-t_k)x,\qquad w_k\leftarrow w_k-\frac{\alpha}{N}\sum_{i=1}^N(y_k^{(i)}-t_k^{(i)})x^{(i)}.
$$

#### Deriving the Gradient 第 37 页推导题

> Prove the gradient ? [p. 37](../AIP304/W3/AIP304_2026_Lecture_3.pdf#page=37)

Changing one score affects every probability through the denominator. The softmax Jacobian has entries

$$
\frac{\partial y_i}{\partial z_k}=y_i(\mathbb I[i=k]-y_k).
$$

For cross-entropy there is a short derivation. Use $\sum_i t_i=1$ to write the logarithm of the denominator just once.

$$
\begin{aligned}
\mathcal L&=-\sum_i t_i z_i+\log\sum_j e^{z_j},\\
\frac{\partial\mathcal L}{\partial z_k}&=-t_k+\frac{e^{z_k}}{\sum_j e^{z_j}}=y_k-t_k,\\
\nabla_W\mathcal L&=(y-t)x^\top,\qquad \nabla_b\mathcal L=y-t.
\end{aligned}
$$

**Check 补充例题.** Suppose $z=(\log2,0,0)^\top$ and class 1 is correct. The exponentials are $(2,1,1)$, so $y=(0.5,0.25,0.25)^\top$. The loss is $\log 2$ and the score gradient is $(-0.5,0.25,0.25)^\top$. The gradient components sum to zero, consistent with invariance to a common score shift.

### Limits of Linear Classification 线性分类的局限

> - Some datasets are not linearly separable, e.g. XOR
> - Visually obvious, but how to show this? [p. 38](../AIP304/W3/AIP304_2026_Lecture_3.pdf#page=38)

> - Showing that XOR is not linearly separable (**proof by contradiction**)
> - If two points lie in a half-space, line segment connecting them also lie in the same half-space.
> - Suppose there were some feasible weights (hypothesis). If the positive examples are in the positive half-space, then the green line segment must be as well.
> - Similarly, the red line segment must line within the negative half-space.
> - But the **intersection** can’t lie in both half-spaces. Contradiction! [p. 39](../AIP304/W3/AIP304_2026_Lecture_3.pdf#page=39)

The positive points $(0,1),(1,0)$ have midpoint $(0.5,0.5)$. So do the negative points $(0,0),(1,1)$. Every half-space is convex. A separating line would require this common midpoint to belong to both incompatible half-spaces.

![The extra product coordinate moves one corner of the XOR pattern out of the original plane](../AIP304/W3/image/L3/figure-40.png)

> - Sometimes we can overcome this limitation using **feature maps**, just like for linear regression. E.g., for XOR:
> - This is linearly separable. (Try it!) [p. 40](../AIP304/W3/AIP304_2026_Lecture_3.pdf#page=40)

Introduce $\psi(x)=(x_1,x_2,x_1x_2)^\top$ as on p. 40. One separating score is

$$
z=x_1+x_2-2x_1x_2-\tfrac12.
$$

Its values on $00,01,10,11$ are $-0.5,0.5,0.5,-0.5$, respectively. The product feature changes only the last corner. The model is now linear in the expanded representation.

单独在原始直线分数后接 sigmoid，阈值为 0.5 时分界线仍然不变。解决 XOR 的关键是增加能体现两个输入共同作用的特征。

<a id="quiz-w3-l3"></a>

### Self-check 补充自测 · A Confident Error · 高置信度误判

A sigmoid predicts $y=0.99$ for a case with $t=0$. Compute the derivative with respect to the score $z$ for natural-log cross-entropy and for $\frac12(y-t)^2$. Which direction should a gradient step move the score?

<details><summary>Show answer · 展开答案与中文提示</summary>

The cross-entropy derivative is $y-t=0.99$. Squared error gives $(y-t)y(1-y)=0.009801$. Both derivatives are positive, so subtracting a positive learning rate times either derivative decreases $z$. The sigmoid factor makes the squared-error correction much smaller here.

这是对激活前得分求导。若要求某个权重的梯度，还要乘上对应的输入分量。

</details>

<a id="w4-l4"></a>

## L4 Support Vector Machine, SVM Loss and Softmax Loss 支持向量机与损失函数

[Lecture slides](../AIP304/W4/AIP304_2026_Lecture_4.pdf) · [逐页译文](../AIP304/W4/L4.zh.md) · [Self-check](#quiz-w4-l4) · [Contents](#contents)

### Binary Classification with a Linear Model 二元线性分类

> - Classification: Predict a discrete-valued target
> - Binary classification: Targets t ∈ {−1,+1} or t ∈ {0,1}
> - Question: How should we choose w and b? [p. 2](../AIP304/W4/AIP304_2026_Lecture_4.pdf#page=2)

> - We can use the 0-1 loss function, and find the weights that minimize it over data points
> - But minimizing this loss is computationally difficult, and it can’t distinguish different hypotheses that achieve **the same accuracy**.
> - Let’s consider a different approach, starting from geometry of binary classifiers. [p. 3](../AIP304/W4/AIP304_2026_Lecture_4.pdf#page=3)

> There are **multiple separating hyperplanes**, described by different parameters (w, b). [p. 6](../AIP304/W4/AIP304_2026_Lecture_4.pdf#page=6)

### Optimal Separating Hyperplane 最优分离超平面

> - **Optimal Separating Hyperplane**: A hyperplane that separates two classes and maximizes **the distance to the closest point from either class**, i.e., maximize the margin of the classifier.
> - Intuitively, ensuring that a classifier is not too close to any data points leads to better generalization on the test data. [p. 8](../AIP304/W4/AIP304_2026_Lecture_4.pdf#page=8)

#### Geometry of Points and Planes 点与超平面的距离

> Recall that the decision hyperplane is **orthogonal (perpendicular)** to w. [p. 9](../AIP304/W4/AIP304_2026_Lecture_4.pdf#page=9)

> The (signed) distance of a point $x'$ to the hyperplane is [p. 10](../AIP304/W4/AIP304_2026_Lecture_4.pdf#page=10)

$$
\frac{w^\top x'+b}{\lVert w\rVert_2}.
$$

**Derivation 补充推导**

Let $f(x)=w^\top x+b$ and $H=\{x:f(x)=0\}$ with $w\ne0$. Moving a distance $r$ from a point $x_0$ on $H$ along the unit normal $w/\|w\|$ changes the score by $r\|w\|$.

$$
f\!\left(x_0+r\frac{w}{\|w\|}\right)=f(x_0)+r\|w\|=r\|w\|.
$$

Thus the signed distance of $x$ to the plane is $f(x)/\|w\|$. The unsigned distance is its absolute value. Multiplying by the true label gives a positive signed margin for a correctly classified point away from the boundary.

这里取 $t_i\in\{-1,+1\}$。用 $m_i$ 简写课件的 *algebraic margin*。

| Quantity | Formula | Interpretation |
| --- | --- | --- |
| Score | $f(x_i)$ | Which side of the plane contains $x_i$? |
| Algebraic margin | $m_i=t_i f(x_i)$ | Does the sign agree with the label, and by how much in score units? |
| Geometric margin of a case | $m_i/\lVert w\rVert$ | Signed distance measured toward the correct side |
| Margin of a separator | $\min_i m_i/\lVert w\rVert$ | Smallest of those signed distances |

Multiplying both $w$ and $b$ by a positive constant rescales every score. It leaves both the hyperplane and the geometric distances unchanged.

### Maximizing Margin as an Optimization Problem 最大间隔优化

> - Max-margin objective:
> - Plug in $C=1/\lVert w\rVert_2$ and simplify: [p. 12](../AIP304/W4/AIP304_2026_Lecture_4.pdf#page=12)

$$
\frac{t^{(i)}(w^\top x^{(i)}+b)}{\lVert w\rVert_2}\ge C
\quad\Longleftrightarrow\quad t^{(i)}(w^\top x^{(i)}+b)\ge1.
$$

![Decision plane, supporting planes and nearest training examples](../AIP304/W4/image/L4/maximum-margin.png)

> Algebraic max-margin objective: [p. 14](../AIP304/W4/AIP304_2026_Lecture_4.pdf#page=14)

$$
\min_{w,b}\lVert w\rVert_2^2\quad\text{s.t.}\quad t^{(i)}(w^\top x^{(i)}+b)\ge1,\quad i=1,\ldots,N.
$$

> - Observe: if the margin constraint is not tight for $x^{(i)}$, we could remove it from the training set and the optimal $w$ would be the same.
> - The important training examples are the ones with **algebraic margin 1**, and are called **support vectors**.
> - Hence, this algorithm is called the (hard) Support Vector Machine (SVM) (or Support Vector Classifier).
> - SVM-like algorithms are often called **max-margin** or **large-margin**. [p. 14](../AIP304/W4/AIP304_2026_Lecture_4.pdf#page=14)

第 13 页图中 $C=1/\lVert w\rVert_2$ 是从分界面到一侧支撑面的距离。两条支撑面间的宽度是 $2/\lVert w\rVert_2$。第 14 页目标写为 $\lVert w\rVert_2^2$，单独给这一目标乘上 $1/2$ 不改变硬间隔的最优解。

**Worked example 补充例题.** Consider the line $3x_1+4x_2-5=0$. Its normal has length 5. A positive point $(2,0)$ has score 1 and a negative point $(0,1)$ has score $-1$. Each has algebraic margin 1, each is $1/5$ from the line, and the distance between the two score planes is $2/5$.

题目若问某点到分界面的距离，只算一侧。若问整个间隔带的宽度，要算两侧。先把最小函数间隔归一化到 1，才能直接用 $1/\|w\|$ 表示当前训练集的几何间隔。

### Maximizing Margin for Non-Separable Data Points 软间隔

> How can we apply the max-margin principle if the data are not linearly separable? [p. 15](../AIP304/W4/AIP304_2026_Lecture_4.pdf#page=15)

> - Allow some points to be within the margin or even be misclassified; we represent this with **slack variables** $\xi_i$.
> - But constrain or penalize the total amount of slack. [p. 16](../AIP304/W4/AIP304_2026_Lecture_4.pdf#page=16)

> Soft-margin SVM objective: [p. 18](../AIP304/W4/AIP304_2026_Lecture_4.pdf#page=18)

$$
\begin{aligned}
\min_{w,b,\xi}\quad &\tfrac12\|w\|^2+\gamma\sum_i\xi_i\\
\text{subject to}\quad &m_i\ge1-\xi_i,\qquad \xi_i\ge0.
\end{aligned}
$$

> - $\gamma$ is a hyperparameter that trades off the margin with the amount of slack.
> - For $\gamma=0$, we’ll get $w=0$. (why?)
> - As $\gamma\to\infty$, we get the hard-margin objective. [p. 18](../AIP304/W4/AIP304_2026_Lecture_4.pdf#page=18)

**Questions from p. 18.** At $\gamma=0$ slack is free. Choosing $w=0$ and taking sufficiently large slacks is feasible and minimises the norm. As $\gamma$ grows, the cost of violations increases. On separable data the solution can approach the hard-margin solution. If the data are inseparable, increasing the penalty cannot make zero violation feasible.

本讲把单侧几何间隔写作 $C$，把对松弛的惩罚系数写作 $\gamma$。辨认符号时看它出现在距离公式里，还是乘在松弛量前面。

#### From Margin Violation to Hinge Loss 从违反间隔到合页损失

> Let’s simplify the soft margin constraint by eliminating $\xi_i$. Recall: [p. 19](../AIP304/W4/AIP304_2026_Lecture_4.pdf#page=19)

For fixed $w,b$ and $\gamma>0$, increasing an already feasible slack increases the objective. The smallest possible value satisfies both lower bounds, giving

$$
\xi_i^*=\max(0,1-m_i)=\underbrace{\max(0,1-t_i f(x_i))}_{\text{hinge loss}}.
$$

| Algebraic margin $m_i$ | Minimum slack | Interpretation |
| ---: | ---: | --- |
| 1.4 | 0 | Correct, beyond the supporting plane |
| 1 | 0 | On the supporting plane |
| 0.4 | 0.6 | Correct, inside the margin band |
| 0 | 1 | On the decision boundary |
| $-0.3$ | 1.3 | Wrong side of the boundary |

> - The loss function $\mathcal L_H(y,t)=\max\{0,1-ty\}$ is called the **hinge loss**.
> - Hence, the soft-margin SVM can be seen as a linear classifier with hinge loss and an $L_2$ regularizer. [p. 20](../AIP304/W4/AIP304_2026_Lecture_4.pdf#page=20)

This explains how a correct prediction can still incur a loss. Dividing the objective by $\gamma>0$ gives

$$
\sum_i\max(0,1-t_i f(x_i))+\frac{1}{2\gamma}\|w\|^2.
$$

### Multiclass SVM Loss 多分类合页损失

> - Suppose: 3 training examples, 3 classes.
> - Given an example $(x_i,y_i)$, where $x_i$ is the image and $y_i$ is the (integer) label.
> - and using the shorthand for the scores vector: $s=f(x_i,W)$
> - The SVM loss has the form: [p. 21](../AIP304/W4/AIP304_2026_Lecture_4.pdf#page=21)

$$
L_i=\sum_{j\ne y_i}\max(0,s_j-s_{y_i}+1).
$$

二分类公式里的 $y$ 表示得分。多分类题里的 $y_i$ 表示正确类别的下标，正确类得分为 $s_{y_i}$。每个错误类先单独与它比较，取正部后再相加。

#### Three Images on pp. 21–25 课件逐项演算

| Score row | Cat image | Car image | Frog image |
| --- | ---: | ---: | ---: |
| Cat | **3.2** | 1.3 | 2.2 |
| Car | 5.1 | **4.9** | 2.5 |
| Frog | $-1.7$ | 2.0 | **$-3.1$** |

> and the full training loss is the mean over all examples in the training data: [p. 25](../AIP304/W4/AIP304_2026_Lecture_4.pdf#page=25)

Read **one column** at a time. With $[u]_+=\max(0,u)$,

$$
\begin{aligned}
L_{\rm cat}&=[5.1-3.2+1]_++[-1.7-3.2+1]_+=2.9+0,\\
L_{\rm car}&=[1.3-4.9+1]_++[2.0-4.9+1]_+=0+0,\\
L_{\rm frog}&=[2.2-(-3.1)+1]_++[2.5-(-3.1)+1]_+=6.3+6.6,\\
L&=(2.9+0+12.9)/3\approx5.27.
\end{aligned}
$$

For each strictly active comparison, the derivative with respect to $s_j$ is $+1$ and the contribution to the correct score derivative is $-1$. The three score gradients in row order are $(-1,1,0)$, $(0,0,0)$ and $(1,1,-2)$. Exactly at the hinge, a subgradient convention is needed.

![Three score columns and their individual multiclass hinge losses](../AIP304/W4/image/L4/multiclass-svm-example.png)

#### Five Variations on pp. 26–30 五种变式

> Q: what if the sum was instead over all classes? (including $j=y_i$) [p. 26](../AIP304/W4/AIP304_2026_Lecture_4.pdf#page=26)

> Q2: what if we used a mean instead of a sum here [p. 27](../AIP304/W4/AIP304_2026_Lecture_4.pdf#page=27)

> Q3: what if we used $L_i=\sum_{j\ne y_i}\max(0,s_j-s_{y_i}+1)^2$ [p. 28](../AIP304/W4/AIP304_2026_Lecture_4.pdf#page=28)

> Q4: what is the min/max possible loss [p. 29](../AIP304/W4/AIP304_2026_Lecture_4.pdf#page=29)

> Q5: usually at initialization $W$ are small numbers so all $s$ ~=0. What is the loss? [p. 30](../AIP304/W4/AIP304_2026_Lecture_4.pdf#page=30)

**Answers 补充解答** · 下表用 $c=y_i$ 表示正确类别。

| Variation | Consequence |
| --- | --- |
| Include the correct class in the sum | It contributes $[s_c-s_c+1]_+=1$ to each loss. The gradient is unchanged. |
| Average the $K-1$ comparisons | Both data loss and its gradient scale by $1/(K-1)$. A separate fixed regulariser becomes relatively stronger. |
| Square each positive hinge | Severe violations cost more. For the frog, $6.3^2+6.6^2=83.25$. |
| Find the possible range | Zero is attainable. There is no finite upper bound for unrestricted scores. |
| Initialise all scores near zero | Every incorrect class contributes approximately 1, giving approximately $K-1$. |

### Softmax Classifier (Multinomial Logistic Regression) 多项逻辑回归

> scores = **unnormalized log probabilities** of the classes. [p. 32](../AIP304/W4/AIP304_2026_Lecture_4.pdf#page=32)

> Want to maximize the log likelihood, or (for a loss function) to minimize the **negative log likelihood of the correct class**: [p. 35](../AIP304/W4/AIP304_2026_Lecture_4.pdf#page=35)

$$
P(Y=k\mid X=x_i)=\frac{e^{s_k}}{\sum_j e^{s_j}},\qquad L_i=-\log P(Y=y_i\mid X=x_i).
$$

> - unnormalized log probabilities
> - exp
> - unnormalized probabilities
> - normalize
> - probabilities
> - $L_i=-\log(0.13)=0.89$ [p. 39](../AIP304/W4/AIP304_2026_Lecture_4.pdf#page=39)

For the cat image the softmax weights are approximately $(24.53,164.02,0.18)$. Normalising gives $p_{\rm cat}\approx0.130$, $p_{\rm car}\approx0.869$ and a small positive probability for the frog. Rounding that last probability to 0.00 hides its actual value.

$$
-\log_{10}(0.13)\approx0.89,\qquad -\ln(0.13)\approx2.04.
$$

Page 39 reports 0.89. The displayed result on p. 42 is also consistent with base 10. If using the natural-logarithm gradient $y-t$ from L3, divide it by $\ln 10$ to obtain the gradient for base 10.

> Q: What is the min/max possible loss $L_i$? [p. 40](../AIP304/W4/AIP304_2026_Lecture_4.pdf#page=40)

> Q5: usually at initialization $W$ are small numbers, so all $s$ ~= 0. What is the loss? [p. 41](../AIP304/W4/AIP304_2026_Lecture_4.pdf#page=41)

当 $K>1$ 且所有得分有限时，正确类的概率严格介于 0 和 1。损失可无限接近 0，没有有限上界。各类得分相等时，正确类概率为 $1/K$，损失为 $\log K$。

### SVM & Softmax 两种损失的比较

#### A Zero-Based Label 第 42 页的下标

> - matrix multiply + bias offset
> - hinge loss (SVM)
> - cross-entropy loss (Softmax) [p. 42](../AIP304/W4/AIP304_2026_Lecture_4.pdf#page=42)

$$
Wx_i+b=\begin{bmatrix}0.01&-0.05&0.1&0.05\\0.7&0.2&0.05&0.16\\0&-0.45&-0.2&0.03\end{bmatrix}
\begin{bmatrix}-15\\22\\-44\\56\end{bmatrix}+\begin{bmatrix}0\\0.2\\-0.3\end{bmatrix}=\begin{bmatrix}-2.85\\0.86\\0.28\end{bmatrix}.
$$

The scores are $(-2.85,0.86,0.28)$. With **zero-based indexing** the label 2 selects the third score, $0.28$.

1. Hinge loss is $[-2.85-0.28+1]_++[0.86-0.28+1]_+=1.58$.
2. The slide displays $(0.016,0.631,0.353)$ after normalisation. Keeping the exponentials at full precision gives approximately $(0.015449,0.631163,0.353387)$.
3. Using the displayed target probability gives $-\log_{10}(0.353)\approx0.452$ or $-\ln(0.353)\approx1.041$. Without intermediate rounding the two losses are approximately $0.45175$ and $1.04019$.

先根据标签下标选出正确类别，再看题目使用的对数底。计算器保留中间结果，最后一步再取小数位。

#### Small Score Changes 第 44 页的扰动

> Q: suppose I take a datapoint and I jiggle a bit (changing its score slightly). What happens to the loss in both cases? [p. 44](../AIP304/W4/AIP304_2026_Lecture_4.pdf#page=44)

All three examples have the first class as target and zero hinge loss. Their **sensitivity** differs.

| Scores | Effect of a small relative change |
| --- | --- |
| $(10,-2,3)$ | Both gaps exceed 1, so small changes leave hinge loss at zero. Softmax can still change. |
| $(10,9,9)$ | Both gaps equal 1. Raising one competing score by $0.1$ adds $0.1$ to hinge loss. |
| $(10,-100,-100)$ | The gaps are enormous. Small changes keep hinge loss at zero and barely alter the softmax probabilities. |

With $K$ equal scores, the unit-gap hinge loss is $K-1$ and natural-log cross-entropy is $\ln K$. Adding the same number to every score leaves both losses unchanged.

合页损失只检查正确类有没有领先到规定的间隔。交叉熵还区分正确类获得了多少概率。多类有限得分下，交叉熵可以趋近于零，而合页损失在达到间隔时就能等于零。

<a id="quiz-w4-l4"></a>

### Self-check 补充自测 · Reaching the Margin · 恰好达到间隔

Take scores $(2,1,0)$ with the first class correct and unit margin. Find the multiclass hinge loss and natural-log softmax loss. What happens to the hinge loss if the second score increases by 0.1?

<details><summary>Show answer · 展开答案与中文提示</summary>

The two hinge terms are $[1-2+1]_+=0$ and $[0-2+1]_+=0$. The softmax loss is $\ln(1+e^{-1}+e^{-2})\approx0.408$. Raising the second score to 1.1 makes its hinge term 0.1, even though the predicted class has stayed the same.

第一项原本正好落在折点。预测类别可以保持不变，间隔却已经受到破坏。

</details>

<a id="w5-l5"></a>

## L5 Neural Network and Back Propagation 神经网络与反向传播

[Lecture slides](../AIP304/W5/AIP304_2026_Lecture_5.pdf) · [逐页译文](../AIP304/W5/L5.md) · [Self-check](#quiz-w5-l5) · [Contents](#contents)

### Neural Network 网络结构

> - (**Before**) Linear score function: $f=Wx$
> - (**Now**) 2-layer Neural Network: $f=W_2\max(0,W_1x)$
> - or 3-layer Neural Network: $f=W_3\max(0,W_2\max(0,W_1x))$ [p. 5](../AIP304/W5/AIP304_2026_Lecture_5.pdf#page=5)

> Neural Network: without the brain stuff [p. 4](../AIP304/W5/AIP304_2026_Lecture_5.pdf#page=4)

第 4 页图中 $h$ 是隐藏层，$s$ 表示得分。把上面的两层模型拆开计算。

$$
h=\max(0,W_1x),\qquad s=W_2h,\qquad
s=W_2\max(0,W_1x).
$$

The maximum is applied element by element. An input of length 3072 becomes 100 hidden activations, then 10 scores.

| Object | Shape | Function |
| --- | --- | --- |
| $x$ | $3072\times1$ | Original input |
| $W_1$ | $100\times3072$ | Forms one weighted sum per hidden unit |
| $h$ | $100\times1$ | Contains the rectified sums |
| $W_2$ | $10\times100$ | Combines the hidden features for each class |
| $s$ | $10\times1$ | Class scores before a loss or a probability map |

**Why introduce a nonlinearity?** With linear hidden units, $W_2(W_1x+b_1)+b_2=(W_2W_1)x+(W_2b_1+b_2)$. The result is still one affine transformation. A ReLU changes which units are active depending on the input, allowing different linear pieces in different regions.

> - “2-layer Neural Net”, or “1-hidden-layer Neural Net”
> - “3-layer Neural Net”, or “2-hidden-layer Neural Net”
> - “Fully-connected” layers [p. 7](../AIP304/W5/AIP304_2026_Lecture_5.pdf#page=7)

> Example Feed-forward computation of a Neural Network [p. 8](../AIP304/W5/AIP304_2026_Lecture_5.pdf#page=8)

> - `# forward-pass of a 3-layer neural network:`
> - `f = lambda x: 1.0/(1.0 + np.exp(-x)) # activation function (use sigmoid)`
> - `x = np.random.randn(3, 1) # random input vector of three numbers (3x1)`
> - `h1 = f(np.dot(W1, x) + b1) # calculate first hidden layer activations (4x1)`
> - `h2 = f(np.dot(W2, h1) + b2) # calculate second hidden layer activations (4x1)`
> - `out = np.dot(W3, h2) + b3 # output neuron (1x1)` [p. 8](../AIP304/W5/AIP304_2026_Lecture_5.pdf#page=8)

课件只统计带参数的层。“两层网络”有一个隐藏层和一个输出层。第 8 页的 $3\to4\to4\to1$ 例子有两个隐藏层，每层使用 sigmoid，最后一个输出是线性得分。

#### Activation Functions 激活函数

> - Sigmoid $\sigma(x)=1/(1+e^{-x})$
> - tanh $\tanh(x)$
> - ReLU $\max(0,x)$
> - Leaky ReLU $\max(0.1x,x)$
> - Maxout $\max(w_1^\top x+b_1,w_2^\top x+b_2)$
> - ELU $f(x)=\begin{cases}x&\text{if }x>0\\\alpha(\exp(x)-1)&\text{if }x\le0\end{cases}$ [p. 6](../AIP304/W5/AIP304_2026_Lecture_5.pdf#page=6)

**Local derivatives 补充求导表**

| Function | Forward value at $u$ | Local derivative away from a kink |
| --- | --- | --- |
| Sigmoid | $a=(1+e^{-u})^{-1}$ | $a(1-a)$ |
| Tanh | $a=\tanh u$ | $1-a^2$ |
| ReLU | $\max(0,u)$ | 1 when positive, 0 when negative |
| Leaky ReLU on p. 6 | $\max(0.1u,u)$ | 1 when positive, 0.1 when negative |
| ELU | $u$ if $u>0$, otherwise $\alpha(e^u-1)$ | 1 or $\alpha e^u$ |
| Maxout | Maximum of several affine functions | Derivative of the unique winning function |

The derivative of sigmoid becomes small in both tails. ReLU passes a positive input's gradient through unchanged but blocks the negative side. At zero or at a tie the implementation needs a convention.

### Computational Graph 计算图

> - $s=f(x;W)=Wx$ · scores function
> - $L_i=\sum_{j\ne y_i}\max(0,s_j-s_{y_i}+1)$ · SVM loss
> - $L=\frac1N\sum_{i=1}^N L_i+\sum_k\lVert W_k\rVert^2$ · data loss + regularization
> - want $\nabla_W L$ [p. 9](../AIP304/W5/AIP304_2026_Lecture_5.pdf#page=9)

> Computational Graph [p. 10](../AIP304/W5/AIP304_2026_Lecture_5.pdf#page=10)

第 10 页的图有两条从 $W$ 到 $L$ 的路径。一条经过类别得分和 hinge loss，另一条经过 $R(W)$。求导时要把两条路径的贡献相加。

#### Chain Rule 链式法则

> - activations
> - “local gradient”
> - gradients [p. 29](../AIP304/W5/AIP304_2026_Lecture_5.pdf#page=29)

$$
\frac{\partial L}{\partial x}=\frac{\partial L}{\partial z}\frac{\partial z}{\partial x},\qquad \frac{\partial L}{\partial y}=\frac{\partial L}{\partial z}\frac{\partial z}{\partial y}.
$$

**补充记号** · 图中绿色箭头代表 activations，红色箭头代表 gradients。前向时保存节点值，反向时将上游梯度乘以 local gradient。以下用 $\bar u=\partial L/\partial u$ 简写。

$$
z=f(x,y),\qquad
\bar x\mathrel{+}=\bar z\,\frac{\partial z}{\partial x},\qquad
\bar y\mathrel{+}=\bar z\,\frac{\partial z}{\partial y}.
$$

若同一变量出现在多个分支，梯度要把每条路径的贡献相加。从最终标量处以 $\bar L=1$ 开始，其他累加量从 0 开始。

#### A Sum Followed by a Product 第 13–24 页

> - $f(x,y,z)=(x+y)z$
> - e.g. $x=-2,y=5,z=-4$ [p. 13](../AIP304/W5/AIP304_2026_Lecture_5.pdf#page=13)

> - $q=x+y$ · $\frac{\partial q}{\partial x}=1,\ \frac{\partial q}{\partial y}=1$
> - $f=qz$ · $\frac{\partial f}{\partial q}=z,\ \frac{\partial f}{\partial z}=q$
> - Chain rule: $\frac{\partial f}{\partial y}=\frac{\partial f}{\partial q}\frac{\partial q}{\partial y}$ [p. 24](../AIP304/W5/AIP304_2026_Lecture_5.pdf#page=24)

> Want: $\frac{\partial f}{\partial x},\frac{\partial f}{\partial y},\frac{\partial f}{\partial z}$ [p. 24](../AIP304/W5/AIP304_2026_Lecture_5.pdf#page=24)

**读图核对** · 令 $q=x+y$，先算绿字，再逆序算红字。

1. The forward values are $q=3$ and $f=3(-4)=-12$.
2. Begin at $f$ with $\bar f=1$. The product gives $\bar q=z\bar f=-4$ and $\bar z=q\bar f=3$.
3. The sum gives $\bar x=\bar q=-4$ and $\bar y=\bar q=-4$.

![Forward values in green and derivatives in red for the sum and product graph](../AIP304/W5/image/L5/zh-p24.jpg)

As a check, raising $x$ by 0.1 raises $q$ by 0.1. Multiplication by $-4$ then drops the output by 0.4. The sign and magnitude agree with $\bar x$.

#### Grouping a Sigmoid into One Node 第 31–45 页

> - $f(x)=e^x\quad\rightarrow\quad\frac{df}{dx}=e^x$
> - $f_a(x)=ax\quad\rightarrow\quad\frac{df}{dx}=a$
> - $f(x)=\frac1x\quad\rightarrow\quad\frac{df}{dx}=-1/x^2$
> - $f_c(x)=c+x\quad\rightarrow\quad\frac{df}{dx}=1$ [p. 34](../AIP304/W5/AIP304_2026_Lecture_5.pdf#page=34)

> - [local gradient] x [its gradient]
> - [1] x [0.2] = 0.2
> - [1] x [0.2] = 0.2 (both inputs!) [p. 41](../AIP304/W5/AIP304_2026_Lecture_5.pdf#page=41)

> - Another example: $f(w,x)=\frac{1}{1+e^{-(w_0x_0+w_1x_1+w_2)}}$
> - [local gradient] x [its gradient]
> - x0: [2] x [0.2] = 0.4
> - w0: [-1] x [0.2] = -0.2 [p. 43](../AIP304/W5/AIP304_2026_Lecture_5.pdf#page=43)

The symbols here follow the slide. The bias is $w_2$. The symbol $x_0$ now denotes the first actual input.

$$
\begin{aligned}
z&=w_0x_0+w_1x_1+w_2=2(-1)+(-3)(-2)-3=1,\\
f&=\frac1{1+e^{-z}}\approx0.73106.
\end{aligned}
$$

> - sigmoid function
> - $\frac{d\sigma(x)}{dx}=\frac{e^{-x}}{(1+e^{-x})^2}=(1-\sigma(x))\sigma(x)$
> - sigmoid gate [p. 44](../AIP304/W5/AIP304_2026_Lecture_5.pdf#page=44)

> $(0.73)*(1-0.73)=0.2$ [p. 45](../AIP304/W5/AIP304_2026_Lecture_5.pdf#page=45)

图中的 $0.2$ 为近似值。下面保留更多小数，先拆成倒数、加法、指数等基本运算，再核对结果。

With $\bar f=1$, differentiating the reciprocal, addition, exponential and negation in reverse order gives

$$
\bar z=-\frac{1}{(1+e^{-z})^2}\ e^{-z}(-1)
=f(1-f)\approx0.19661.
$$

The five remaining derivatives now use only sums and products.

| Variable | Local contribution | Result |
| --- | --- | ---: |
| $w_0$ | $x_0\bar z$ | $-0.19661$ |
| $w_1$ | $x_1\bar z$ | $-0.39322$ |
| $w_2$ | $\bar z$ | $0.19661$ |
| $x_0$ | $w_0\bar z$ | $0.39322$ |
| $x_1$ | $w_1\bar z$ | $-0.58984$ |

这里求的是 sigmoid 输出本身的导数。若后面还有交叉熵，需要继续乘损失对输出的导数，化简后才得到 L3 的 $y-t$。

### Patterns in Backward Flow 反向传播中的运算节点

> - add gate: **gradient distributor**
> - max gate: **gradient router**
> - mul gate: gradient... **“switcher”**? [p. 46](../AIP304/W5/AIP304_2026_Lecture_5.pdf#page=46)

| Gate | Forward | Contributions to its inputs |
| --- | --- | --- |
| Addition | $z=x+y$ | $\bar z$ to each input |
| Multiplication | $z=xy$ | $y\bar z$ to $x$, $x\bar z$ to $y$ |
| Maximum | $z=\max(x,y)$ | All of $\bar z$ to the unique winner, zero to the other |
| Exponential | $z=e^x$ | $z\bar z$ to $x$ |
| Reciprocal | $z=1/x$ | $-\bar z/x^2$ to $x$ |

加法节点前向把两个数相加，反向给每个输入一份完整梯度。若同一个变量在图中被用过多次，反向则把各条路径的贡献相加。

#### Gates in Combination 第 46 页

For $f=2[xy+\max(z,w)]$ and $(x,y,z,w)=(3,-4,2,-1)$, the product is $-12$ and $z$ wins the maximum. The result is $-20$. The outer factor 2 reaches both inputs of the sum, so

$$
(\bar x,\bar y,\bar z,\bar w)=(2y,2x,2,0)=(-8,6,2,0).
$$

### Exercise 1 · Pooling Units 池化单元

> Pooling units take $n$ values $x_i$, $i\in[1,n]$ and compute a scalar output whose value is **invariant to permutations of the inputs**. [p. 47](../AIP304/W5/AIP304_2026_Lecture_5.pdf#page=47)

> 1. The Lp-pooling module takes positive inputs and computes $y=(\sum_i x_i^p)^{1/p}$, assuming we know that $y'=\frac{\partial L}{\partial y}$, what is $x_i'=\frac{\partial L}{\partial x_i}$ ?
> 2. The log-average module computes $y=\frac1\beta\ln(\frac1n\sum_i\exp(\beta x_i))$, assuming we know that $y'=\frac{\partial L}{\partial y}$, what is $x_i'=\frac{\partial L}{\partial x_i}$ ? [p. 47](../AIP304/W5/AIP304_2026_Lecture_5.pdf#page=47)

**Solution 补充解答** · 题干里的 $y'$ 和 $x_i'$ 对应下式的 $\bar y$ 和 $\bar x_i$。

For positive inputs and $p>0$, set $S=\sum_j x_j^p$ and $y=S^{1/p}$. Given $\bar y$, use the power rule twice.

$$
\bar x_i=\bar y\frac1p S^{1/p-1}p x_i^{p-1}
=\bar y\,x_i^{p-1}y^{1-p}.
$$

For $p=2$, the multiplier is $x_i/\|x\|_2$. For the **log-average** expression with $\beta\ne0$,

$$
\begin{aligned}
y&=\frac1\beta\ln\left(\frac1n\sum_j e^{\beta x_j}\right),\\
\bar x_i&=\bar y\,\frac1\beta
\frac{\beta e^{\beta x_i}/n}{\sum_j e^{\beta x_j}/n}
=\bar y\frac{e^{\beta x_i}}{\sum_j e^{\beta x_j}}.
\end{aligned}
$$

The multipliers in the second case are softmax probabilities and sum to 1. Equal inputs each receive $\bar y/n$. For a large positive $\beta$ the largest input receives most of the gradient if it is unique.

### Gradients for Vectorized Code 向量化运算的梯度

> - Gradients for vectorized code ($x$, $y$, $z$ are now vectors)
> - This is now the **Jacobian matrix** (derivative of each element of $z$ w.r.t. each element of $x$) [p. 48](../AIP304/W5/AIP304_2026_Lecture_5.pdf#page=48)

> - 4096-d input vector
> - $f(x)=\max(0,x)$ (elementwise)
> - 4096-d output vector [p. 49](../AIP304/W5/AIP304_2026_Lecture_5.pdf#page=49)

> - Q: what is the size of the Jacobian matrix
> - [4096 x 4096!]
> - Q2: what does it look like? [p. 51](../AIP304/W5/AIP304_2026_Lecture_5.pdf#page=51)

**Answer 补充解答** · The Jacobian is diagonal. Its diagonal entries are 1 for positive inputs and 0 for negative inputs. At zero, the derivative requires a convention.

按 $J_{ij}=\partial f_i/\partial x_j$ 定义，列梯度写成 $\nabla_x L=J^\top\nabla_f L$。本例中 $J$ 是对角矩阵，转置后相同。

> - in practice we process an entire minibatch (e.g. 100) of examples at one time:
> - i.e. Jacobian would technically be a [409,600 x 409,600] matrix [p. 52](../AIP304/W5/AIP304_2026_Lecture_5.pdf#page=52)

对 100 个样本的 4096 个分量逐元素做 ReLU，每个分量只依赖对应的输入。直接用正值掩码处理梯度即可。

#### Linear Layer 补充推导

For $q=Wx+b$ with $W\in\mathbb R^{m\times n}$ and $g=\nabla_q L\in\mathbb R^m$,

$$
\boxed{\nabla_W L=gx^\top,\qquad \nabla_x L=W^\top g,\qquad \nabla_b L=g.}
$$

A weight $W_{ij}$ affects just $q_i$, giving the product $g_i x_j$. Input $x_j$ can affect every $q_i$, so its derivative sums $\sum_i W_{ij}g_i$. A shared bias receives contributions from all examples that use it. Apply the factor $1/N$ once if the objective is an average.

#### Squared Norm of a Matrix Product 第 56–68 页

> A vectorized example: $f(x,W)=\lVert W\cdot x\rVert^2=\sum_{i=1}^n(W\cdot x)_i^2$ [p. 56](../AIP304/W5/AIP304_2026_Lecture_5.pdf#page=56)

$$
W=\begin{bmatrix}0.1&0.5\\-0.3&0.8\end{bmatrix},\qquad
x=\begin{bmatrix}0.2\\0.4\end{bmatrix},\qquad f=\|Wx\|^2.
$$

1. Compute $q=Wx=(0.22,0.26)^\top$. Then $f=0.0484+0.0676=0.116$.
2. Differentiate the squared norm. $g=2q=(0.44,0.52)^\top$.
3. Use the outer product for the weight matrix, then sum the appropriate paths for the input.

> - $q=W\cdot x$
> - $f(q)=\lVert q\rVert^2=q_1^2+\cdots+q_n^2$
> - $\frac{\partial f}{\partial q_i}=2q_i$
> - $\nabla_q f=2q$ [p. 60](../AIP304/W5/AIP304_2026_Lecture_5.pdf#page=60)

> - $\frac{\partial q_k}{\partial W_{i,j}}=\mathbf{1}_{k=i}x_j$
> - $\frac{\partial f}{\partial W_{i,j}}=\sum_k\frac{\partial f}{\partial q_k}\frac{\partial q_k}{\partial W_{i,j}}=\sum_k(2q_k)(\mathbf{1}_{k=i}x_j)=2q_i x_j$ [p. 64](../AIP304/W5/AIP304_2026_Lecture_5.pdf#page=64)

> - $\nabla_W f=2q\cdot x^\top$
> - **Always check**: The gradient with respect to a variable should have the same shape as the variable [p. 65](../AIP304/W5/AIP304_2026_Lecture_5.pdf#page=65)

> - $\frac{\partial q_k}{\partial x_i}=W_{k,i}$
> - $\frac{\partial f}{\partial x_i}=\sum_k\frac{\partial f}{\partial q_k}\frac{\partial q_k}{\partial x_i}=\sum_k2q_k W_{k,i}$
> - $\nabla_x f=2W^\top\cdot q$ [p. 68](../AIP304/W5/AIP304_2026_Lecture_5.pdf#page=68)

$$
\begin{aligned}
\nabla_Wf&=\begin{bmatrix}0.44\\0.52\end{bmatrix}
\begin{bmatrix}0.2&0.4\end{bmatrix}
=\begin{bmatrix}0.088&0.176\\0.104&0.208\end{bmatrix},\\
\nabla_xf&=\begin{bmatrix}0.1&-0.3\\0.5&0.8\end{bmatrix}
\begin{bmatrix}0.44\\0.52\end{bmatrix}
=\begin{bmatrix}-0.112\\0.636\end{bmatrix}.
\end{aligned}
$$

![Completed matrix gradient graph showing the values of the input and weight gradients](../AIP304/W5/image/L5/zh-p68.jpg)

**Check the shape and the paths.** The gradient of a scalar with respect to $W$ must have the shape of $W$. If $W$ also occurs in a penalty $\lambda\|W\|^2/2$, add $\lambda W$ to the data gradient. Backpropagation computes these derivatives. The optimiser subsequently uses them to change the weights.

<a id="quiz-w5-l5"></a>

### Self-check 补充自测 · A Variable Used Twice · 共享变量与梯度累加

Let $q=wx$, $L=q^2+q$, $w=2$ and $x=3$. A classmate computes $\partial L/\partial w=36$. Which path is missing, and what is the correct result?

<details><summary>Show answer · 展开答案与中文提示</summary>

The forward value is $q=6$. The two branches contribute $2q=12$ and 1 to $\partial L/\partial q$. Summing them gives 13, then multiplying by $x$ gives $\partial L/\partial w=39$. The missing linear branch contributes 3 to the weight gradient.

同一个变量向前分成两路，反向时就要先把两条路的贡献相加。每条路径内部仍按链式法则相乘。

</details>

<a id="w6-l6"></a>

## L6 Convolutional Neural Network 卷积神经网络

[Lecture slides](../AIP304/W6/AIP304_2026_Lecture_6%20Present.pdf) · [逐页译文](../AIP304/W6/L6.md) · [Self-check](#quiz-w6-l6) · [Contents](#contents)

### Computer Vision Problems 图像输入的两个问题

> - Fully-connected neural networks:
> - every unit in one layer is connected to every unit in the layer before
> - What if the input is an image? [p. 4](../AIP304/W6/AIP304_2026_Lecture_6%20Present.pdf#page=4)

> An image is a 3 dimensional tensor [p. 6](../AIP304/W6/AIP304_2026_Lecture_6%20Present.pdf#page=6)

第 6 页的 $100\times100$ RGB 图像有三个颜色通道。展开后是 $100\times100\times3=30\,000$ 个数。

#### In-Class Quiz 1

> Why might flattening an image and feeding it into a fully-connected neural network be a bad idea? [p. 7](../AIP304/W6/AIP304_2026_Lecture_6%20Present.pdf#page=7)

> - For a 200 × 200 image = 40,000 pixels
> - if we connect them all to 40,000 hidden units
> - there will be **1.6 billion connections** just from input to the first hidden layer [p. 8](../AIP304/W6/AIP304_2026_Lecture_6%20Present.pdf#page=8)

> - Fully-connected neural networks are often **overparametrized**
> - too many weights
> - too little data
> - very slow to train
> - even too slow to use
> - may fail to converge or even fit in GPU memory [p. 9](../AIP304/W6/AIP304_2026_Lecture_6%20Present.pdf#page=9)

> - After learning, would a feed-forward neural network classify an image of the same mushroom in a different location correctly?
> - Features in this kind of data are not independent – they have **locality**
> - Fully-connected neural networks does not remember this ordering [p. 11](../AIP304/W6/AIP304_2026_Lecture_6%20Present.pdf#page=11)

一张图换个位置后，蘑菇对应的像素会连到另一组全连接权重。图像中邻近像素之间的关系和同一特征在不同位置重复出现的规律，都值得利用。

### Convolutional Layer Ideas 卷积层

> - **Local connectivity** · hidden unit connects only to small patch of units in previous layer
> - improves the overparametrization problem, and speeds up both the forward pass and the training considerably
> - **Shared weights** · groups of hidden units share same set of input weights, called a **kernel, or filter, or mask**, learn several filters, each filter operates on every patch
> - also improves the overparametrization problem, because shared weights means fewer weights [p. 21](../AIP304/W6/AIP304_2026_Lecture_6%20Present.pdf#page=21)

局部连接限制每次看多少像素。权重共享决定不同位置是否重复使用同一组参数。只做到局部连接也可以让不同位置各有一套权重，所以这两个概念要分别解释。

> - Do that for every such n x n neighborhood and set weights of the incoming connections to be the same for each of the hidden layer nodes
> - in our example, how many hidden layer units?
> - how many weights?
> - Add another channel
> - how many extra weights? [p. 14](../AIP304/W6/AIP304_2026_Lecture_6%20Present.pdf#page=14)

**Reading p. 14.** For a $5\times5$ single-channel image, a $2\times2$ filter has four weights. With unit stride and no padding, there are four legal positions per axis. That makes 16 output units sharing four weights. Adding one filter adds 16 outputs but just four new weights and an optional bias.

### Patch Learning and Convolution 局部窗口与卷积

> - Consider one filter in the first layer
> - Take a patch as input, and learn the corresponding weights
> - Apply activation/non-linearity [p. 23](../AIP304/W6/AIP304_2026_Lecture_6%20Present.pdf#page=23)

> To generate the first layer transformation, use the same weight [p. 24](../AIP304/W6/AIP304_2026_Lecture_6%20Present.pdf#page=24)

> - If the input has multiple channels, such as one color channel for each pixel
> - then add new weights for each channel [p. 18](../AIP304/W6/AIP304_2026_Lecture_6%20Present.pdf#page=18)

For a standard convolutional layer, each learned filter covers all $C_{\rm in}$ input channels. At one position, multiply corresponding entries of the patch and filter, sum over both spatial axes and all input channels, add a single filter bias, then apply the chosen activation.

For a padded input $\tilde X$ and a kernel indexed in the order used in the sliding dot product, the pre-activation at output row $i$, column $j$, channel $r$ is

$$
Z_{ijr}=b_r+
\sum_{u=0}^{K_h-1}\sum_{v=0}^{K_w-1}\sum_{c=1}^{C_{\rm in}}
W_{uvcr}\tilde X_{iS_h+u,\ jS_w+v,\ c}.
$$

Here spatial indices start at 0. A single filter gives **one** feature map. Stacking $C_{\rm out}$ filters gives $C_{\rm out}$ output channels. The rectified output is $A_{ijr}=\max(0,Z_{ijr})$.

> - For example, if the network learns to detect edges on one patch, every patch has an edge detector
> - because the filter that detects edges is applied to every patch
> - CNNs exploit repeated structure in images, audio
> - in convolution, **the same linear transformation** applied to different parts of the input by shifting [p. 28](../AIP304/W6/AIP304_2026_Lecture_6%20Present.pdf#page=28)

> The Gaussian convolution takes a pixel neighborhood and averages the pixels in it, creating a blurred result of the input [p. 26](../AIP304/W6/AIP304_2026_Lecture_6%20Present.pdf#page=26)

课件里的边缘检测器在不同位置寻找同一方向的边缘。高斯核对周围像素做加权平均，降低局部噪声。前者突出变化，后者平滑变化，二者都在各处应用同一套局部运算。

#### Stride and Padding 步长与填充

> - The size of the neighborhood that one hidden unit is connected to is called the **kernel size**
> - Notice the nodes on the left and right contribute only to 1 hidden node [p. 16](../AIP304/W6/AIP304_2026_Lecture_6%20Present.pdf#page=16)

#### In-Class Quiz 2

> Why do we add padding to the image before applying convolution? [p. 20](../AIP304/W6/AIP304_2026_Lecture_6%20Present.pdf#page=20)

> - To remedy the issue, we can add **padding**, extra nodes added to the input
> - usually with value set to zero
> - the number of output nodes is now the same as the number of input nodes before we added the padding [p. 17](../AIP304/W6/AIP304_2026_Lecture_6%20Present.pdf#page=17)

- The **kernel size** determines the local window.
- The **stride** $S$ is the distance between successive window starts. Increasing $S$ reduces the number of positions sampled.
- The **padding width** $P$ counts extra entries on each side. The **padding value** specifies what fills them.

In one dimension with input length 9, window length 3 and unit stride, starts $0,\ldots,6$ yield seven outputs. One padded zero at each end gives nine. The padded signal has length $9+2$, and the last legal start is at $11-3=8$.

For symmetric padding, unit dilation and a window that fits, the same count on each axis gives

$$
H_{\rm out}=\left\lfloor\frac{H+2P_h-K_h}{S_h}\right\rfloor+1,
\quad
W_{\rm out}=\left\lfloor\frac{W+2P_w-K_w}{S_w}\right\rfloor+1.
$$

The floor discards a remaining fraction of a stride. For odd $K$ and stride 1, setting $P=(K-1)/2$ preserves spatial size and lets boundary pixels participate in more windows.

#### Activations and Parameters 输出数与参数量

$$
\begin{aligned}
\#\text{activations per image}&=H_{\rm out}W_{\rm out}C_{\rm out},\\
\#\text{weights}&=K_hK_wC_{\rm in}C_{\rm out},\\
\#\text{parameters with biases}&=(K_hK_wC_{\rm in}+1)C_{\rm out}.
\end{aligned}
$$

The output size counts all positions. The parameter count includes each shared coefficient once. A change in stride can alter the activation count while leaving the filter parameters unchanged.

### Example Calculations 第 27 页卷积算例

> - 5 x 5 image
> - 3 channels
> - 2 filters/kernels, they are 3 x 3
> - **padding with 0**
> - convolve with a **stride of 2** [p. 27](../AIP304/W6/AIP304_2026_Lecture_6%20Present.pdf#page=27)

![Three input channels, a zero border and two convolutional filters with stride two](../AIP304/W6/image/L6/zh-p27.jpg)

The input has shape $5\times5\times3$. The figure shows a **one-pixel border filled with zeros**, so $P=1$. Each of the two filters has shape $3\times3\times3$ and moves by two pixels.

1. The padded shape is $7\times7\times3$.
2. Legal starts on each axis are 0, 2, 4. Equivalently $\lfloor(5+2-3)/2\rfloor+1=3$.
3. The first top-left window contributes $-2$, $1$ and $1$ from the three channels. With bias 1, its output is $-2+1+1+1=1$.
4. Two filters give a $3\times3\times2$ tensor with 18 activations.
5. The layer has $2(3\cdot3\cdot3+1)=56$ trainable parameters.

“Padding with 0”说的是填入的数值。看图数边框，这里每边补了一圈。如果题目真正给的是 $P=0$，两个方向都只剩 2 个合法位置，输出会变成 $2\times2\times2$。

### Convolution Equivariance Analysis 卷积等变性

> - Convolutions are **equivariant to translations**
> - a translation of the input produces an equivalent translation in the output [p. 29](../AIP304/W6/AIP304_2026_Lecture_6%20Present.pdf#page=29)

> For a translated input $x(t-t_0)$: [p. 29](../AIP304/W6/AIP304_2026_Lecture_6%20Present.pdf#page=29)

$$
(x*k)(t-t_0)=\sum_{\tau=-m}^m x((t-t_0)-\tau)\cdot k(\tau).
$$

令 $(T_a x)(t)=x(t-a)$，取 $a=t_0$。把第 29 页右侧的式子再展开一步。

$$
\begin{aligned}
((T_a x)*k)(t)
&=\sum_\tau x((t-a)-\tau)k(\tau)\\
&=(x*k)(t-a)=\big[T_a(x*k)\big]\,(t).
\end{aligned}
$$

> - However, convolutions are **not equivariant to rotation or scaling**
> - but a CNN can learn rotated / scaled versions of the same filter [p. 30](../AIP304/W6/AIP304_2026_Lecture_6%20Present.pdf#page=30)

This is **translation equivariance**. When a feature moves, its response moves with it. The identity holds for the ideal unit-stride operation. Finite boundaries and subsampling can interrupt exact correspondence. A standard filter also has no automatic guarantee of the same response after rotation or scaling.

For **translation invariance**, a function would instead satisfy $F(T_a x)=F(x)$. A classifier may want its final label to stay the same even as intermediate feature maps shift.

### Pooling Layer 池化层

> - The usual approach is to increase the number of channels as we add more layers
> - as we get deeper into the network, the size of the tensor grows
> - need to reduce the resolution [p. 31](../AIP304/W6/AIP304_2026_Lecture_6%20Present.pdf#page=31)

> - A standard way to reduce it is to use **max pooling layer**
> - divide the image into a set of n x n squares, with stride usually equal to n
> - for each square, return the maximum value of each square [p. 32](../AIP304/W6/AIP304_2026_Lecture_6%20Present.pdf#page=32)

> - Pooling layers shrink the image
> - For example, each pooled unit is the maximum of a 4-unit block
> - Hardwired, **no weights to train** [p. 33](../AIP304/W6/AIP304_2026_Lecture_6%20Present.pdf#page=33)

Pooling summarises a window **within each channel**. A $2\times2$ window with stride 2 reduces a $32\times32$ map to $16\times16$. The example on p. 32 takes the largest value in each of four disjoint windows.

$$
Y=\begin{bmatrix}4&6\\9&9\end{bmatrix}.
$$

#### In-Class Quiz 3

> What information is deliberately lost by max pooling, and why might losing that information actually be useful? [p. 36](../AIP304/W6/AIP304_2026_Lecture_6%20Present.pdf#page=36)

> We wish to know whether a feature was there but not exactly where it was [p. 34](../AIP304/W6/AIP304_2026_Lecture_6%20Present.pdf#page=34)

> - Pooling region and stride may vary
> - pooling induces translation invariance
> - stride reduces the size of the resulting feature map [p. 35](../AIP304/W6/AIP304_2026_Lecture_6%20Present.pdf#page=35)

| Operation | Forward value | Backward pass given incoming gradient $g$ |
| --- | --- | --- |
| Max pooling | Largest entry in the window | Route $g$ to the unique maximiser. Use the specified convention for ties. |
| Average pooling of $n$ entries | Arithmetic mean | Give each contributing entry $g/n$. |

Neither operation needs learned weights in these examples. With overlapping windows, add contributions to an input that appears several times. Max pooling discards the exact location of the strongest response and all weaker values. A small displacement that keeps the same maximum in the same window can leave the output unchanged. Moving across window boundaries can change it.

注意 *invariance* 的适用范围。最大值在同一池化窗口内移动，输出可以不变。一旦跨过窗口边界，结果就可能变化。

### Convolution Neural Network 网络结构

> - The way we build CNN is to **alternate convolution and pooling layers**
> - increase the number of channels while decrease the resolution
> - apply **ReLU** activations after each convolution
> - after a number of convolution, **flatten** the image, and add a number of fully connected layers
> - feed into an output layer (e.g. softmax layer for classification) [p. 37](../AIP304/W6/AIP304_2026_Lecture_6%20Present.pdf#page=37)

> - High resolution, low channels: few weights
> - Low resolution, many channels: many weights [p. 38](../AIP304/W6/AIP304_2026_Lecture_6%20Present.pdf#page=38)

#### Count a Complete Network 补充例题

Start with a $32\times32\times3$ input. Apply sixteen $5\times5$ filters with $P=2$, $S=1$, then ReLU, max pooling and a ten-class dense layer.

| Layer | Output shape | Trainable parameters |
| --- | --- | ---: |
| Convolution | $32\times32\times16$ | $16(5\cdot5\cdot3+1)=1\,216$ |
| ReLU | $32\times32\times16$ | 0 |
| $2\times2$ max pool, stride 2 | $16\times16\times16$ | 0 |
| Flatten | $4\,096$ | 0 |
| Fully connected | $10$ | $4\,096\cdot10+10=40\,970$ |

Total parameters are $42\,186$. The dense classifier has far more parameters than this convolution because it assigns a separate coefficient to every input position for each class.

### LeNet5 and AlexNet 经典网络

> - CNNs were first popularized by Yann LeCun's LeNet5 handwritten digit recognition software
> - 6 hidden layers
> - hidden layers 1 and 3 are **convolutional layers** in which groups of unit share weights
> - hidden layers 2 and 4 are **subsampling/pooling layers** that make the image smaller
> - hidden layers 5 and 6 are just regular layers of hidden units (**no shared weights**) [p. 39](../AIP304/W6/AIP304_2026_Lecture_6%20Present.pdf#page=39)

> - Convolutional neural nets, Krizhevsky et al., 2012
> - Surprisingly similar architecture to LeNet5
> - They used **ReLUs, dropout, GPUs** for training 1.4 million images [p. 42](../AIP304/W6/AIP304_2026_Lecture_6%20Present.pdf#page=42)

> - CONV 11x11/ReLU 96fm
> - CONV 11x11/ReLU 256fm
> - CONV 3x3/ReLU 384fm
> - CONV 3x3/ReLU 384fm
> - CONV 3x3/ReLU 256fm [p. 43](../AIP304/W6/AIP304_2026_Lecture_6%20Present.pdf#page=43)

第 43 页左表从下往上读，列出的五个卷积层如上。第二层左表印作 $11\times11$，右图标作 $5\times5$。两层 FULL 4096/ReLU 之后是最终的全连接层。

### CNN Layers Learn Different Features 不同深度的特征

> Some of the filters that the neural network learned are line/edge detectors! [p. 46](../AIP304/W6/AIP304_2026_Lecture_6%20Present.pdf#page=46)

![Successive CNN layers detect simple edges, then facial components, then whole faces](../AIP304/W6/image/L6/zh-p47.jpg)

> In a CNN trained to detect faces: first layer is edge detectors; the second combines into parts of eyes, noses, mouths; the third combines into complete faces [p. 47](../AIP304/W6/AIP304_2026_Lecture_6%20Present.pdf#page=47)

> Another more recent example, trained on ImageNet, the author took one node, fixed the weights, then optimize input to maximize activation of that node, to see features that that node responds to [p. 48](../AIP304/W6/AIP304_2026_Lecture_6%20Present.pdf#page=48)

#### In-Class Quiz 4

> In CNN architecture: convolution → ReLU → pooling repeated several times, followed by flattening and fully connected layers. What different job is the convolutional part doing compared with the final fully connected part? [p. 49](../AIP304/W6/AIP304_2026_Lecture_6%20Present.pdf#page=49)

**Convolutional part** · A shared filter picks out a local pattern wherever it appears. Later layers combine these responses into parts and objects.

**Fully connected part** · After flattening, the classifier combines the evidence from different locations and channels into a score for each class.

<a id="quiz-w6-l6"></a>

### Self-check 补充自测 · Changing the Stride · 步幅与参数量

The worked CNN starts with a $32\times32\times3$ image, sixteen $5\times5$ filters and padding 2. Change the convolution stride to 2. Keep the $2\times2$ stride-2 pool and ten-class dense layer. How many trainable parameters remain, including biases?

<details><summary>Show answer · 展开答案与中文提示</summary>

The convolution gives $\lfloor(32+4-5)/2\rfloor+1=16$ positions per axis, with $16(5\cdot5\cdot3+1)=1\,216$ parameters. Pooling produces $8\times8\times16=1\,024$ inputs to the classifier. The dense layer needs $1\,024(10)+10=10\,250$ parameters. The total is $11\,466$.

步幅改变卷积核的使用次数，卷积核本身大小不变。后面的全连接层直接连接展平向量，参数量会随空间尺寸改变。

</details>

<a id="w8-l8"></a>

## L8 (W8) Decision Trees 决策树

[Lecture slides](../AIP304/W8/AIP304_2026_Lecture_8%20Decision%20Trees.pdf) · [逐页译文](../AIP304/W8/L8.md) · [Self-check](#quiz-w8-l8) · [Contents](#contents)

### Decision Trees 决策树

> - **Classification**: assign a class to each example
> - **Regression**: assign a number to each example [p. 5](../AIP304/W8/AIP304_2026_Lecture_8%20Decision%20Trees.pdf#page=5)

> - **Instances**: things we are trying to learn something about
> - **Features**: things we measure
> - numeric: age, speed
> - categorical: gender, color
> - **Class/label**: things we learn categorical in classification [p. 6](../AIP304/W8/AIP304_2026_Lecture_8%20Decision%20Trees.pdf#page=6)

> **Feature space**: the space where every feature is an axis and every instance is a point [p. 8](../AIP304/W8/AIP304_2026_Lecture_8%20Decision%20Trees.pdf#page=8)

> - Nonlinear algorithm for classification and regression
> - Uses tree with two node types :
> - **internal nodes** test feature values (usually just one) and branch accordingly
> - **leaf nodes** specify class [p. 12](../AIP304/W8/AIP304_2026_Lecture_8%20Decision%20Trees.pdf#page=12)

#### Classifying with a Decision Tree 读树分类

> Dataset for our running example: each instance (row) is a movie, the target class is to predict whether a movie won an Oscar, was merely nominated, or overlooked [p. 17](../AIP304/W8/AIP304_2026_Lecture_8%20Decision%20Trees.pdf#page=17)

> To classify an instance using a decision tree: **start at the root**, work our way down by answering the questions in the internal nodes [p. 19](../AIP304/W8/AIP304_2026_Lecture_8%20Decision%20Trees.pdf#page=19)

| First branch | Next question | Leaf prediction |
| --- | --- | --- |
| Romance | What is the rating? | G gives overlooked, PG gives nominated, R gives won. |
| Drama | What is the aspect ratio? | $1.85\!:\!1$ gives nominated, $2.39\!:\!1$ gives won. |
| Science fiction | None | Overlooked |

![Prediction path for a G-rated drama with the wider aspect ratio](../AIP304/W8/image/L8/zh-p19.jpg)

For a G-rated drama with aspect ratio $2.39\!:\!1$, follow **drama → wider aspect ratio → won**. Rating is available, but this path never asks for it.

在预测题中沿着已有的树走。训练题则要用进入当前节点的样本判断下一次分裂选哪个特征。训练得到的树可能在不同分支使用完全不同的问题。

#### Decision Tree Properties 决策树性质

> - cuts feature space into **rectangular cells**
> - works well with both **categorical and quantitative** features
> - **interpretable** result for inference
> - decision boundary can be arbitrarily complicated [p. 14](../AIP304/W8/AIP304_2026_Lecture_8%20Decision%20Trees.pdf#page=14)

> - Decision tree learning algorithm may result in a much more complex tree
> - segmenting the feature space into many small boxes, called **segments** [p. 16](../AIP304/W8/AIP304_2026_Lecture_8%20Decision%20Trees.pdf#page=16)

A test such as $x_j\le t$ makes an axis-aligned cut. Successive tests intersect the corresponding regions, giving rectangular regions in two dimensions. Their union can produce a complex class boundary.

- A diagonal straight boundary can be represented directly by a linear classifier. A single-feature tree may need many staircase steps.
- A rule that changes at different height thresholds for different widths can be expressed by a few tree nodes. A single line may fail.
- The tree on p. 43 first checks flipper length. Above 1.9 dm it compares body mass to 4.5 kg. Otherwise the mass threshold is 5.3 kg.

### Standard Decision Tree Learning Algorithm 决策树学习

> - Standard DT algorithm (ID3, C45) :
> - start with an empty tree
> - extend step by step, adding internal nodes
> - **greedy** (no backtracking – added nodes stay in the tree)
> - choose the split that creates the **least uniform distribution** over the class labels in the resulting segmentation (more dominated by fewer labels) [p. 20](../AIP304/W8/AIP304_2026_Lecture_8%20Decision%20Trees.pdf#page=20)

> for each of the children of genre node, we may choose different split features [p. 25](../AIP304/W8/AIP304_2026_Lecture_8%20Decision%20Trees.pdf#page=25)

#### Stopping Conditions 停止条件

> - When the **maximum depth** has been reached – stopping early to avoid overfitting output label: majority class
> - When **all feature values are the same** – splitting further won't tell us anything more output label: majority class
> - When **all class values are the same** – nothing more to learn output label: left-over class
> - Maximum depth is an optional hyperparameter [p. 27](../AIP304/W8/AIP304_2026_Lecture_8%20Decision%20Trees.pdf#page=27)

**Decision Tree Training Algorithm** · 第 41 页用下面的循环来表示建树的过程。

> - **start** with a single unlabeled leaf
> - **loop** until no unlabeled leaves:
> - **for each** unlabeled leaf $\ell$ with segment $S$:
> - **if** stop condition: label majority class of $S$
> - **else**: split $\ell$ on feature $F$ with highest information gain $I_S(F)$ [p. 41](../AIP304/W8/AIP304_2026_Lecture_8%20Decision%20Trees.pdf#page=41)

每个叶节点只使用到达本节点的样本。停止时取多数类，否则为这个节点单独比较候选划分。已完成的划分在贪心建树阶段不会回退。

### Surprise / Information Content 信息量

> - Let $Y$ be a random class variable, and suppose $P(Y=C)=p_C$
> - The **information content / surprise** of $Y$ being class $C$ is $-\log_2 p_C$
> - event with probability 1 gives us zero surprise
> - event with probability 0 gives us infinite surprise! [p. 30](../AIP304/W8/AIP304_2026_Lecture_8%20Decision%20Trees.pdf#page=30)

若某个类别的概率是 $1/8$，抽到这个类别带来 $-\log_2(1/8)=3$ bits 的信息量。

#### Entropy Definition 熵的定义

> - The entropy of an index set $S$ is the **average surprise**
> - Alternatively, entropy is the **expected number of bits of information** we need to transmit to identify the class of a sample point in $S$ chosen uniformly at random [p. 31](../AIP304/W8/AIP304_2026_Lecture_8%20Decision%20Trees.pdf#page=31)

$$
p_C=\frac{|\{i\in S:y_i=C\}|}{|S|},\qquad H(S)=-\sum_C p_C\log_2 p_C,\qquad 0\log_2 0:=0.
$$

| Class distribution | Entropy |
| --- | ---: |
| $(1,0)$ | 0 bits |
| $(1/2,1/2)$ | 1 bit |
| $(3/4,1/4)$ | About 0.811 bits |
| $K$ equally likely classes | $\log_2 K$ bits |

> - The more uniform our distribution, the more unsure we are, **the higher the entropy**
> - The lower the entropy, the more information we have about the outcome of the distribution, and the more we prefer that node in our decision tree [p. 33](../AIP304/W8/AIP304_2026_Lecture_8%20Decision%20Trees.pdf#page=33)

概率为 0 的事件，若单看信息量是无穷大。求期望时要乘上事件概率，所以该项按极限取 0。

#### Conditional Entropy and Information Gain 条件熵与信息增益

> We use conditional entropy: the entropy of a conditional distribution, summed over all values of the conditional, **weighted by the marginal probability** of that value [p. 35](../AIP304/W8/AIP304_2026_Lecture_8%20Decision%20Trees.pdf#page=35)

电影例子里，$O$ 表示 Oscar outcome，$G$ 表示 genre。$H(O\mid G=d)$ 只看剧情片，$H(O\mid G)$ 要对所有类型求加权平均。

$$
H(O\mid G)=\sum_g p(g)H(O\mid G=g).
$$

> - The information gain measures how much knowing the value of G decreases the entropy of O (i.e. increases what we know about O)
> - defined as the **entropy before we make the split** minus the **conditional entropy** after we make the split
> - Choose the split that **maximizes the information gain** [p. 36](../AIP304/W8/AIP304_2026_Lecture_8%20Decision%20Trees.pdf#page=36)

$$
I_O(G)=H(O)-H(O\mid G).
$$

> If the set of instances before the split is $S$, and the split gives us subsets $S_i$, the **information gain** is the entropy of $S$ minus the sum of the entropies of the split sets, each **weighted** by the proportion of instances of $S$ contain in $S_i$ [p. 37](../AIP304/W8/AIP304_2026_Lecture_8%20Decision%20Trees.pdf#page=37)

$$
I_S(G)=H(S)-\sum_i\frac{|S_i|}{|S|}H(S_i).
$$

以下用 $N=|S|$ 和 $N_v=|S_v|$ 记总数、各分支样本数，$IG(S,F)$ 对应课件 $I_S(F)$。

$$
H(Y\mid F)=\sum_v\frac{N_v}{N}H(S_v),\qquad
IG(S,F)=H(S)-H(Y\mid F).
$$

The parent distribution is the weighted average of the child distributions. Entropy is concave, so the weighted child entropy cannot exceed the parent entropy. Identical class proportions in all nonempty children yield zero gain. Perfectly pure children yield gain equal to the parent entropy.

注意两个分母。算某个子节点内部的类别概率时除以 $N_v$。算这个子节点占父节点多大比重时，再用 $N_v/N$。只有各组等大时才能直接对各组的熵取算术平均。

### Choosing the Root for 46 Movies 第 21–24、37–38 页

> When we compute the entropy of a set like S, we just use the **relative frequencies** to estimate the probabilities [p. 38](../AIP304/W8/AIP304_2026_Lecture_8%20Decision%20Trees.pdf#page=38)

Keep the order **overlooked, nominated, won** throughout. The parent counts are $(23,12,11)$.

$$
H(S)=-\frac{23}{46}\log_2\frac{23}{46}
-\frac{12}{46}\log_2\frac{12}{46}
-\frac{11}{46}\log_2\frac{11}{46}
\approx1.4993.
$$

The exercise initially compares rating and genre only.

> If we split by rating, we get three segments with proportions that are not that different from the proportions in the whole [p. 22](../AIP304/W8/AIP304_2026_Lecture_8%20Decision%20Trees.pdf#page=22)

> On the other hand, if we split by genre, the resulting distributions are much more different: if the movie has the genre scifi, it won't win an Oscar [p. 23](../AIP304/W8/AIP304_2026_Lecture_8%20Decision%20Trees.pdf#page=23)

这里的 *won* 只指这组训练数据中的获奖记录。

| Candidate | Branch | Counts | Size | Entropy in bits |
| --- | --- | --- | ---: | ---: |
| Rating | G | $(7,4,3)$ | 14 | 1.4926 |
| Rating | PG | $(9,3,4)$ | 16 | 1.4197 |
| Rating | R | $(7,5,4)$ | 16 | 1.5462 |
| Genre | Romance | $(10,3,3)$ | 16 | 1.3294 |
| Genre | Drama | $(6,5,8)$ | 19 | 1.5574 |
| Genre | Science fiction | $(7,4,0)$ | 11 | 0.9457 |

For science fiction the third class has no observations. Its entropy contribution is zero. Use $7/11$ and $4/11$ for the other two terms. Now combine all three branches for each candidate.

$$
\begin{aligned}
H(Y\mid\text{rating})
&\approx\frac{14(1.4926)+16(1.4197)+16(1.5462)}{46}=1.4859,\\
IG(S,\text{rating})&\approx1.4993-1.4859=0.0134,\\
H(Y\mid\text{genre})
&\approx\frac{16(1.3294)+19(1.5574)+11(0.9457)}{46}=1.3318,\\
IG(S,\text{genre})&\approx1.4993-1.3318=0.1675.
\end{aligned}
$$

**Choose genre.** It reduces expected class uncertainty by about 0.1675 bits, more than rating does. The drama child alone has higher entropy than the parent. The reduction across all branches is what matters.

#### One Level Deeper 进入剧情片分支

> - If we split by Genre then by Rating, we get this **segment**ation of the instance space
> - each of these regions, corresponding to a leaf node is called a segment [p. 24](../AIP304/W8/AIP304_2026_Lecture_8%20Decision%20Trees.pdf#page=24)

Page 24 considers splitting the 19 dramas by rating. The three child counts become $(2,2,2)$, $(2,1,3)$ and $(2,2,3)$. Use 19 as the denominator and the drama entropy as the new parent entropy.

$$
IG_{\rm drama}(\text{rating})
\approx1.5574-\frac{6(1.5850)+6(1.4591)+7(1.5567)}{19}
\approx0.0226.
$$

This quantity evaluates one proposed split. To decide whether rating belongs here, compare it with the alternatives available for these same dramas. The fitted prediction tree on p. 18 uses aspect ratio here.

#### Unequal Binary Split 第 39 页

> - Information gain is always positive except when
> - one child is empty; or
> - for all $C$, $P(y_i=C\mid i\in S_l)=P(y_i=C\mid i\in S_r)$ [p. 39](../AIP304/W8/AIP304_2026_Lecture_8%20Decision%20Trees.pdf#page=39)

The parent has 20 C and 10 D. Its two children have counts $(10,9)$ and $(10,1)$. Although the first child is nearly balanced, the second has become much purer.

$$
IG\approx0.9183-\frac{19(0.9980)+11(0.4395)}{30}\approx0.1251\text{ bits}.
$$

### Numeric Features 数值特征

> - For numeric features, choose a threshold t, split the segment in two:
> - features lower than t go to one child, higher go to the other
> - **Optimal threshold**: look at values halfway between two instances with a different class, then choose the threshold which provides the **highest information gain** [p. 42](../AIP304/W8/AIP304_2026_Lecture_8%20Decision%20Trees.pdf#page=42)

**Worked example 补充例题.** Sorted values $(2,3,7,9)$ have labels $(A,A,B,B)$. The midpoint between 3 and 7 is 5. Splitting at 5 creates two pure children. The gain is the parent's full 1 bit.

> For categorical features, there is no use in splitting on the same feature twice every instance in the lower genre node will have yellow romance genre – no splits at all [p. 26](../AIP304/W8/AIP304_2026_Lecture_8%20Decision%20Trees.pdf#page=26)

> since we don't split twice on the same feature/value, split on different threshold each time [p. 44](../AIP304/W8/AIP304_2026_Lecture_8%20Decision%20Trees.pdf#page=44)

After a multiway split by all categories of genre, every case on the romance branch already has the same genre. Asking genre again there yields no further partition. A numeric feature can be useful again with a different threshold.

### Overfitting and Pruning 过拟合与剪枝

> as the max DT size grows, the training accuracy increases, but the test accuracy decreases [p. 45](../AIP304/W8/AIP304_2026_Lecture_8%20Decision%20Trees.pdf#page=45)

> - After training the full tree, **work backwards from the leaves** – for each leaf, check on **withheld data** whether the tree classifies better with or without the leaf
> - remove the node if it works better without – keep pruning until stop improving [p. 47](../AIP304/W8/AIP304_2026_Lecture_8%20Decision%20Trees.pdf#page=47)

> Note that the pruning should happen on **a withheld part of the training data**, and not on the same validation data that we use to do our hyperparameter selection [p. 49](../AIP304/W8/AIP304_2026_Lecture_8%20Decision%20Trees.pdf#page=49)

第 49 页把剪枝过程用的留出数据与调其他超参数的验证集区分开。测试集留到模型选择结束后再用。训练准确率一直提高，并不能证明该保留更多分支。

#### Generalization Hierarchy 模型容量

> Tree models are a classic example of a model class that provides a generalization hierarchy – at one end, **constant models and stumps** are low capacity models with **high bias and low variance**, that generalize a lot – at the other end are **full-depth tree models**, which memorizes irrelevant data details and overfit a lot [p. 55](../AIP304/W8/AIP304_2026_Lecture_8%20Decision%20Trees.pdf#page=55)

#### Learning Algorithms Comparison 学习算法比较

> - Learning Algorithms Comparison
> - [ESL] Table 10.1 [p. 56](../AIP304/W8/AIP304_2026_Lecture_8%20Decision%20Trees.pdf#page=56)

下表按第 56 页抄录。▲ 与 ▼ 分别表示该表中相对有利和不利的评价，◆ 表示中间档。

| Characteristic | Neural Nets | SVM | Trees |
| --- | :---: | :---: | :---: |
| Natural handling of data of “mixed” type | ▼ | ▼ | ▲ |
| Handling of missing values | ▼ | ▼ | ▲ |
| Robustness to outliers in input space | ▼ | ▼ | ▲ |
| Insensitive to monotone transformations of inputs | ▼ | ▼ | ▲ |
| Computational scalability (large $N$) | ▼ | ▼ | ▲ |
| Ability to deal with irrelevant inputs | ▼ | ▼ | ▲ |
| Ability to extract linear combinations of features | ▲ | ▲ | ▼ |
| Interpretability | ▼ | ▼ | ◆ |
| Predictive power | ▲ | ▲ | ▼ |

第 56 页比较 Neural Nets、SVM 和 Trees。表中 Trees 的优势包括处理混合类型和对单调变换不敏感。若边界由多个特征的线性组合决定，单变量划分的树可能需要很多层才能逼近。

### Regression Trees 回归树

> - What if the target label is numerical?
> - In this case, the model is called a regression tree [p. 50](../AIP304/W8/AIP304_2026_Lecture_8%20Decision%20Trees.pdf#page=50)

> - How do we label the leaves?
> - We can label the leaves with the **mean or the median** of the training instances in the resulting segment [p. 51](../AIP304/W8/AIP304_2026_Lecture_8%20Decision%20Trees.pdf#page=51)

A regression tree gives a constant numerical prediction in each leaf. Under squared error the optimal constant is the leaf mean because

$$
\frac{d}{da}\sum_{i\in S}(t_i-a)^2=2\sum_{i\in S}(a-t_i)=0
\quad\Longrightarrow\quad a=\bar t_S.
$$

> However, variance measures a very similar property: the bigger the spread in the set of output labels, the less certain we are about what the value of the leaf node should be – choose the **largest reduction of average variance** [p. 52](../AIP304/W8/AIP304_2026_Lecture_8%20Decision%20Trees.pdf#page=52)

$$
I_S(V)=\operatorname{Var}(S)-\sum_i\frac{|S_i|}{|S|}\operatorname{Var}(S_i).
$$

For absolute error a median is optimal. With squared error, evaluate a split by its reduction in the weighted within-node variance, using the number of observations as the variance denominator.

$$
V(S)=\frac1N\sum_{i\in S}(t_i-\bar t_S)^2,\qquad
G_V=V(S)-\sum_v\frac{N_v}{N}V(S_v).
$$

#### Box Office Instead of Award Category 第 51–52 页

| Genre | Observed targets | Leaf prediction | Within-leaf variance |
| --- | --- | ---: | ---: |
| Romance | $72,56,4$ | 44.00 | 842.67 |
| Drama | $59,41,6$ | 35.33 | 484.22 |
| Science fiction | $3,18,1$ | 7.33 | 57.56 |

The nine values have mean $260/9$ and variance about 706.32. For romance, the squared deviations are $28^2$, $12^2$ and $(-40)^2$, giving $2528/3$. All groups have size three, so the weighted post-split variance is about 461.48 and the reduction is **244.84**.

分类树叶子常输出多数类，划分时比较熵下降了多少。回归树在平方误差下输出均值，比较组内方差下降了多少。树越深，拟合越灵活，预测也更可能随训练数据的变化而波动。

<a id="quiz-w8-l8"></a>

### Self-check 补充自测 · A Pure but Tiny Branch · 小分支的权重

A parent has five positive and five negative observations. A split isolates one positive and leaves all nine others together. What is the information gain in bits? Why is taking the simple average of the child entropies misleading?

<details><summary>Show answer · 展开答案与中文提示</summary>

The parent has entropy 1. The singleton has entropy 0, and the larger child has entropy $H(4/9,5/9)\approx0.9911$. The gain is $1-(1/10)0-(9/10)(0.9911)\approx0.108$. A simple average gives the singleton half the weight and overstates the gain.

先在每个子节点内部求比例，再按节点人数加权。一个很小的纯叶子只代表很少的样本。

</details>

<a id="w9-l8"></a>

## L8 (W9) Bagging & Boosting 集成学习

[Lecture slides](../AIP304/W9/AIP304_2026_Lecture_8.pdf) · [逐页译文](../AIP304/W9/L8.md) · [Self-check](#quiz-w9-l8) · [Contents](#contents)

### Ensembling Methods 集成方法

> Today we will introduce ensembling methods that combine multiple models and can perform better than the individual members. [p. 2](../AIP304/W9/AIP304_2026_Lecture_8.pdf#page=2)

> - **We will see bagging:** · Train models **independently** on random “resamples” of the training data.
> - **And boosting:** · Train models **sequentially**, each time focusing on training examples that the previous ones got wrong. [p. 2](../AIP304/W9/AIP304_2026_Lecture_8.pdf#page=2)

### Bias/Variance Decomposition 偏差与方差分解

> First, we treat predictions $y$ at a query $x$ as a random variable (where the randomness comes from the choice of dataset), $y_*$ is the optimal deterministic prediction, $t$ is a random target sampled from the true conditional $p(t\mid x)$. [p. 3](../AIP304/W9/AIP304_2026_Lecture_8.pdf#page=3)

> - Bias/variance decomposes the expected loss into three terms:
> - **bias:** how wrong the expected prediction is (corresponds to underfitting)
> - **variance:** the amount of variability in the predictions (corresponds to overfitting)
> - **Bayes error:** the inherent unpredictability of the targets [p. 3](../AIP304/W9/AIP304_2026_Lecture_8.pdf#page=3)

$$
\mathbb E[(y-t)^2]=\underbrace{(y_*-\mathbb E[y])^2}_{\text{bias}}\ +\underbrace{\operatorname{Var}(y)}_{\text{variance}}\ +\underbrace{\operatorname{Var}(t)}_{\text{Bayes error}}.
$$

![Bias shifts the centre of predictions and variance controls their spread](../AIP304/W9/image/L8/zh-p06.jpg)

靶心代表最优预测，各个落点来自不同训练集。先看落点中心偏离靶心多远，再看落点之间有多分散。这个精确的加法分解针对平方误差。

> - If we have an overly simple model (e.g., KNN with large $k$), it might have
> - high bias (because it cannot capture the structure in the data)
> - low variance (because there’s enough data to get stable estimates) [p. 4](../AIP304/W9/AIP304_2026_Lecture_8.pdf#page=4)

> - If you have an overly complex model (e.g., KNN with k = 1), it might have
> - low bias (since it learns all the relevant structure)
> - high variance (it fits the quirks of the data you happened to sample) [p. 5](../AIP304/W9/AIP304_2026_Lecture_8.pdf#page=5)

**Derivation 补充推导** · 固定 $x$ 后，平方损失的最优预测为 $y_*=\mathbb E[t\mid x]$。第 3 页图中标为 *bias* 的第一项是偏差的平方。

Let $\mu_y=\mathbb E[y]$ at this fixed $x$. Write the prediction error as a sum of three terms.

$$
y-t=(y-\mu_y)+(\mu_y-y_*)+(y_*-t).
$$

The first and third terms have mean zero. If the new target and the training sample are conditionally independent given $x$, the expected cross terms vanish after squaring.

$$
\boxed{
\mathbb E[(y-t)^2]=
\underbrace{(\mu_y-y_*)^2}_{\text{squared bias}}+
\underbrace{\operatorname{Var}(y)}_{\text{variance}}+
\underbrace{\operatorname{Var}(t\mid x)}_{\text{Bayes error}}.}
$$

### Bagging · Bootstrap Aggregation 自助聚合

> - How does this affect the three terms of the expected loss?
> - **Bayes error**: unchanged, since we have no control over it
> - **Bias**: unchanged, since the averaged prediction has the same expectation
> - **Variance**: reduced, since we’re averaging over independent samples [p. 7](../AIP304/W9/AIP304_2026_Lecture_8.pdf#page=7)

第 7 页先考虑 $m$ 份相互独立的训练集。若各预测的方差均为 $\sigma^2$，取均值后方差降为 $\sigma^2/m$。

> - Solution: given training set $\mathcal D$, use the empirical distribution $p_{\mathcal D}$ as a proxy for $p_{\mathrm{sample}}$. This is called **bootstrap aggregation**, or **bagging**.
> - Take a single dataset $\mathcal D$ with $n$ examples.
> - Generate $m$ new datasets (“resamples” or “bootstrap samples”), each by sampling $n$ training examples from $\mathcal D$, **with replacement**.
> - Average the predictions of models trained on each of these datasets. [p. 8](../AIP304/W9/AIP304_2026_Lecture_8.pdf#page=8)

> In this example $n=7$, $m=3$ [p. 9](../AIP304/W9/AIP304_2026_Lecture_8.pdf#page=9)

此例每组有 7 次有放回抽样，共抽 3 组。某个样本在一组中一次也没有被抽到的概率是 $(1-1/7)^7\approx0.340$。

#### Effect on Hypothesis Space 假设空间

> - We saw that in case of squared error, bagging does not affect bias.
> - But it can change the hypothesis space / **inductive bias**.
> - The ensembled hypothesis is not in the original hypothesis space! [p. 11](../AIP304/W9/AIP304_2026_Lecture_8.pdf#page=11)

On p. 11 each base function has slope $+1$ or $-1$ and zero intercept. Averaging an equal number of each gives the zero function. This illustrates how an ensemble can represent a function outside the individual hypothesis class. It is compatible with preserving the expected prediction when identically distributed estimators are averaged.

#### Bagging for Binary Classification 二元分类

> - If our classifiers output real-valued probabilities, $z_i\in[0,1]$, then we can average the predictions before thresholding:
> - If our classifiers output binary decisions, $y_i\in\{0,1\}$, we can still average the predictions before thresholding: [p. 12](../AIP304/W9/AIP304_2026_Lecture_8.pdf#page=12)

$$
y_{\mathrm{bagged}}=\mathbb I\left(\frac1m\sum_{i=1}^m z_i>0.5\right)\qquad\text{or}\qquad y_{\mathrm{bagged}}=\mathbb I\left(\frac1m\sum_{i=1}^m y_i>0.5\right).
$$

**Worked example 补充例题.** Three positive-class probabilities are $0.51,0.51,0.01$. Two models individually predict the positive class. Their mean probability is $1.03/3\approx0.343$, so a threshold of 0.5 on the mean gives a negative prediction.

### Bagging · Effect of Correlation 相关性的影响

> - Problem: the datasets are not independent, so we don’t get the $1/m$ variance reduction.
> - Possible to show that if the sampled predictions have variance $\sigma^2$ and correlation $\rho$, then [p. 13](../AIP304/W9/AIP304_2026_Lecture_8.pdf#page=13)

$$
\begin{aligned}
\operatorname{Var}\!\left(\frac1m\sum_i y_i\right)
&=\frac{m\sigma^2+m(m-1)\rho\sigma^2}{m^2}\\
&=\sigma^2\left(\rho+\frac{1-\rho}{m}\right).
\end{aligned}
$$

- With $\rho=0$, the variance is $\sigma^2/m$.
- With $\rho=1$, every increase in $m$ leaves the variance at $\sigma^2$.
- For a fixed positive $\rho$, the limiting variance as $m$ grows is $\rho\sigma^2$.

**Worked example 补充例题.** For ten trees with variance 4 and pairwise correlation 0.25, the average has variance $4(0.25+0.75/10)=1.3$. Under independence it would have been 0.4.

#### Random Forests 随机森林

> - Random forests = bagged decision trees, with one extra trick to **decorrelate** the predictions
> - When choosing each node of the decision tree, choose **a random set of d input features**, and only consider splits on those features [p. 14](../AIP304/W9/AIP304_2026_Lecture_8.pdf#page=14)

行抽样改变每棵树看到的训练样本。节点处的特征抽样改变每次分裂能选择的特征。两种随机性共同减少树之间的相似程度。

> - Bagging reduces overfitting by averaging predictions.
> - Does not reduce bias in case of squared error.
> - There is still correlation between classifiers.
> - Naive mixture (all members weighted equally).
> - Random forest solution: Add more randomness. [p. 15](../AIP304/W9/AIP304_2026_Lecture_8.pdf#page=15)

### Boosting 提升方法

> - To focus on specific examples, boosting uses a **weighted training set**.
> - Train classifiers **sequentially**, each time focusing on training examples that the previous ones got wrong.
> - The shifting focus strongly decorrelates their predictions. [p. 16](../AIP304/W9/AIP304_2026_Lecture_8.pdf#page=16)

> - Key idea: we can learn a classifier using different costs (aka weights) for examples.
> - Classifier “tries harder” on examples with higher cost [p. 17](../AIP304/W9/AIP304_2026_Lecture_8.pdf#page=17)

#### Weak Learner/Classifier 弱学习器

> - (Informal) Weak learner is a learning algorithm that outputs a hypothesis (e.g., a classifier) that performs **slightly better than chance**, e.g., it predicts the correct label with probability 0.51 in binary label case.
> - We are interested in weak learners that are computationally efficient.
> - Even simpler: **Decision Stump**: A decision tree with a single split [p. 19](../AIP304/W9/AIP304_2026_Lecture_8.pdf#page=19)

> Last lecture we used information gain as the splitting criterion. When using decision stumps with AdaBoost we often use a “**GINI Impurity**”, which (roughly speaking) picks the split that directly minimizes error. [p. 21](../AIP304/W9/AIP304_2026_Lecture_8.pdf#page=21)

第 21 页用了 *roughly speaking*。Gini impurity 和分类错误率衡量的量不同，手算时看题目指定的是哪一个准则。

### AdaBoost (Adaptive Boosting) 自适应提升

> 1. At each iteration, re-weight the training samples by assigning larger weights to samples (i.e., data points) that were classified incorrectly.
> 2. Train a new base classifier based on the re-weighted samples.
> 3. Add it to the ensemble of classifiers with an appropriate weight.
> 4. Repeat the process many times. [p. 18](../AIP304/W9/AIP304_2026_Lecture_8.pdf#page=18)

> - Needs to minimize **weighted error**.
> - Ensemble may get very large, so base classifier must be fast. It turns out that any so-called weak learner / classifier suffices.
> - Individually, weak learners may have high bias (underfit). By making each classifier focus on previous mistakes, AdaBoost **reduces bias**. [p. 18](../AIP304/W9/AIP304_2026_Lecture_8.pdf#page=18)

> - A classifier or hypothesis $h:x\to\{-1,+1\}$
> - 0-1 loss: $\mathbb I[h(x^{(n)})\ne t^{(n)}]=\tfrac12(1-h(x^{(n)})\cdot t^{(n)})$ [p. 22](../AIP304/W9/AIP304_2026_Lecture_8.pdf#page=22)

本讲用 $-1,+1$ 标记类别。预测正确时两者乘积为 $+1$，错误时为 $-1$。

#### Ada Boost Algorithm 训练与投票

> - Initialize sample weights: $w^{(n)}=\frac1N$ for $n=1,\cdots,N$
> - Fit a classifier to weighted data
> - Compute weighted error
> - Compute classifier coefficient
> - Update data weights [p. 23](../AIP304/W9/AIP304_2026_Lecture_8.pdf#page=23)

$$
\mathrm{err}_t=\frac{\sum_n w^{(n)}\mathbb I[h_t(x^{(n)})\ne t^{(n)}]}{\sum_n w^{(n)}},\qquad \alpha_t=\frac12\log\frac{1-\mathrm{err}_t}{\mathrm{err}_t}.
$$

$$
w^{(n)}\leftarrow w^{(n)}\exp[-\alpha_t t^{(n)}h_t(x^{(n)})],\qquad H(x)=\operatorname{sign}\left(\sum_{t=1}^T\alpha_t h_t(x)\right).
$$

> Weak classifiers which get **lower weighted error** get **more weight** in the final classifier [p. 24](../AIP304/W9/AIP304_2026_Lecture_8.pdf#page=24)

> - If $\mathrm{err}_t\approx0$, $\alpha_t$ high so misclassified examples get more attention
> - If $\mathrm{err}_t\approx0.5$, $\alpha_t$ low so misclassified examples are not emphasized [p. 24](../AIP304/W9/AIP304_2026_Lecture_8.pdf#page=24)

#### Three Different Weights 三种容易混淆的量

第 23 页的 $t$ 代表轮次，而 $t^{(n)}$ 代表标签。以下用第 42 页的 $m$ 表示轮次，$i$ 表示样本编号，并简写 $e_m=\mathrm{err}_m$。

| Symbol | Meaning |
| --- | --- |
| $w_i^{(m)}$ | Weight of training example $i$ at the start of round $m$ |
| $e_m$ | Fraction of the total current weight misclassified by the new learner |
| $\alpha_m$ | Vote given to the whole classifier $h_m$ in the final sum |

For $0<e_m<1/2$ the coefficient is positive. At $e_m=1/2$ it is zero. A perfect weighted fit gives $e_m=0$, so the finite logarithm formula no longer applies. Treat that as a separate stopping case.

$$
w_i^{(m+1)}=
\frac{w_i^{(m)}e^{-\alpha_m t_i h_m(x_i)}}{\sum_j w_j^{(m)}e^{-\alpha_m t_j h_m(x_j)}},
\qquad
H(x)=\operatorname{sign}\!\left(\sum_m\alpha_m h_m(x)\right).
$$

A mistake receives multiplier $e^{\alpha_m}$, a correct case receives $e^{-\alpha_m}$. Multiplying **all** new weights by the same factor leaves their normalised values unchanged. This gives the equivalent rule on p. 30 that leaves correct weights alone and multiplies wrong weights by $e^{2\alpha_m}=(1-e_m)/e_m$ before normalising.

### Three Rounds with Ten Points 第 25–29 页

> Round 1 [p. 26](../AIP304/W9/AIP304_2026_Lecture_8.pdf#page=26)

**Round 1.** Three positive points are wrong. All ten points start at $1/10$, giving $e_1=3/10$ and $\alpha_1=\tfrac12\ln(7/3)\approx0.4236$. Using the equivalent update, each mistake temporarily has weight $7/30$ and each correct case $1/10$. The total is $1.4$.

$$
w_{\rm wrong}^{(2)}=\frac{7/30}{1.4}=\frac16,\qquad
w_{\rm correct}^{(2)}=\frac{1/10}{1.4}=\frac1{14}.
$$

> Round 2 [p. 27](../AIP304/W9/AIP304_2026_Lecture_8.pdf#page=27)

**Round 2.** The new vertical stump misses three different points. All three were correct in round 1, so $e_2=3/14$ and $\alpha_2=\tfrac12\ln(11/3)\approx0.6496$. The correct points in this round have total weight $11/14$ before the update. After normalising, their total weight must be $1/2$.

A point correct in both rounds therefore has new weight $(1/14)/(2\cdot11/14)=1/22$. A point wrong in the first and correct in the second has weight $(1/6)/(2\cdot11/14)=7/66$.

> Round 3 [p. 28](../AIP304/W9/AIP304_2026_Lecture_8.pdf#page=28)

**Round 3.** The horizontal stump misses three points that were correct in both earlier rounds. Thus $e_3=3/22$ and $\alpha_3=\tfrac12\ln(19/3)\approx0.9229$.

| Round | Mistake count | Weight of each missed point before the round | Weighted error | Vote |
| ---: | ---: | ---: | ---: | ---: |
| 1 | 3 | $1/10$ | $3/10$ | 0.4236 |
| 2 | 3 | $1/14$ | $3/14$ | 0.6496 |
| 3 | 3 | $1/22$ | $3/22$ | 0.9229 |

> Final classifier [p. 29](../AIP304/W9/AIP304_2026_Lecture_8.pdf#page=29)

$$
H_{\rm final}(x)=\operatorname{sign}\left(0.42h_1(x)+0.65h_2(x)+0.92h_3(x)\right).
$$

![Two vertical stumps and one horizontal stump combine into a more flexible decision boundary](../AIP304/W9/image/L8/zh-p29.jpg)

三轮都分错三个点，但错的是不同样本。分类器的投票系数由这些样本当时的总权重决定。先把 $3/14$ 舍入成 0.21 再算会得到约 0.66，保留分数才能复现图中的 0.65。

**Check.** For $0<e_m<1$, multiplying the wrong group by $(1-e_m)/e_m$ makes its total weight $1-e_m$, equal to that of the correct group. After normalisation the just-misclassified group carries half the total weight.

第 27、28 页底部把已经舍入的 $0.21$、$0.14$ 代回公式，得到约 $0.66$、$0.91$。用上表分数保留精度再四舍五入，得到第 29 页的 $0.65$、$0.92$。

### AdaBoost Minimizes the Training Error 训练误差界

> Assume that at each iteration of AdaBoost the WeakLearn returns a hypothesis with error $\mathrm{err}_t\le\tfrac12-\gamma$ for all $t=1,\ldots,T$ with $\gamma>0$. The training error of the output hypothesis $H(x)=\operatorname{sign}(\sum_{t=1}^T\alpha_t h_t(x))$ is at most [p. 32](../AIP304/W9/AIP304_2026_Lecture_8.pdf#page=32)

$$
L_N(H)=\frac1N\sum_{i=1}^N\mathbb I[H(x^{(i)})\ne t^{(i)}]\le\exp(-2\gamma^2T).
$$

> This is called **geometric convergence**. It is fast! [p. 32](../AIP304/W9/AIP304_2026_Lecture_8.pdf#page=32)

#### Generalization Error of AdaBoost 泛化误差

> - AdaBoost’s training error (loss) converges to zero. What about the test error of H?
> - As we add more weak classifiers, the overall classifier H becomes more “complex”.
> - If one runs AdaBoost long enough, it can in fact overfit. [p. 33](../AIP304/W9/AIP304_2026_Lecture_8.pdf#page=33)

> Sometimes the test error decreases even after the training error is zero! [p. 34](../AIP304/W9/AIP304_2026_Lecture_8.pdf#page=34)

### Additive Models with Exponential Loss 指数损失与加法模型

> - Next, we’ll now interpret AdaBoost as a way of fitting an additive model.
> - Observe that we’re taking a **linear combination of base classifiers** hi(x), just like in boosting. [p. 35](../AIP304/W9/AIP304_2026_Lecture_8.pdf#page=35)

> A greedy approach to fitting additive models, known as **stagewise training**: [p. 36](../AIP304/W9/AIP304_2026_Lecture_8.pdf#page=36)

$$
H_0(x)=0,\qquad H_m(x)=H_{m-1}(x)+\alpha_m h_m(x).
$$

> Consider the exponential loss $\mathcal L_E(z,t)=\exp(-tz)$ [p. 37](../AIP304/W9/AIP304_2026_Lecture_8.pdf#page=37)

> The derivation is a bit laborious and doesn’t provide additional insight, so we skip it. [p. 40](../AIP304/W9/AIP304_2026_Lecture_8.pdf#page=40)

#### Deriving the Classifier Coefficient 补充课件略去的求导

Let $H_{m-1}(x)$ be the existing real-valued score. Stagewise fitting freezes the earlier terms and appends $\alpha h(x)$. For one example,

$$
e^{-t_i(H_{m-1}(x_i)+\alpha h(x_i))}
=\underbrace{e^{-t_iH_{m-1}(x_i)}}_{\text{current weight}}
 e^{-\alpha t_i h(x_i)}.
$$

After normalising current weights to sum to 1, split the cases into the correct group of mass $1-e$ and the wrong group of mass $e$.

$$
\begin{aligned}
J(\alpha)&=(1-e)\exp(-\alpha)+e\exp(\alpha),\\
J'(\alpha)&=-(1-e)\exp(-\alpha)+e\exp(\alpha),\\
J'(\alpha)=0&\Longrightarrow \exp(2\alpha)=\frac{1-e}{e}
\Longrightarrow \alpha=\tfrac12\ln\frac{1-e}{e}.
\end{aligned}
$$

For fixed positive $\alpha$, $J$ increases with $e$, so choosing the next classifier to minimise weighted errors follows from the same loss. Persistently mislabelled examples can attract considerable weight because the penalty increases exponentially with a negative margin.

> We derived the AdaBoost algorithm! [p. 42](../AIP304/W9/AIP304_2026_Lecture_8.pdf#page=42)

### Ensembles Recap 集成方法对照

> - Boosting reduces bias by generating an ensemble of weak classifiers.
> - Each classifier is trained to reduce errors of previous ensemble.
> - It is quite resilient to overfitting, though it can overfit. [p. 43](../AIP304/W9/AIP304_2026_Lecture_8.pdf#page=43)

> - **Boosting** · Reduces bias
> - Increases variance (large ensemble can cause overfitting)
> - Sequential
> - High dependency between ensemble elements
> - **Bagging** · Reduces variance (large ensemble can’t cause overfitting)
> - Bias is not changed (much)
> - Parallel
> - Want to minimize correlation between ensemble elements. [p. 44](../AIP304/W9/AIP304_2026_Lecture_8.pdf#page=44)

| Feature | Bagging | AdaBoost |
| --- | --- | --- |
| Source of diversity | Bootstrap samples, plus feature subsampling for forests | Sequential reweighting based on mistakes |
| Combination | Usually equal averaging or voting | Weighted votes using $\alpha_m$ |
| Main motivation | Reduce variance of unstable predictors | Reduce bias by combining simple learners |
| Training order | Can fit members in parallel | Each round depends on earlier predictions |
| Limitation | Correlated errors limit the benefit | Repeated mistakes on noisy labels can dominate |

这里的训练误差上界不能直接当作测试误差上界。比较两种集成时，要同时解释训练数据如何变化、投票如何进行，以及它主要想解决哪种误差。

<a id="quiz-w9-l8"></a>

### Self-check 补充自测 · Reusing the Same Stump · 重复使用树桩

An AdaBoost stump misclassifies three of ten equally weighted examples. After the usual update and normalisation, the next stump misclassifies exactly those same three examples. What are its weighted error and vote?

<details><summary>Show answer · 展开答案与中文提示</summary>

The first update assigns the three mistakes a combined weight of $1/2$. Classifying every point exactly as before now gives $e_2=1/2$, hence $\alpha_2=\frac12\ln[(1-e_2)/e_2]=0$. The repeated stump adds no vote.

第二轮仍然只错三个点，但这三个点已经占总权重的一半。不能沿用第一轮的错误率。

</details>

<a id="w10-l10"></a>

## L10 Probabilistic Models 概率模型

[Lecture slides](../AIP304/W10/AIP304_2026_Lecture_10%20Probabilistic%20Models.pdf) · [逐页译文](../AIP304/W10/L10.md) · [Self-check](#quiz-w10-l10) · [Contents](#contents)

### Sample Space and Event Space 样本空间与事件空间

> **Sample space** is the set of possible outcomes of an experiment [p. 4](../AIP304/W10/AIP304_2026_Lecture_10%20Probabilistic%20Models.pdf#page=4)

> - **Events are the things that have probability**: subsets of the sample space. All even throws, all throws higher than three, etc.
> - **powerset**: the set of all subsets [p. 5](../AIP304/W10/AIP304_2026_Lecture_10%20Probabilistic%20Models.pdf#page=5)

> - Random variables in ML:
> - features i of instance: $X_i$
> - class of instance: $Y$
> - Model (parameters): $M$ [p. 6](../AIP304/W10/AIP304_2026_Lecture_10%20Probabilistic%20Models.pdf#page=6)

公平六面骰子的 $\Omega=\{1,2,3,4,5,6\}$。事件“偶数”包含三个结果，所以概率为 $3/6$。

#### Probability vs Probability Density 概率与概率密度

> - $p(X=0)$: the probability that $X$ takes the value 0
> - A number between 0 and 1
> - $p(X=x)$: the probability that $X$ takes the value $x$.
> - A function of $x$. [p. 7](../AIP304/W10/AIP304_2026_Lecture_10%20Probabilistic%20Models.pdf#page=7)

> Discrete: what is the probability that the outcome is 1? [p. 8](../AIP304/W10/AIP304_2026_Lecture_10%20Probabilistic%20Models.pdf#page=8)

| Quantity | Discrete variable | Continuous variable with a density |
| --- | --- | --- |
| Description | Probability mass function $p(x)$ | Probability density function $f(x)$ |
| Total | $\sum_x p(x)=1$ | $\int_{-\infty}^{\infty}f(x)\,dx=1$ |
| Single point | $P(X=x)=p(x)$ | $P(X=x)=0$ |
| Interval $[a,b]$ | Sum the masses in the interval. | Integrate $f$ from $a$ to $b$. |

A density may be higher than 1. For a uniform variable on $[0,0.25]$ the density is 4 throughout the interval, and the area is $4(0.25)=1$. For a continuous random variable, a density evaluated at a data point still contributes to a likelihood.

### Joint, Marginal and Conditional Probabilities 联合、边缘与条件概率

> - joint probability: $p(X,Y)$
> - marginal probability: $p(X)$
> - conditional probability: $p(X\mid Y)$
> - Age = {young, teen, old}
> - Teeth = {healthy, unhealthy, fake} [p. 9](../AIP304/W10/AIP304_2026_Lecture_10%20Probabilistic%20Models.pdf#page=9)

The table on pp. 10–13 gives a joint distribution over age $A$ and teeth $T$. Each entry below is a **count out of 18**.

| Age | Healthy $h$ | Unhealthy $u$ | Fake $f$ | Row total |
| --- | ---: | ---: | ---: | ---: |
| Young $y$ | 5 | 3 | 1 | 9 |
| Teen $t$ | 1 | 1 | 2 | 4 |
| Old $o$ | 1 | 1 | 3 | 5 |
| Column total | 7 | 5 | 6 | 18 |

> $p(\mathrm{Age}=\mathrm{old}\ \&\ \mathrm{Teeth}=\mathrm{healthy})$ [p. 10](../AIP304/W10/AIP304_2026_Lecture_10%20Probabilistic%20Models.pdf#page=10)

> What is P(Age = old) ? [p. 11](../AIP304/W10/AIP304_2026_Lecture_10%20Probabilistic%20Models.pdf#page=11)

> $p(T=f\mid A=y)=p(f,y)/p(y)=1/9$ [p. 13](../AIP304/W10/AIP304_2026_Lecture_10%20Probabilistic%20Models.pdf#page=13)

三道题依次为一个单元格 $1/18$、整行加总 $(1+1+3)/18=5/18$、限制在 young 行之后的比例 $(1/18)/(9/18)=1/9$。

> Which means: $p(x,y)=p(x\mid y)p(y)$ [p. 14](../AIP304/W10/AIP304_2026_Lecture_10%20Probabilistic%20Models.pdf#page=14)

- **Joint** probability uses one cell over the total. $P(A=o,T=f)=3/18$.
- **Marginal** probability sums over the unused variable. $P(A=o)=5/18$ and $P(T=f)=6/18$.
- **Conditional** probability restricts the denominator to the known event. $P(T=f\mid A=o)=3/5$ while $P(A=o\mid T=f)=3/6$.

For example, $P(T=f\mid A=y)=(1/18)/(9/18)=1/9$. The joint probability of young and fake teeth would equal $(9/18)(6/18)=1/6$ if the variables were independent. The observed joint is $1/18$, so the table contradicts independence.

#### Independence and Conditional Independence 独立与条件独立

> - $X$ and $Y$ are **independent** if $p(X,Y)=p(X)p(Y)$
> - which implies $p(X\mid Y)=p(X)$
> - $X$ and $Y$ are **conditionally independent** given $Z$ if $p(X,Y\mid Z)=p(X\mid Z)\,p(Y\mid Z)$ [p. 15](../AIP304/W10/AIP304_2026_Lecture_10%20Probabilistic%20Models.pdf#page=15)

> - A: Alice is home in time for dinner
> - B: Bob is home in time for dinner
> - G: a monster attacks the city
> - $p(A,B\mid G)=p(A\mid B)\,p(B\mid G)$
> - $p(A\mid G,B)=p(A\mid G)$ [p. 16](../AIP304/W10/AIP304_2026_Lecture_10%20Probabilistic%20Models.pdf#page=16)

**核对条件** · 第 16 页第一式印成了 $p(A\mid B)$。根据第 15 页定义和第 16 页末式，在 $A\perp B\mid G$ 下应为 $p(A\mid G)p(B\mid G)$。

$$
\begin{aligned}
X\perp Y&\Longleftrightarrow p(x,y)=p(x)p(y),\\
X\perp Y\mid C&\Longleftrightarrow p(x,y\mid c)=p(x\mid c)p(y\mid c).
\end{aligned}
$$

With positive conditioning probabilities, the second line is equivalent to $p(x\mid y,c)=p(x\mid c)$. In the example on p. 16, a common event $G$ may affect the arrivals of both Alice and Bob. If their arrivals are conditionally independent given $G$, then $p(A,B\mid G)=p(A\mid G)p(B\mid G)$.

条件独立要把同一个条件放进两个因子。总体上两个特征可以一起变化，按共同原因分组以后，它们才可能独立。后面的朴素贝叶斯用的就是这种假设。

### Bayes' Rule 贝叶斯法则

> **the inversion problem**: It’s easy to express the probability of an observable given some hidden cause (assuming we have a model of the world). However, we usually want the opposite. [p. 17](../AIP304/W10/AIP304_2026_Lecture_10%20Probabilistic%20Models.pdf#page=17)

> - caused by traffic
> - caused by monster
> - caused by snowfall [p. 19](../AIP304/W10/AIP304_2026_Lecture_10%20Probabilistic%20Models.pdf#page=19)

$$
p(m\mid a)=\frac{p(a\mid m)p(m)}{p(a\mid t)p(t)+p(a\mid m)p(m)+p(a\mid s)p(s)}.
$$

> $p(X\mid Y)=\frac{p(Y,X)}{p(Y)}=\frac{p(Y\mid X)p(X)}{p(Y)}$ [p. 20](../AIP304/W10/AIP304_2026_Lecture_10%20Probabilistic%20Models.pdf#page=20)

分母要把所有互斥且穷尽的候选原因加起来。换成模型参数 $\theta$ 和观测数据 $D$ 后，同一公式可以用来求后验概率。

The product rule gives two ways to form the same joint probability, $p(D,\theta)=p(D\mid\theta)p(\theta)=p(\theta\mid D)p(D)$. For a discrete set of candidate models,

$$
p(\theta\mid D)=\frac{p(D\mid\theta)p(\theta)}
{\sum_{\theta'}p(D\mid\theta')p(\theta')}.
$$

| Name | Expression | Meaning |
| --- | --- | --- |
| Prior | $p(\theta)$ | Plausibility before observing these data |
| Likelihood | $L(\theta)=p(D\mid\theta)$ | Fit of a candidate model to the fixed observations |
| Evidence | $p(D)$ | Probability of the observations after averaging over the prior |
| Posterior | $p(\theta\mid D)$ | Updated distribution over the models |

For a continuous parameter, the denominator uses an integral over its prior density. A likelihood is a function of $\theta$ with the observations held fixed. It need not sum or integrate to one over $\theta$.

### Frequentist Learning 频率学派

> - In **frequentist learning**, we are given some data, and our job is to guess the model that generated the data, by picking the right $\theta$ so the probability distribution fits
> - Build algorithm that gives us a **point estimate** for our model parameter
> - **Maximum likelihood principle**: we should guess the model for which the probability of seeing the data that we saw is highest
> - The function $L(\theta)=p(X\mid\theta)$ is called the likelihood. [p. 22](../AIP304/W10/AIP304_2026_Lecture_10%20Probabilistic%20Models.pdf#page=22)

#### Which Coin? 硬币例题

> We have two coins, a bent one and a straight one: flipping these coins gives us different probabilities of heads and tails; we ask a friend to pick a random coin once without showing us, and to flip it twelve times [p. 23](../AIP304/W10/AIP304_2026_Lecture_10%20Probabilistic%20Models.pdf#page=23)

> Since the coin flips are **independent**, the probability over the whole sequence is just the product over the probabilities of the individual flips [p. 26](../AIP304/W10/AIP304_2026_Lecture_10%20Probabilistic%20Models.pdf#page=26)

One coin is selected and tossed repeatedly. The straight coin $S$ gives heads with probability $1/2$, the bent coin $B$ with probability $4/5$. The exact observed sequence `HTHHHTHHTHTH` contains eight heads and four tails.

$$
\begin{aligned}
L(S)&=(1/2)^{12}=0.000244140625,\\
L(B)&=(4/5)^8(1/5)^4\approx0.000268435456.
\end{aligned}
$$

> The likelihood for the bent coin is slightly higher, so that’s the preferred model under the maximum likelihood criterion [p. 26](../AIP304/W10/AIP304_2026_Lecture_10%20Probabilistic%20Models.pdf#page=26)

#### Log-likelihood and Loss 对数似然与损失

> The logarithm is a monotonic function (it always gets bigger if the input gets bigger) so the likelihood and the log-likelihood have their maxima in the same place, but the log-likelihood is often easier to manipulate symbolically [p. 27](../AIP304/W10/AIP304_2026_Lecture_10%20Probabilistic%20Models.pdf#page=27)

> - (LOG) LIKELIHOOD: What we **maximise** to fit a probability model
> - LOSS: What we **minimise** to fit a machine learning model [p. 28](../AIP304/W10/AIP304_2026_Lecture_10%20Probabilistic%20Models.pdf#page=28)

> In fact, if we want to fit a probability distribution with a gradient based method, we usually take the **negative log-likelihood**, so that we can do gradient descent to find the optimum [p. 27](../AIP304/W10/AIP304_2026_Lecture_10%20Probabilistic%20Models.pdf#page=27)

$$
\hat\theta_{\rm ML}=\arg\max_\theta\prod_i p(x_i\mid\theta)
=\arg\max_\theta\sum_i\ln p(x_i\mid\theta)
=\arg\min_\theta\left[-\sum_i\ln p(x_i\mid\theta)\right].
$$

That last expression is **negative log-likelihood**. In [L3](#w3-l3) the corresponding loss for observed class labels was cross-entropy.

#### Maximum Likelihood for the Normal Distribution 正态分布的最大似然估计

> To find a model which gives the data a high likelihood, we need to align the cluster of datapoints in the middle with the region of high probability density in the middle of the bell curve [p. 32](../AIP304/W10/AIP304_2026_Lecture_10%20Probabilistic%20Models.pdf#page=32)

> If we keep the mean fixed, and look at the variance, we see that there is a tradeoff: high variance gives the outliers a high density, but hurts the density we get from the cluster in the middle [p. 33](../AIP304/W10/AIP304_2026_Lecture_10%20Probabilistic%20Models.pdf#page=33)

> The probability density of the whole dataset is simply the **product of the individual probability densities**, since the data was independently drawn from the same distribution [p. 34](../AIP304/W10/AIP304_2026_Lecture_10%20Probabilistic%20Models.pdf#page=34)

Write $v=\sigma^2>0$ for the variance. The density and log-likelihood are

$$
p(x\mid\mu,v)=\frac{1}{\sqrt{2\pi v}}\exp\!\left(-\frac{(x-\mu)^2}{2v}\right),\qquad
\ell=-\frac N2\ln(2\pi v)-\frac1{2v}\sum_i(x_i-\mu)^2.
$$

To estimate the mean with $v$ fixed, only the sum of squared deviations matters. To estimate the variance, retain the normalising term as well.

$$
\begin{aligned}
\frac{\partial\ell}{\partial\mu}
&=\frac1v\sum_i(x_i-\mu)=0
&&\Longrightarrow \hat\mu=\frac1N\sum_i x_i,\\
\frac{\partial\ell}{\partial v}
&=-\frac{N}{2v}+\frac{\sum_i(x_i-\mu)^2}{2v^2}=0
&&\Longrightarrow \hat v=\frac1N\sum_i(x_i-\hat\mu)^2.
\end{aligned}
$$

For nonconstant observations this gives the Gaussian maximum-likelihood estimates. The unbiased sample variance after estimating the mean divides by $N-1$. The next lecture returns to this distinction and the weighted version of both estimates.

### Bayesian Learning 贝叶斯学习

> - Want to know the distribution $p(\theta\mid D)$: a distribution over all available models, given the data that we've observed
> - The distribution with the reverse conditional $p(D\mid\theta)$ is much easier to work out [p. 37](../AIP304/W10/AIP304_2026_Lecture_10%20Probabilistic%20Models.pdf#page=37)

> - The distribution we want to work out is called the **posterior distribution**
> - Posterior means "after", as in: this is our belief about the true model after we've seen the data
> - The **prior distribution**: Prior means before, as in: this is our belief about the true model before we've seen the data [p. 38](../AIP304/W10/AIP304_2026_Lecture_10%20Probabilistic%20Models.pdf#page=38)

#### Bayesian Example · Prior and Model Evidence 先验与证据

> - To establish a prior: what is the probability of each coin in our model space?
> - we believe each coin is equally likely so both get 0.5 probability
> - if we had two fair coins and one bent one, we could set the prior to 1/3 for bent and 2/3 for fair [p. 40](../AIP304/W10/AIP304_2026_Lecture_10%20Probabilistic%20Models.pdf#page=40)

> Model evidence $p(D)$: the probability of the data with the model marginalized out [p. 41](../AIP304/W10/AIP304_2026_Lecture_10%20Probabilistic%20Models.pdf#page=41)

> If we choose a uniform prior (each model gets the same probability), then the priors cancel out [p. 43](../AIP304/W10/AIP304_2026_Lecture_10%20Probabilistic%20Models.pdf#page=43)

> - In the Bayesian approach we get a distribution on the model space
> - $p(\mathrm{Straight}\mid D)=0.48$
> - $p(\mathrm{Bent}\mid D)=0.52$
> - “Bent is the most likely model” [p. 44](../AIP304/W10/AIP304_2026_Lecture_10%20Probabilistic%20Models.pdf#page=44)

第 44 页左侧列出两枚硬币的后验，右侧引号中是频率学派选出的单一模型。以下分别代入第 40 页的两个先验。

| Prior | Posterior of $B$ | Interpretation |
| --- | --- | --- |
| $P(B)=P(S)=1/2$ | $L(B)/(L(B)+L(S))\approx0.5237$ | Slight preference for the bent coin |
| $P(B)=1/3,\ P(S)=2/3$ | $L(B)/(L(B)+2L(S))\approx0.3547$ | The straight coin has more posterior mass. |

The second row uses the lecture's alternative prior of two straight coins and one bent coin. If the question asks for **exactly eight heads in any order**, multiply both likelihoods by $\binom{12}{8}$. This changes the evidence and cancels in the posterior ratio.

若题目限定在两枚候选硬币里选，只比较两个似然。若允许任意正面概率 $q$，最大化 $8\ln q+4\ln(1-q)$ 得 $\hat q=8/12$。两题的候选参数范围不同。

### Generative and Discriminative Classifiers 生成式与判别式

> - A **generative classifier** focuses on learning a distribution on the feature space given the class $p(X=s\mid Y)$
> - this distribution is then combined with Bayes’ rule to get the probability over the classes, conditioned on the data
> - A **discriminative classifier** learns the function $p(Y\mid X=x)$ directly with $X$ as input and class probabilities as output [p. 46](../AIP304/W10/AIP304_2026_Lecture_10%20Probabilistic%20Models.pdf#page=46)

> For the Bayes classifier, we start with the probability we’re interested in p(Y|X): the probability of the class given the data [p. 47](../AIP304/W10/AIP304_2026_Lecture_10%20Probabilistic%20Models.pdf#page=47)

#### Bayes Classifier Algorithm 贝叶斯分类器

> Multivariate normal distribution (MVN) is just an extension of the normal distribution to multiple dimensions [p. 48](../AIP304/W10/AIP304_2026_Lecture_10%20Probabilistic%20Models.pdf#page=48)

> - Choose class of prob. distributions M (for instance MVNs)
> - Fit params $\mu_p,\Sigma_p$ to all positive points: $p(x\mid\mathrm{pos})=N(x\mid\mu_p,\Sigma_p)$
> - Fit params $\mu_n,\Sigma_n$ to all negative points: $p(x\mid\mathrm{neg})=N(x\mid\mu_n,\Sigma_n)$
> - Estimate $P(Y)$ from the class frequencies in the training data, or use domain-specific information.
> - Compute class probabilities/probability densities [p. 49](../AIP304/W10/AIP304_2026_Lecture_10%20Probabilistic%20Models.pdf#page=49)

$$
p(\mathrm{pos}\mid x)=\frac{p(x\mid\mathrm{pos})p(\mathrm{pos})}{p(x\mid\mathrm{pos})p(\mathrm{pos})+p(x\mid\mathrm{neg})p(\mathrm{neg})}.
$$

令 $\pi_c=P(Y=c)$，多分类时先算 $s_c=\pi_c\,p(x\mid c)$，再归一化。

$$
P(c\mid x)=\frac{s_c}{\sum_j s_j},\qquad
\hat c=\arg\max_c s_c
$$

The prediction rule here assumes equal cost for each wrong decision. A Gaussian classifier fits a mean and covariance within every class. Equal-density boundaries coincide with equal-posterior boundaries when the class priors are equal. Different priors change the comparison.

### Naïve Bayes 朴素贝叶斯

> - This just assumes that all features are independent, **conditional on the class** (for all classes)
> - Note that we do not assume that the features are independent: it’s perfectly possible for one feature to be dependent on another feature, but they are **conditionally independent** [p. 51](../AIP304/W10/AIP304_2026_Lecture_10%20Probabilistic%20Models.pdf#page=51)

> - Assume independence between all features, **conditional on the class**.
> - $p(X_1,X_2\mid Y)=p(X_1\mid Y)p(X_2\mid Y)$
> - Often used with categorical features. [p. 52](../AIP304/W10/AIP304_2026_Lecture_10%20Probabilistic%20Models.pdf#page=52)

> That means we can take our estimates for the probability of each feature, and multiply them together to get the probability of the whole instance [p. 56](../AIP304/W10/AIP304_2026_Lecture_10%20Probabilistic%20Models.pdf#page=56)

$$
s_c=\pi_c\prod_jp(x_j\mid c),\qquad
\ln s_c=\ln\pi_c+\sum_j\ln p(x_j\mid c).
$$

Log scores are convenient when many small probabilities would underflow. Scores suffice for a class decision. For posterior probabilities, normalise the original scores or apply softmax to their logs.

#### Pill and Meeting 第 53–58 页邮件分类

> - Instances are emails classified as ham or spam, and each feature indicates whether a particular word occurs in that instance
> - We are building a generative classifier, so we should start by estimating the probability of the data given the class
> - The Naïve Bayes assumption says that we can do this for each feature independently and just multiply the probabilities [p. 53](../AIP304/W10/AIP304_2026_Lecture_10%20Probabilistic%20Models.pdf#page=53)

> Now, let's imagine a new email comes in, one which contains the words **pill and meeting**: what class do we think it is? [p. 57](../AIP304/W10/AIP304_2026_Lecture_10%20Probabilistic%20Models.pdf#page=57)

| Class | Prior | Pill present | Meeting present | Joint score |
| --- | ---: | ---: | ---: | ---: |
| Ham | $6/11$ | $2/6$ | $5/6$ | $5/33=25/165$ |
| Spam | $5/11$ | $3/5$ | $1/5$ | $3/55=9/165$ |

> - If we work out the probability of spam in the same way, we see that the Naive Bayes classifier assigns the class ham the most probability
> - If we want proper class probabilities all we have to do is **normalize these values** (that is, divide by (5/33) + (3/55)) [p. 58](../AIP304/W10/AIP304_2026_Lecture_10%20Probabilistic%20Models.pdf#page=58)

The common denominator is $34/165$. The resulting probabilities are $25/34\approx0.7353$ for ham and $9/34\approx0.2647$ for spam. Predict **ham**.

**Change one feature 补充练习.** If `pill` occurs and `meeting` is absent, use the complementary probabilities. The ham score is $(6/11)(2/6)(1/6)=1/33$. The spam score is $(5/11)(3/5)(4/5)=12/55$. Normalisation gives $P(\text{spam}\mid x)=36/41$.

这里每个词都是一个二元变量。明确“没出现”时要用对应的补概率。若这个特征根本没有被观测到，才需要把未知取值边缘化。

#### Laplace Smoothing with Pseudo-observations 拉普拉斯平滑

> - While naive Bayes can work surprisingly well with these estimators, we do run into a problem if for some feature a particular value does not occur
> - In that case, we estimate the probability as 0 [p. 59](../AIP304/W10/AIP304_2026_Lecture_10%20Probabilistic%20Models.pdf#page=59)

> Since the whole estimate of our probability is just a long product, if one of the factors becomes zero, the whole thing collapses [p. 60](../AIP304/W10/AIP304_2026_Lecture_10%20Probabilistic%20Models.pdf#page=60)

> - To remedy this, we need to apply smoothing
> - The simplest way to do that is to add **pseudo-observations** [p. 61](../AIP304/W10/AIP304_2026_Lecture_10%20Probabilistic%20Models.pdf#page=61)

> - In practice, we don’t actually need to add the pseudo-observations literally, we just change our estimator
> - λ can be 0.01 [p. 62](../AIP304/W10/AIP304_2026_Lecture_10%20Probabilistic%20Models.pdf#page=62)

One zero factor can remove a class from the product. For a feature with $V$ possible values, class size $N_c$ and count $n_{v,c}$, add $\lambda$ hypothetical observations to **each** value.

$$
\widehat P(X_j=v\mid c)=\frac{n_{v,c}+\lambda}{N_c+\lambda V}.
$$

Page 59 changes the example so that all five spam messages have the feature. With add-one smoothing, the unseen value receives $1/7$ and the observed value $6/7$. The denominator uses the number of possible values of this feature.

#### Continuous Naïve Bayes 连续型特征

> - If we use normal distributions, then the independence assumption means that we fit a univariate normal distribution to each feature independently
> - The distribution over the whole space for each class then becomes a multivariate normal whose **covariance matrix is diagonal** (all off-diagonal elements are zero) [p. 63](../AIP304/W10/AIP304_2026_Lecture_10%20Probabilistic%20Models.pdf#page=63)

![Permitted axis-aligned Gaussian contours and a tilted contour excluded by the conditional independence assumption](../AIP304/W10/image/L10/zh-p64.jpg)

比较模型时先写清楚在拟合什么分布，再问是否允许类内特征相关。普通高斯分类器可以估计完整协方差，朴素贝叶斯把类内协方差限制为对角形式。

<a id="quiz-w10-l10"></a>

### Self-check 补充自测 · An Unobserved Word · 未观测与未出现

In the email example, the word pill is present but the feature for meeting is unavailable. Find the ham and spam posteriors under the fitted naïve Bayes model, assuming the missingness conveys no extra information.

<details><summary>Show answer · 展开答案与中文提示</summary>

Sum over the two possible values of the unavailable feature. Its probabilities add to 1 in each class. The scores are $(6/11)(2/6)=2/11$ and $(5/11)(3/5)=3/11$. Normalising gives $P(\mathrm{ham}\mid\mathrm{pill})=2/5$ and $P(\mathrm{spam}\mid\mathrm{pill})=3/5$.

如果明确知道 meeting 没有出现，就要乘上它的缺席概率。如果这个字段根本没有观测到，就将两种可能加总。

</details>

<a id="w11-l11"></a>

## L11 K-Means and EM Algorithm 聚类与期望最大化

[Lecture slides](../AIP304/W11/AIP304_2026_Lecture_11%20KMeans%20EM%20Algorithm.pdf) · [逐页译文](../AIP304/W11/L11.md) · [Self-check](#quiz-w11-l11) · [Contents](#contents)

### Clustering 聚类

> - Partition data into clusters so points in a cluster are more similar than across clusters
> - **Discovery** : find songs similar to songs you like; determine market segments
> - **Hierarchy** : find good taxonomy of species from genes
> - **Quantization** : compress a data set by reducing choices
> - **Graph partitioning** : image segmentation; find groups in social networks [p. 4](../AIP304/W11/AIP304_2026_Lecture_11%20KMeans%20EM%20Algorithm.pdf#page=4)

#### $k$-Means Clustering 聚类目标

> - partition $n$ points into $k$ disjoint clusters
> - assign each input point $X_i$ a cluster label $y_i\in[1,k]$
> - cluster $i$'s mean is $\mu_i=\frac{1}{n_i}\sum_{y_j=i} X_j$, given $n_i$ points in cluster $i$
> - Find $y$ that minimizes $\sum_{i=1}^k \sum_{y_j=i}\lVert X_j-\mu_i\rVert^2$ [p. 7](../AIP304/W11/AIP304_2026_Lecture_11%20KMeans%20EM%20Algorithm.pdf#page=7)

这里 $i$ 标记簇，$j$ 标记样本。把某一维特征放大 100 倍，它对平方距离的贡献就变为原来的 10,000 倍。

#### $k$-Means Algorithm (Lloyd's Algorithm) 两步交替优化

> Alternate between [p. 8](../AIP304/W11/AIP304_2026_Lecture_11%20KMeans%20EM%20Algorithm.pdf#page=8)

> 1) $y_j$'s are fixed; update $\mu_i$'s
> 2) $\mu_i$'s are fixed; update $y_j$'s [p. 8](../AIP304/W11/AIP304_2026_Lecture_11%20KMeans%20EM%20Algorithm.pdf#page=8)

> **Halt** when step 2) changes no assignments [p. 8](../AIP304/W11/AIP304_2026_Lecture_11%20KMeans%20EM%20Algorithm.pdf#page=8)

> - the optimal cluster mean $\mu_i$ is the mean of the points in cluster $i$
> - the optimal $y$ assigns each point $X_i$ to the closest center $\mu_i$ [p. 8](../AIP304/W11/AIP304_2026_Lecture_11%20KMeans%20EM%20Algorithm.pdf#page=8)

**Step 1** · 固定标签。写 $C_i=\{j:y_j=i\}$，对非空簇的平方误差求导。

$$
\nabla_{\mu_i}\sum_{j\in C_i}\lVert X_j-\mu_i\rVert^2=2\sum_{j\in C_i}(\mu_i-X_j)=0\quad\Longrightarrow\quad \mu_i=\frac1{n_i}\sum_{j\in C_i}X_j.
$$

**Step 2** · 固定中心。每个点独立取 $y_j\in\arg\min_i\lVert X_j-\mu_i\rVert^2$。距离相同时采用一致的决策规则。

#### $k$-Means Initialization 从哪一步开始

> - **Forgy method** : choose $k$ random distinct points to be initial $\mu_i$'s, go to Step 2)
> - **Random partition** : randomly assign each point to a cluster, go to Step 1)
> - **$k$-means++** : like Forgy, but biased distribution
> - each center is chosen with a preference for points far from previous centers [p. 12](../AIP304/W11/AIP304_2026_Lecture_11%20KMeans%20EM%20Algorithm.pdf#page=12)

先有标签从 Step 1 开始。先有中心从 Step 2 开始。下面的数值例子给了中心。

**Worked example 补充例题.** For $1,2,8,9$, start with centres 1 and 8.

| Stage | First cluster | Second cluster | Objective |
| --- | --- | --- | ---: |
| Assign to old centres | $\{1,2\}$ | $\{8,9\}$ | $0+1+0+1=2$ |
| Update the means | $\mu_1=1.5$ | $\mu_2=8.5$ | $4(0.5^2)=1$ |
| Assign again | $\{1,2\}$ | $\{8,9\}$ | 1 |

The denominator in the mean requires $n_i>0$. If a cluster becomes empty, the implementation needs a policy such as reinitialising its centre. This is separate from resolving a tie between equally close centres.

#### $k$-Means Algorithm Properties 收敛与局部最优

> - Both steps decrease objective function (unless they change nothing)
> - Therefore, the algorithm never returns to a previous assignment
> - Hence it must terminate
> - Usually very fast in practice
> - Finds a **local minimum**, often not global [p. 10](../AIP304/W11/AIP304_2026_Lecture_11%20KMeans%20EM%20Algorithm.pdf#page=10)

> An example of 4-means clustering fails to find global minimum : [p. 11](../AIP304/W11/AIP304_2026_Lecture_11%20KMeans%20EM%20Algorithm.pdf#page=11)

![An initial choice can split one natural group and combine two others](../AIP304/W11/image/L11/zh-p11.jpg)

> Run k-means multiple times with random starts, for example : [p. 13](../AIP304/W11/AIP304_2026_Lecture_11%20KMeans%20EM%20Algorithm.pdf#page=13)

The six runs on p. 13 have objective values $320.9,235.8,235.8,235.8,235.8,310.9$. With the same features and the same $k$, select a run reaching **235.8**. Swapping colour or index names does not change a partition.

每一步都让当前目标不增，只能说明本轮更新没有变差。不同初始中心可能走到不同的局部解。若同时改变 $k$，簇越多通常越容易压低训练平方和，不能据此直接选出最佳 $k$。

#### Within-cluster Variation 簇内差异

> - Equivalent objective function, expressed wholly in terms of sample points, called the **within-cluster variation**
> - if some features are much larger than others, they will tend to dominate the Euclidean distance
> - so if you have features in different units of measurement, you probably should normalize them
> - but if you have features in the same unit of measurement, you usually shouldn’t, but it depends on context [p. 14](../AIP304/W11/AIP304_2026_Lecture_11%20KMeans%20EM%20Algorithm.pdf#page=14)

第 14 页对同一簇内的有序点对求和。下面展开平方，核对它与第 7 页目标的关系。

For one cluster $C$ of size $n$ and mean $\mu$, the ordered pair sum expands as

$$
\begin{aligned}
\sum_{i,j\in C}\|x_i-x_j\|^2
&=2n\sum_{i\in C}\|x_i\|^2-2\left\|\sum_{i\in C}x_i\right\|^2\\
&=2n\sum_{i\in C}\|x_i-\mu\|^2.
\end{aligned}
$$

Dividing the left side by $n$ gives **twice** the centroid objective. On $\{1,2\}$ the ordered distances sum to 2, giving $2/2=1$ compared with the centroid sum of 0.5. Multiplying an objective by 2 preserves the minimisers.

#### $k$-Medoid Clustering 中心点聚类

> - Generalizes k-means beyond Euclidean distance
> - Specify a distance function/dissimilarity between points
> - Replace mean with **medoid** : the sample point that minimizes total distance to other points in same cluster
> - so the medoid of a cluster is always one of the input points
> - One difficulty with k-means and k-medoid, is that you have to choose the number k of clusters before you start, and there isn’t any reliable way to guess how many clusters will best fit the data [p. 15](../AIP304/W11/AIP304_2026_Lecture_11%20KMeans%20EM%20Algorithm.pdf#page=15)

给定簇 $C$，在已有样本中选 $j\in C$，使 $\sum_{i\in C}d(x_i,x_j)$ 最小。算术平均数可能不属于样本集合。

### Normal Distribution 正态分布

> If we have a bunch of values, such as measurements of some quantity, and if they are normally distributed, then their **maximum likelihood estimate** works out as the mean [p. 18](../AIP304/W11/AIP304_2026_Lecture_11%20KMeans%20EM%20Algorithm.pdf#page=18)

> If we strip away the complexity, this is the only really important part of the normal distribution: **a negative exponential for the squared distance to the mean** [p. 21](../AIP304/W11/AIP304_2026_Lecture_11%20KMeans%20EM%20Algorithm.pdf#page=21)

> - If we add a 0.5 multiplier to the inputs, the inflection points hit -1 and 1 exactly
> - This gives us a curve for which the characteristic scale is [-1, 1] [p. 25](../AIP304/W11/AIP304_2026_Lecture_11%20KMeans%20EM%20Algorithm.pdf#page=25)

> Shifting a curve forward by mu points is the same as shifting the coordinates backward [p. 27](../AIP304/W11/AIP304_2026_Lecture_11%20KMeans%20EM%20Algorithm.pdf#page=27)

> Finally, to make this a proper probability density function, we need to make sure the **area under the curve sums to one**, by integrating over the whole real number line [p. 28](../AIP304/W11/AIP304_2026_Lecture_11%20KMeans%20EM%20Algorithm.pdf#page=28)

> - normalization
> - squared exponential decay
> - scale modifier
> - squared error [p. 29](../AIP304/W11/AIP304_2026_Lecture_11%20KMeans%20EM%20Algorithm.pdf#page=29)

$$
\mathrm N(x\mid\mu,\sigma)=\frac{1}{\sqrt{2\pi\sigma^2}}\exp\left[-\frac{1}{2\sigma^2}(\mu-x)^2\right].
$$

令 $u=(x-\mu)/\sigma$。$e^{-u^2/2}$ 在 $u=\pm1$ 处有拐点，对应原坐标 $\mu\pm\sigma$。$\mu$ 决定中心，$\sigma$ 决定宽度，前面的常数把曲线下面积调到 1。

#### Multivariate Normal (MVN) 多元正态分布

> - A curve that decays squared-exponentially in all directions
> - Think of this as spinning the 1-D function around the origin [p. 31](../AIP304/W11/AIP304_2026_Lecture_11%20KMeans%20EM%20Algorithm.pdf#page=31)

> We normalize first, and then introduce the parameters, resulting in the probability density function of the **standard MVN** (zero mean, and variance one in every direction) [p. 33](../AIP304/W11/AIP304_2026_Lecture_11%20KMeans%20EM%20Algorithm.pdf#page=33)

> - Imagine that we sample a point X from the standard normal distribution
> - We then transform that point by a linear transformation defined by **matrix A and vector t**, resulting in a vector Y [p. 34](../AIP304/W11/AIP304_2026_Lecture_11%20KMeans%20EM%20Algorithm.pdf#page=34)

> If we transform a sample from x into y, we get a new distribution, with a new mean, and our inflection circle becomes an **inflection ellipse** [p. 35](../AIP304/W11/AIP304_2026_Lecture_11%20KMeans%20EM%20Algorithm.pdf#page=35)

> Consider, that the probability of ending up inside the inflection circle on the left must be the same as the probability of ending up inside the ellipse on the right. [p. 36](../AIP304/W11/AIP304_2026_Lecture_11%20KMeans%20EM%20Algorithm.pdf#page=36)

> This suggests that if we pick a point y on the right, and we want to know its density, we can **reverse the transformation**, to give us the equivalent point x on the left [p. 37](../AIP304/W11/AIP304_2026_Lecture_11%20KMeans%20EM%20Algorithm.pdf#page=37)

按第 34 页的记号，$X\sim\mathcal N(0,I)$，$Y=AX+t$。若 $A$ 可逆，逆变换为 $X=A^{-1}(Y-t)$。

$$
\mathbb E[Y]=t=\mu,\qquad\operatorname{Cov}(Y)=AIA^\top=AA^\top=\Sigma.
$$

体积放大 $\lvert\det A\rvert=\sqrt{\det\Sigma}$ 倍。保持区域内概率相同，就要把密度除以这个因子。下面用 $x$ 记变换后的取值。

> The final functional form in terms of the mean and the covariance matrix: [p. 39](../AIP304/W11/AIP304_2026_Lecture_11%20KMeans%20EM%20Algorithm.pdf#page=39)

$$
\mathcal N(x\mid\mu,\Sigma)=
\frac{\exp\!\left[-\tfrac12(x-\mu)^\top\Sigma^{-1}(x-\mu)\right]}
{(2\pi)^{d/2}\sqrt{\det\Sigma}}.
$$

> How to sample from an MVN: sample from the standard MVN by stacking d samples from the univariate normal in a vector, and then transform this to a sample from an MVN with any mean or covariance matrix by finding A and transforming as appropriate [p. 40](../AIP304/W11/AIP304_2026_Lecture_11%20KMeans%20EM%20Algorithm.pdf#page=40)

**Worked example 补充例题.** If $A=\operatorname{diag}(2,3)$, the standard deviations become 2 and 3, the covariance is $\operatorname{diag}(4,9)$ and the volume multiplier is 6. The central density is one sixth of the original central density.

#### Maximum Likelihood Estimators 最大似然估计

> - For an unbiased estimator, we need to divide by **n-1** instead
> - for large data, the difference has minimal impact [p. 48](../AIP304/W11/AIP304_2026_Lecture_11%20KMeans%20EM%20Algorithm.pdf#page=48)

> For the normal distributions, the same as for the unweighted case, except the sum becomes a **weighted sum**, and we divide by the **sum of the weights**, instead of by n [p. 49](../AIP304/W11/AIP304_2026_Lecture_11%20KMeans%20EM%20Algorithm.pdf#page=49)

> For the multivariate normal distribution, these are the maximum likelihood estimators [p. 53](../AIP304/W11/AIP304_2026_Lecture_11%20KMeans%20EM%20Algorithm.pdf#page=53)

$$
n_\omega=\sum_i\omega_i,\qquad \mu=\frac1{n_\omega}\sum_i\omega_i x_i,\qquad \Sigma=\frac1{n_\omega}\sum_i\omega_i(x_i-\mu)(x_i-\mu)^\top.
$$

权重全为 1 时分母是 $n$。第 48 页改用 $n-1$ 指的是用样本均值估计总体均值时的无偏样本方差。后面 EM 的 M-step 使用最大似然估计。

#### Least Square Regression 联系线性回归

> - When we fit a line using the least squares loss, we are implicitly assuming a model with noise
> - That noise, we are assuming to be **normally distributed** [p. 51](../AIP304/W11/AIP304_2026_Lecture_11%20KMeans%20EM%20Algorithm.pdf#page=51)

Suppose $t_i=x_i^\top w+b+\epsilon_i$ with independent $\epsilon_i\sim\mathcal N(0,\sigma^2)$ and common variance. The conditional log-likelihood as a function of $w,b$ is

$$
\ell(w,b)=\text{constant}-\frac1{2\sigma^2}\sum_i(t_i-x_i^\top w-b)^2.
$$

> All elements from the normal distribution disappear except the square difference between the predicted output and the actual output, and the objective reduces to **least squares** [p. 52](../AIP304/W11/AIP304_2026_Lecture_11%20KMeans%20EM%20Algorithm.pdf#page=52)

固定噪声方差，最大化对数似然就得到 [L2](#w2-l2) 的最小二乘解。

### Gaussian Mixture Model 高斯混合模型

> Grade distribution as mixture of Normal Distribution [p. 41](../AIP304/W11/AIP304_2026_Lecture_11%20KMeans%20EM%20Algorithm.pdf#page=41)

> - To define a mixture model, we define three separate normal distributions, each with their own parameters, and call these **components**
> - In addition, we also define three weights, which we require to **sum to one** [p. 42](../AIP304/W11/AIP304_2026_Lecture_11%20KMeans%20EM%20Algorithm.pdf#page=42)

> - We scale each by their component weight: since the areas under these curves each were one before we multiplied by the weights, they are now 0.1, 0.5 and 0.4
> - That means that if we sum these functions, the result is combined function with an area of one: a new probability density [p. 44](../AIP304/W11/AIP304_2026_Lecture_11%20KMeans%20EM%20Algorithm.pdf#page=44)

> For each x we observe, each component could be responsible for producing that x, but the different components have different probabilities of being responsible for each x [p. 45](../AIP304/W11/AIP304_2026_Lecture_11%20KMeans%20EM%20Algorithm.pdf#page=45)

**Component weight** · 分量权重 $w_i$ 是加权曲线下的面积。峰越高未必权重越大，还要看曲线的宽度。

#### Hidden Variable Model 隐变量模型

> - The GMM is an example of a **hidden variable model**: the data is produced by picking a component, and then sampling a point from the component
> - We’ll indicate which component we’ve picked by a variable z
> - All we see is the sampled data, but not which component it came from
> - For this reason we call z a hidden variable [p. 60](../AIP304/W11/AIP304_2026_Lecture_11%20KMeans%20EM%20Algorithm.pdf#page=60)

$$
p(x,z=i)=w_i\mathcal N(x\mid\mu_i,\Sigma_i),\qquad p(x)=\sum_{i=1}^k w_i\mathcal N(x\mid\mu_i,\Sigma_i),\qquad \sum_i w_i=1,\ w_i\ge 0.
$$

#### Maximum Likelihood for the GMM 拟合的难点

> - A problem: there’s **a sum inside a logarithm**: we can’t work the sum out of the logarithm, which means we won’t get a nice formulation of the derivative
> - We’ll need the Expectation Maximization (EM) algorithm [p. 55](../AIP304/W11/AIP304_2026_Lecture_11%20KMeans%20EM%20Algorithm.pdf#page=55)

$$
\ell(\theta)=\sum_x\ln\left(\sum_{i=1}^k w_i\mathcal N(x\mid\mu_i,\Sigma_i)\right).
$$

> - Can we just marginalise z out?
> - We’d have to sum over all possible assignments of components to instances.
> - For two components, and just 30 points, this sum has a billion terms! [p. 61](../AIP304/W11/AIP304_2026_Lecture_11%20KMeans%20EM%20Algorithm.pdf#page=61)

第 61 页的 $2^{30}$ 是完整标签向量的数量。独立样本可逐点边缘化，求上式的值无需列出所有标签向量。求最优参数的困难在于分量求和仍在对数内部。

### Expectation Maximization 期望最大化

> - We’ve just seen one example of alternating optimization: the k-Means algorithm
> - The two unknowns are the centers of our clusters, and which cluster each point belongs to [p. 57](../AIP304/W11/AIP304_2026_Lecture_11%20KMeans%20EM%20Algorithm.pdf#page=57)

> - If we knew which component generated each point, we could easily estimate the parameters: just partition the data by component, and use the maximum likelihood estimators on each component
> - And, given the components, and their relative weight, it shouldn’t be too tricky to work out how likely each component is to be responsible for any given instance [p. 62](../AIP304/W11/AIP304_2026_Lecture_11%20KMeans%20EM%20Algorithm.pdf#page=62)

> - Given some $\theta$, we can compute $p(z\mid x)$
> - Given $z$, we can optimise $\theta$ [p. 63](../AIP304/W11/AIP304_2026_Lecture_11%20KMeans%20EM%20Algorithm.pdf#page=63)

> - Initialize components randomly
> - **Expectation**: assign **soft responsibilities** to each point
> - **Maximization**: fit the components to the data, weighted by responsibility
> - The EM algorithm (for GMMs) expands on k-means by replacing the clusters with Gaussians, and by allowing points to “belong” to each Gaussian “to some degree” [p. 64](../AIP304/W11/AIP304_2026_Lecture_11%20KMeans%20EM%20Algorithm.pdf#page=64)

#### E-Step · Responsibilities given the model parameters 求责任度

> - We simply look at the three weighted densities for point x
> - The sum of these defines the total density for x under the GMM [p. 65](../AIP304/W11/AIP304_2026_Lecture_11%20KMeans%20EM%20Algorithm.pdf#page=65)

> - The proportion of this sum that component 2 claims, is the responsibility that we assign to component 2 for producing x
> - In this case, the green component takes most of the responsibility for point x [p. 66](../AIP304/W11/AIP304_2026_Lecture_11%20KMeans%20EM%20Algorithm.pdf#page=66)

$$
r_x^i=p(z=i\mid x,\theta)=\frac{w_i\mathcal N(x\mid\mu_i,\Sigma_i)}{\sum_j w_j\mathcal N(x\mid\mu_j,\Sigma_j)},\qquad\sum_i r_x^i=1.
$$

固定旧参数。第 66 页绿色分量的 $r_x^2$ 就是绿色曲线在 $x$ 处的高度占三条加权曲线在该点总高度的比例。

#### M-Step · Model Parameters given the responsibilities 更新参数

> - For each component i, we now discard the parameters mu and sigma, and recompute them to fit the subset of the data that the component has taken responsibility for
> - we also need to work out the component weights [p. 68](../AIP304/W11/AIP304_2026_Lecture_11%20KMeans%20EM%20Algorithm.pdf#page=68)

> **M**: Choose $\theta$ to maximise L. keep q fixed. [p. 93](../AIP304/W11/AIP304_2026_Lecture_11%20KMeans%20EM%20Algorithm.pdf#page=93)

$$
\begin{aligned}
n_i&=\sum_x r_x^i,&\mu_i&=\frac{1}{n_i}\sum_x r_x^i x,\\
\Sigma_i&=\frac{1}{n_i}\sum_x r_x^i(x-\mu_i)(x-\mu_i)^\top,& w_i&=\frac{n_i}{n}.
\end{aligned}
$$

![Soft assignments and successive estimates of two Gaussian components](../AIP304/W11/image/L11/zh-p73.jpg)

先用上一轮的整套参数算完所有责任度。同一行横着看，判断这个样本怎样分给各个分量。同一列竖着看，计算这个分量得到的有效样本数。更新均值后再用它算协方差。

> K-Means uses **hard cluster assignments**, while EM for GMMs uses **soft probabilistic assignments** [p. 94](../AIP304/W11/AIP304_2026_Lecture_11%20KMeans%20EM%20Algorithm.pdf#page=94)

#### One Complete EM Iteration 补充例题

本例表格用 $r_{ji}$ 代表课件中的 $r_{x_j}^i$。行号 $j$ 是观测编号，列号 $i$ 是分量编号。

Take observations 0 and 10, two equally weighted components, old means 0 and 10, and common variance $v=50/\ln4$. At 0 the ratio of the second density to the first is $\exp[-100/(2v)]=1/4$. Equal priors then give $r_{11}=1/(1+1/4)=0.8$. At 10 the roles reverse.

| Observation | $r_{i1}$ | $r_{i2}$ | Row sum |
| ---: | ---: | ---: | ---: |
| 0 | 0.8 | 0.2 | 1 |
| 10 | 0.2 | 0.8 | 1 |
| Effective count | 1 | 1 | 2 |

The new proportions remain $1/2$ each. The other updates are

$$
\begin{aligned}
\mu_1'&=0.8(0)+0.2(10)=2,&
\mu_2'&=0.2(0)+0.8(10)=8,\\
v_1'&=0.8(0-2)^2+0.2(10-2)^2=16,&
v_2'&=0.2(0-8)^2+0.8(10-8)^2=16.
\end{aligned}
$$

K-means initialised at the same two points would assign each point entirely to its nearest centre and keep the means at 0 and 10. The overlapping Gaussians move both means inward because each observation contributes some weight to both components.

### Expectation Maximization Formal Treatment 形式化推导

> - Shows that the sample mean/variance weighted by the responsibilities are the correct solutions
> - Provides a decomposition that we can reuse for other hidden variable models [p. 76](../AIP304/W11/AIP304_2026_Lecture_11%20KMeans%20EM%20Algorithm.pdf#page=76)

> - Our first step is to assume some arbitrary function which gives us a distribution on z for x
> - For a particular x, it tells us which components are most likely [p. 79](../AIP304/W11/AIP304_2026_Lecture_11%20KMeans%20EM%20Algorithm.pdf#page=79)

> q is not a function of theta, which means that in our optimization, it functions as a constant [p. 80](../AIP304/W11/AIP304_2026_Lecture_11%20KMeans%20EM%20Algorithm.pdf#page=80)

#### A very useful decomposition 似然分解

> - The **KL divergence** is a distance between two probability distributions
> - It tells us how good of an approximation q is for the distribution p we just compared it to
> - The worse the approximation, the greater the KL divergence [p. 81](../AIP304/W11/AIP304_2026_Lecture_11%20KMeans%20EM%20Algorithm.pdf#page=81)

这里的 distance 指分布间的差异。KL 散度通常不对称，不能当作严格的度量距离。

$$
\ln p(x\mid\theta)=\mathrm L(q,\theta)+\operatorname{KL}(q,p),\qquad p=p(z\mid x,\theta).
$$

$$
\begin{aligned}
\mathrm L(q,\theta)&=\mathbb E_q[\ln p_\theta(x,z)-\ln q(z\mid x)],\\
D_{\rm KL}(q\|p_\theta(z\mid x))&=\mathbb E_q[\ln q(z\mid x)-\ln p_\theta(z\mid x)].
\end{aligned}
$$

Add them. The $\ln q$ terms cancel and $\ln p_\theta(x,z)-\ln p_\theta(z\mid x)=\ln p_\theta(x)$. Since KL divergence is nonnegative, $\mathrm L$ is a lower bound. Sum over observations for the full objective.

> - **E**: Choose $q$ to minimize the KL term. Keep $\theta$ fixed.
> - **M**: Choose $\theta$ to maximize the L term. Keep $q$ fixed. [p. 85](../AIP304/W11/AIP304_2026_Lecture_11%20KMeans%20EM%20Algorithm.pdf#page=85)

> - The KL divergence is minimal when q is a perfect approximation to p
> - The result is simply the responsibilities we already worked out [p. 87](../AIP304/W11/AIP304_2026_Lecture_11%20KMeans%20EM%20Algorithm.pdf#page=87)

> However, since we chose theta explicitly to increase L, we know that L increases, and so does the sum of L and the KL divergence [p. 88](../AIP304/W11/AIP304_2026_Lecture_11%20KMeans%20EM%20Algorithm.pdf#page=88)

> - The remainder is just a likelihood weighted by the responsibilities we’ve just computed
> - Note that the sum is now **outside the logarithm**; that means we can work out an optimal solution for the model parameters given the current q [p. 90](../AIP304/W11/AIP304_2026_Lecture_11%20KMeans%20EM%20Algorithm.pdf#page=90)

$$
\ell(\theta^{\rm old})=\mathrm L(q,\theta^{\rm old})
\le\mathrm L(q,\theta^{\rm new})\le\ell(\theta^{\rm new}).
$$

两边对所有观测加总后，用 $\ell$ 表示总对数似然，$\mathrm L$ 表示总下界。E 步重选 $q$ 让界取等，M 步固定 $q$ 提高下界。

#### Weights 混合权重从何而来

> To continue where the weights should sum to one: [p. 92](../AIP304/W11/AIP304_2026_Lecture_11%20KMeans%20EM%20Algorithm.pdf#page=92)

The terms involving the weights are $\sum_i n_i\ln w_i$. Enforce their sum with a Lagrange multiplier.

$$
\mathcal L=\sum_i n_i\ln w_i-\lambda\left(\sum_i w_i-1\right),
\qquad \frac{\partial\mathcal L}{\partial w_i}=\frac{n_i}{w_i}-\lambda=0.
$$

For positive memberships, $w_i=n_i/\lambda$. Summing over components gives $\lambda=n$ and recovers the update above.

#### Convergence 收敛

> - The E step keeps the total length of the bar the same, and the M step increases it
> - In other words, the algorithm can only move uphill in the surface of log likelihood
> - There’s no guarantee that it’ll find the **global optimum**, but we know that it’ll converge [p. 89](../AIP304/W11/AIP304_2026_Lecture_11%20KMeans%20EM%20Algorithm.pdf#page=89)

**Limits of the argument.** Exact EM gives a nondecreasing observed log-likelihood. Different starting points can reach different solutions. In an unconstrained Gaussian mixture a component covariance may collapse around a point and the likelihood can become unbounded. The monotonicity proof alone guarantees neither a finite global optimum nor the best possible parameters.

<a id="quiz-w11-l11"></a>

### Self-check 补充自测 · Effective Membership · 责任度的分母

A Gaussian component receives responsibilities 0.9 and 0.6 for observations 0 and 10. These are the only observations in a two-component mixture. Update this component’s mixing weight, mean and maximum-likelihood variance.

<details><summary>Show answer · 展开答案与中文提示</summary>

The effective count is $n_1=0.9+0.6=1.5$, so $w_1=1.5/2=0.75$. The mean is $(0.9\cdot0+0.6\cdot10)/1.5=4$. Using this new mean gives $v_1=[0.9(0-4)^2+0.6(10-4)^2]/1.5=24$.

每一行责任度之和为 1。单个分量的有效样本数要沿列求和。更新方差时使用新均值，分母是该分量的有效样本数。

</details>

<a id="w12-l12"></a>

## L12 Recurrent Neural Networks, LSTM 循环神经网络与长短期记忆

[Lecture slides](../AIP304/W12/AIP304_2627_Lecture_12_RNN_and_LSTM.pdf) · [逐页译文](../AIP304/W12/L12.md) · [Self-check](#quiz-w12-l12) · [Contents](#contents)

### Sequential Data 序列数据

> - Sequences: consisting of numbers, vectors or symbols
> - Dataset: consisting of **a sequence per instance**, or **a sequence of instances**
> - For a sequence of instances, careful with your test and validation
> - Both can be converted to fit classic machine learning through feature extraction [p. 12](../AIP304/W12/AIP304_2627_Lecture_12_RNN_and_LSTM.pdf#page=12)

> - A single 1D numerical sequence might look like this
> - a stock price over time, traffic to a webserver, atmospheric pressure [p. 4](../AIP304/W12/AIP304_2627_Lecture_12_RNN_and_LSTM.pdf#page=4)

> - Sequential numeric data can also be multidimensional
> - the closing index of the AEX and the FTSE100 over time
> - this data is a sequence of 2D vectors [p. 5](../AIP304/W12/AIP304_2627_Lecture_12_RNN_and_LSTM.pdf#page=5)

> - In fact, we can model language as a sequence in two different ways
> - as a sequence of words, or as a sequence of characters [p. 6](../AIP304/W12/AIP304_2627_Lecture_12_RNN_and_LSTM.pdf#page=6)

> - We can also encounter sequences with multiple categorical features per timestamp
> - for instance, music or tagged language [p. 7](../AIP304/W12/AIP304_2627_Lecture_12_RNN_and_LSTM.pdf#page=7)

#### The Task 一条序列和一个样本的关系

> We can have a normal classification or regression task, but the instances are not represented by feature vectors but by sequences [p. 8](../AIP304/W12/AIP304_2627_Lecture_12_RNN_and_LSTM.pdf#page=8)

> - An entirely different setting is one where the dataset as a whole is a sequence, and the instances are the elements in the sequence
> - In that case, we often want to predict the future values of the sequence based on what we’ve seen in the past [p. 9](../AIP304/W12/AIP304_2627_Lecture_12_RNN_and_LSTM.pdf#page=9)

> - One way is to represent each point by a fixed number of values before it
> - in this case the 3 preceding values [p. 10](../AIP304/W12/AIP304_2627_Lecture_12_RNN_and_LSTM.pdf#page=10)

一封邮件是一个序列样本。若只有一条长为 $T$ 的时间序列，用 $(x_{t-3},x_{t-2},x_{t-1})$ 预测 $x_t$，就能得到 $T-3$ 个完整窗口。

#### Testing 按时间验证

> - to make your test setting a good simulation, keep your data **ordered by time**
> - If you can expect to retrain you model periodically, then you can simulate this in your test split, by retraining after every batch of instances you’ve seen of the test set, and adding them to the training data – this is called **walk forward validation** [p. 11](../AIP304/W12/AIP304_2627_Lecture_12_RNN_and_LSTM.pdf#page=11)

先用训练段预测下一批，揭晓这一批的真实值之后，才能将它加入训练集并重新拟合。

相邻窗口可能共享大部分观测。做时间预测时先定下预测时刻，再检查这个时刻是否已经能知道特征和训练标签。常规随机划分可能把未来信息带回过去。

### Markov Models 马尔可夫模型

> - To estimate probabilities we take the **relative frequencies** of occurrences in the data
> - What we need to do, is break our sequence up into subsequences, estimate their probability and combine the probabilities of the subsequences, to give us the probability of the whole sequence [p. 15](../AIP304/W12/AIP304_2627_Lecture_12_RNN_and_LSTM.pdf#page=15)

#### Chain Rule of Probability 概率链式法则

> - This gives us the chain rule of probability
> - allows us to break a joint distribution on many variables into a **product of conditional distributions**
> - in sequences, we often apply it so that each word becomes conditioned on the words before it [p. 17](../AIP304/W12/AIP304_2627_Lecture_12_RNN_and_LSTM.pdf#page=17)

> If we use the **log probability**, this product becomes a **sum**, and this is helpful, because these probabilities get very small, and we don’t want them underflowing to zero [p. 18](../AIP304/W12/AIP304_2627_Lecture_12_RNN_and_LSTM.pdf#page=18)

$$
P(w_{1:T})=\prod_{t=1}^{T}P(w_t\mid w_{<t}),\qquad
\ln P(w_{1:T})=\sum_{t=1}^{T}\ln P(w_t\mid w_{<t}).
$$

第一个词之前没有历史，第一项是 $P(w_1)$。把乘积化为对数之和，可避免许多小概率相乘导致下溢。

#### Markov Assumption 有限历史

> A simple way to get a basic model is to limit how far back we look in the sentence [p. 19](../AIP304/W12/AIP304_2627_Lecture_12_RNN_and_LSTM.pdf#page=19)

> - take the probability of a word given all the words that precede it, and we assume that it’s equal to the probability of the word conditioned **only on the k words** that precede it
> - The number of words we retain in the conditional is called the **order of the Markov model** [p. 20](../AIP304/W12/AIP304_2627_Lecture_12_RNN_and_LSTM.pdf#page=20)

> - Using the Markov assumption and the chain rule together, we can model a sequence as **limited-memory conditional probabilities**
> - These probabilities can then be estimated from a large dataset of text (called a **corpus**) [p. 21](../AIP304/W12/AIP304_2627_Lecture_12_RNN_and_LSTM.pdf#page=21)

An order-two model for a sequence of at least two tokens gives

$$
P(w_{1:T})\approx P(w_1)P(w_2\mid w_1)
\prod_{t=3}^{T} P(w_t\mid w_{t-2},w_{t-1}).
$$

#### $n$-grams 词组计数

> - These n-word snippets are called n-grams
> - “won a prize” is a **trigram**, and “won a” is a **bigram**
> - The higher the order of your model, the more you can model, but the more data you’ll need, to make sure that you’ve seen all the n-grams you’re interested in often enough [p. 22](../AIP304/W12/AIP304_2627_Lecture_12_RNN_and_LSTM.pdf#page=22)

| Order | Context for a later position | Count used for the numerator |
| ---: | --- | --- |
| 0 | No earlier token | Unigram $w_t$ |
| 1 | $w_{t-1}$ | Bigram $(w_{t-1},w_t)$ |
| 2 | $w_{t-2},w_{t-1}$ | Trigram $(w_{t-2},w_{t-1},w_t)$ |

> - To estimate the probability of “prize” given “won a” we just count how often “won a prize” occurs as a proportion of the times “won a” occurs
> - in other words, how often “won a” is followed by prize [p. 21](../AIP304/W12/AIP304_2627_Lecture_12_RNN_and_LSTM.pdf#page=21)

$$
p(\text{prize}\mid \text{a},\text{won})\approx\frac{\#\text{“won a prize”}}{\#\text{“won a”}}.
$$

第 21 页把最近的词写在条件的最前面。查找语料时仍按原文顺序数 `won a` 和 `won a prize`。

二阶是“看前两个”，三元组是“前两个加当前这个”。链式法则本身总成立，舍弃较早历史时才引入近似。提高阶数能表达更长的依赖，同时使计数更稀疏。

#### Algorithm · 2nd-Order Markov Model Classifier 二阶邮件分类器

> - We’ll start with a sequence-per-instance example: the spam classification task
> - Ultimately, what we want to know is the probability of the class, given the contents of the message [p. 25](../AIP304/W12/AIP304_2627_Lecture_12_RNN_and_LSTM.pdf#page=25)

> - We’ll train a **generative classifier**
> - First, we’ll use Bayes rule to flip around the probabilities
> - The marginal probability p(spam) we can estimate as the proportion of spam emails in our data set
> - For the probability of the message given the class, we’ll use our language model [p. 26](../AIP304/W12/AIP304_2627_Lecture_12_RNN_and_LSTM.pdf#page=26)

> - We then estimate the different conditional probabilities by computing the relative frequencies of bigrams and trigrams, as before
> - but we compute them only over the spam part of our data [p. 27](../AIP304/W12/AIP304_2627_Lecture_12_RNN_and_LSTM.pdf#page=27)

> - **training:**
> - for each class $c$:
> - for $n$ in 1, 2, 3:
> - count $n$-grams in all text belonging to class $c$ [p. 28](../AIP304/W12/AIP304_2627_Lecture_12_RNN_and_LSTM.pdf#page=28)

> - **classification:**
> - given text $w_1,\ldots,w_m$
> - $p(c\mid w_1,\ldots,w_m)\propto p(w_1,\ldots,w_m\mid c)p(c)$ [p. 28](../AIP304/W12/AIP304_2627_Lecture_12_RNN_and_LSTM.pdf#page=28)

**计算提示** · 用 [Bayes' rule](#w10-l10) 比较同一封邮件在不同类别下的得分。下面用 $T$ 表示邮件长度，假设至少有两个词。

$$
\begin{aligned}
s_c&=\ln P(c)+\ln P(w_1\mid c)+\ln P(w_2\mid w_1,c)\\
&\quad+\sum_{t=3}^{T}\ln P(w_t\mid w_{t-2},w_{t-1},c).
\end{aligned}
$$

选择 $s_c$ 最大的类别。要求后验概率时，对各类 $s_c$ 取指数再归一化。减去最大的 $s_c$ 再取指数可避免数值下溢。

> - **0-order Markov model: Naive Bayes**
> - For spam classification higher orders don’t improve performance. For other tasks they do.
> - **Short documents are vastly more likely than long ones**
> - Doesn’t matter for classification. In other settings, conditioning on length may be necessary.
> - **Laplace smoothing**
> - Same as before: adapt the estimator by adding pseudo-observations [p. 30](../AIP304/W12/AIP304_2627_Lecture_12_RNN_and_LSTM.pdf#page=30)

$$
p(\text{prize}\mid\text{a},\text{won})\approx\frac{1+\#\text{“won a prize”}}{\lvert V\rvert+\#\text{“won a”}}.
$$

**Count example 补充例题.** In a class-specific corpus there are ten eligible instances of `won a`, and three are followed by `prize`. The unsmoothed estimate is $3/10$. With a vocabulary of 100 possible next tokens, add-one smoothing gives $(3+1)/(10+100)=4/110$.

### Sequences in Deep Learning 深度学习中的序列

> - Main characteristics: Sequence models operate on inputs of **different lengths**
> - Input: raw sequence data
> - Layers: sequence-to-sequence layers
> - CNNs (Week 6), RNNs (this week), Self-Attention (next week)
> - sequence (next token prediction, translation)
> - single vector (classification, regression) [p. 31](../AIP304/W12/AIP304_2627_Lecture_12_RNN_and_LSTM.pdf#page=31)

#### Batching Sequences 与 Embedding Vectors 序列分批与嵌入

> - However, **within a batch** it’s usually required that all sequences have the same length
> - One way to deal with this, is to group sequences similar length together (by sorting) and then pad the shorter sequences with **zero vectors**, so that all sequences are the same length [p. 34](../AIP304/W12/AIP304_2627_Lecture_12_RNN_and_LSTM.pdf#page=34)

> - Basic format: sequences of vectors
> - Represent symbols with:
> - **one-hot vectors**, for small vocabulary
> - **embedding vectors**, for large vocabulary
> - Embedding vectors can also be pre-trained [p. 43](../AIP304/W12/AIP304_2627_Lecture_12_RNN_and_LSTM.pdf#page=43)

> - The idea here is that you assign each input symbol in your vocabulary a vector of random values, and then translate a symbolic input sequence into a sequence of vectors by mapping the input symbols to their corresponding embedding vectors
> - The dimensionality of the embedding vectors is a **hyperparameter**, but it’s usually set between 64 and 1024 [p. 35](../AIP304/W12/AIP304_2627_Lecture_12_RNN_and_LSTM.pdf#page=35)

> - The fundamental trick of embedding vectors is that we treat these vectors as **parameters of the model**
> - We feed this input sequence to the model, compute the loss, backpropagate, and we get gradients on all parameters of the model, including these embedding vectors [p. 36](../AIP304/W12/AIP304_2627_Lecture_12_RNN_and_LSTM.pdf#page=36)

With vocabulary size $V$ and embedding dimension $d$, store a matrix $E\in\mathbb R^{V\times d}$. A one-hot vector $e_j$ selects the row $e_j^\top E=E_{j,:}$. A lookup gives the same vector without constructing the long sparse input.

相同词元反复出现时，梯度累加到嵌入矩阵的同一行。填充用的位置应在需要时从损失或池化统计中排除。

> - Use large amount of **unlabeled text** to train word embeddings quickly and efficiently
> - Use pretrained embeddings in more expensive models
> - options: Word2Vec, GloVe [p. 38](../AIP304/W12/AIP304_2627_Lecture_12_RNN_and_LSTM.pdf#page=38)

#### Word2Vec (Skipgram Version) 由中心词预测上下文

> - We slide a window of, say, five words, along the text, and match every word to the words that appear in its context
> - The task is to predict, for a given input word, **the distribution on the words appearing in the context** [p. 39](../AIP304/W12/AIP304_2627_Lecture_12_RNN_and_LSTM.pdf#page=39)

> - We then feed these to a single-layer neural network with one output for every word in our vocabulary and with a **softmax output**
> - If we have 100 000 words in our vocabulary, then we can think of this as a one-layer classification network with 100 000 classes, and the embedding as input features [p. 40](../AIP304/W12/AIP304_2627_Lecture_12_RNN_and_LSTM.pdf#page=40)

> We train both the embedding and the weight of the network in concert [p. 41](../AIP304/W12/AIP304_2627_Lecture_12_RNN_and_LSTM.pdf#page=41)

按第 39 页表格，窗口 `shall i compare thee to` 中，输入 `compare` 的四个目标分别是 `shall`、`i`、`thee`、`to`。图中输入嵌入为 300 维，输出有 100,000 个类别。

> - For instance, it seems like there is a direction in the resulting embedding space, that, if we move along this direction, pushes male words towards their female counterparts
> - What’s more, if we subtract the embedding of the word woman from the embedding of the word man, we find roughly this direction [p. 42](../AIP304/W12/AIP304_2627_Lecture_12_RNN_and_LSTM.pdf#page=42)

$$
v_{\rm king}+(v_{\rm woman}-v_{\rm man})\approx v_{\rm queen}.
$$

**图文核对** · 第 42 页末句按英文语序是 $v_{\rm man}-v_{\rm woman}$，和下方箭头、公式的方向相反。上式按图抄录。

从 man 移向 woman，需要做“终点减起点”。用同一方向平移 king 的向量，就能理解图里类比的方向。单个坐标未必能单独解释为某种语义。

### Sequence-to-sequence Layers 序列层

> - Input: length t sequence of vectors
> - Output: length t sequence of vectors
> - dimension may be different, but t is the same
> - Defining property: the same layer (**same weights**) can be applied to sequences of different lengths [p. 44](../AIP304/W12/AIP304_2627_Lecture_12_RNN_and_LSTM.pdf#page=44)

#### Fully Connected vs Repeated MLP 连接数与参数量

> - Imagine that we need a layer that consumes a sequence of five vectors with four elements each and produces another sequence of five vectors with four elements each
> - A fully connected layer would simply connect every input with every output, giving us 400 connections with a weight each, and this is not a sequence-to-sequence layer [p. 45](../AIP304/W12/AIP304_2627_Lecture_12_RNN_and_LSTM.pdf#page=45)

> - The version on the right also uses an MLP, but only applies it to each vector in isolation: this gives us 4 x 4 = 16 connections per vector and 80 in total
> - These eighty connection share only **16 unique weights**, which are repeated at each step [p. 46](../AIP304/W12/AIP304_2627_Lecture_12_RNN_and_LSTM.pdf#page=46)

全连接层有 $20\times20=400$ 个权重。逐位置重复的 MLP 共用 $4\times4=16$ 个权重，5 个位置一共有 $5\times16=80$ 次连接。长度变成 6 时，连接数变为 96，权重数仍为 16。这里不计偏置。

#### 1D Convolution 与 Causal Sequence-to-sequence 因果约束

> - Note that the number of (distinct) weights depends only on the **size of the kernel** and the number of input and output channels
> - All we need to do to fit our definition of a sequence to sequence layer is to add a little padding so that the input and output have the same length [p. 47](../AIP304/W12/AIP304_2627_Lecture_12_RNN_and_LSTM.pdf#page=47)

> - It's important to wire up your sequence-to-sequence layer so that each output node only has connections to the corresponding input node and to ones before it
> - This is called **causal sequence-to-sequence layer**, and pictured here is a causal convolution [p. 48](../AIP304/W12/AIP304_2627_Lecture_12_RNN_and_LSTM.pdf#page=48)

| Layer | Information used at position $t$ | Weight sharing |
| --- | --- | --- |
| Position-wise MLP | The vector at $t$ | Same transformation at every position |
| 1D convolution | A local window | Same kernel at every valid position |
| Causal convolution | Current and earlier inputs in the window | Same kernel with future positions excluded |
| Recurrent layer | Current input and previous state | Same state transition at each step |

#### Model Configurations 输入与输出

> - **sequence-to-sequence** · POS tagging, machine translation, robot control, generation
> - **sequence-to-label** · classification, regression
> - **label-to-sequence** · generative models [p. 49](../AIP304/W12/AIP304_2627_Lecture_12_RNN_and_LSTM.pdf#page=49)

> Part-of-speech tagging: tag each word in a sentence with its grammatical category [p. 51](../AIP304/W12/AIP304_2627_Lecture_12_RNN_and_LSTM.pdf#page=51)

> For a sequence labeling task, like the email spam classification, we’ll need to construct a model that consumes sequences of variable lengths, but at some stages reduces them down to a single label [p. 55](../AIP304/W12/AIP304_2627_Lecture_12_RNN_and_LSTM.pdf#page=55)

> - Another approach is to simply take one of the vectors in the output sequence, use that as the output vector and ignore the rest
> - If you have causal s2s layers, it’s important that you use the **last vector**, since that’s the only one that gets to see the whole input sequence [p. 56](../AIP304/W12/AIP304_2627_Lecture_12_RNN_and_LSTM.pdf#page=56)

> The simplest way to achieve this, is just to take your input vector and to repeat it into a sequence of the same vector over and over again [p. 58](../AIP304/W12/AIP304_2627_Lecture_12_RNN_and_LSTM.pdf#page=58)

第 55 页用全局求和、平均或最大池化得到单个输出。第 56 页改选一个 **global unit**。因果模型使用最后一个有效位置，因为该位置能利用前文全部输入。

#### Autoregressive Modeling 自回归建模

> - We feed some sequence, and to set the target as the same sequence, **shifted one token to the left**, then feed the input through several **causal layers**, so that the network can only look backward in the sequence, and we produce a probability distribution on the output characters
> - This effectively trains the model to predict the next character in the sequence in parallel [p. 52](../AIP304/W12/AIP304_2627_Lecture_12_RNN_and_LSTM.pdf#page=52)

> Each of these outputs gives us the probability of the next character in the sequence, given the preceding characters [p. 53](../AIP304/W12/AIP304_2627_Lecture_12_RNN_and_LSTM.pdf#page=53)

> After training, we feed the model the whole seed each time and look only at its **last output** to give us a probability distribution on what the next token will be [p. 54](../AIP304/W12/AIP304_2627_Lecture_12_RNN_and_LSTM.pdf#page=54)

训练时，位置 $t$ 的预测目标是 $t+1$ 的词元。生成时，采样得到的词元会成为下一轮输入的一部分。

### Recurrent Neural Network 循环神经网络

> - One of the most popular neural networks for sequences is the recurrent neural network (RNN)
> - This is a generic name for any neural network with **cycles** in it [p. 59](../AIP304/W12/AIP304_2627_Lecture_12_RNN_and_LSTM.pdf#page=59)

> - We then feed the second input in the sequence, $x_2$
> - We now receive the previous hidden layer, $h_1$, concatenate it to the input, and multiply it by $W$, to produce the second hidden layer $h_2$
> - This is multiplied by $V$ to produce the second output [p. 63](../AIP304/W12/AIP304_2627_Lecture_12_RNN_and_LSTM.pdf#page=63)

> - Sequence-to-sequence layer
> - **fixed set of weights**, variable input length
> - Requires sequential processing along the sequence
> - **No Markov assumption**: potentially infinite memory
> - Unfortunately, in practice: quite limited memory [p. 68](../AIP304/W12/AIP304_2627_Lecture_12_RNN_and_LSTM.pdf#page=68)

**读图** · 第 63 页用一个 $W$ 处理拼接输入，用 $V$ 生成输出。把 $W$ 按输入和上一隐藏状态拆成 $W_x,W_h$，显式写出偏置和隐藏层激活函数。

$$
a_t=W_xx_t+W_hh_{t-1}+b,\qquad
h_t=\phi(a_t),\qquad y_t=Vh_t+c.
$$

For input dimension $d$, state size $m$ and output dimension $r$, the three matrices have shapes $m\times d$, $m\times m$ and $r\times m$. The same matrices are reused for all $T$ steps. In the lecture $h_0$ starts at zero.

#### Unrolling 与 Backpropagation Through Time 展开和随时间反向传播

> - Provide an input sequence x and a target sequence t
> - Backpropagation Through Time (BPTT) [p. 65](../AIP304/W12/AIP304_2627_Lecture_12_RNN_and_LSTM.pdf#page=65)

> - Every step in the sequence is applied to a copy of the network, and the recurrent connection flows from the previous copy to the next
> - Now the whole network is just one big, complicated feedforward net, that is, a network **without cycles**
> - Note that we have a lot of **shared weights**
> - The hidden layer is initialized to the zero vector [p. 66](../AIP304/W12/AIP304_2627_Lecture_12_RNN_and_LSTM.pdf#page=66)

> We can compare the output sequence provided by the input and the target sequence, and backpropagate the error [p. 67](../AIP304/W12/AIP304_2627_Lecture_12_RNN_and_LSTM.pdf#page=67)

![A later output contributes gradients to earlier positions through the unrolled recurrent connections](../AIP304/W12/image/L12/zh-p67.jpg)

**补充推导** · 展开后可应用 [L5](#w5-l5) 的链式法则。每个时间步上的 $W_h$ 都代表同一组参数。

Let $g_t$ be the local contribution of the output loss at time $t$ to the gradient with respect to $h_t$. Let $\delta_t=\partial L/\partial a_t$ be the full gradient at the pre-activation. With $\delta_{T+1}=0$,

$$
\delta_t=(g_t+W_h^\top\delta_{t+1})\odot\phi'(a_t),\qquad
\nabla_{W_h} L=\sum_{t=1}^{T}\delta_t h_{t-1}^\top.
$$

The first equation adds direct and future contributions. The second adds contributions from every appearance of the same weight matrix. If losses are averaged, account for that scaling in $g_t$.

#### A Scalar BPTT Calculation 补充例题

Let $h_t=x_t+ah_{t-1}$ with $h_0=0$, $a=0.5$, inputs $(2,0,0)$ and loss $L=h_3^2/2$. The activation is the identity. Only the last step has a direct loss.

| Time $t$ | $h_{t-1}$ | $h_t$ | $\partial L/\partial h_t$ | Contribution to $\partial L/\partial a$ |
| ---: | ---: | ---: | ---: | ---: |
| 3 | 1 | 0.5 | 0.5 | $0.5(1)=0.5$ |
| 2 | 2 | 1 | $0.5(0.5)=0.25$ | $0.25(2)=0.5$ |
| 1 | 0 | 2 | $0.5(0.25)=0.125$ | 0 |

The total derivative is **1**. Substitution gives a separate check, $h_3=2a^2$, $L=2a^4$ and $dL/da=8a^3=1$ at $a=0.5$.

只从最后一条连接求导会得到 0.5，漏掉了第二步对同一个参数的贡献。反向时沿时间把状态梯度传回去，再沿所有使用该参数的位置加总。

### The Problem of Long-term Dependence 长期依赖

> - Basic RNNs work pretty well, but they do not learn to remember information for very long
> - Technically they can, but the gradient vanished too quickly over the timesteps
> - In order to remember things long term you need to forget many other things [p. 69](../AIP304/W12/AIP304_2627_Lecture_12_RNN_and_LSTM.pdf#page=69)

> One of the reasons that neural networks don't remember too well is that the weights between an input long ago and the current output get a gradient that has to travel through a lot of layers in our network [p. 70](../AIP304/W12/AIP304_2627_Lecture_12_RNN_and_LSTM.pdf#page=70)

#### LSTM (1997) 长短期记忆

> - Long short-term memory
> - **Selective forgetting and remembering**, controlled by learnable “gates” [p. 71](../AIP304/W12/AIP304_2627_Lecture_12_RNN_and_LSTM.pdf#page=71)

> - The basic operation of the LSTM is called a cell (the orange square)
> - Between cells, there are **two recurrent connections**, y, the current output, and C the cell state [p. 73](../AIP304/W12/AIP304_2627_Lecture_12_RNN_and_LSTM.pdf#page=73)

> - The first is the **“conveyor belt”**: it passes the previous cell state to the next cell
> - Along the way, the current input can be used to manipulate it [p. 75](../AIP304/W12/AIP304_2627_Lecture_12_RNN_and_LSTM.pdf#page=75)

**Forget gate** · 旧状态保留多少

> - This is called the forget gate
> - It looks at the current input, concatenated with the previous output, and applies an **element-wise scaling** to the current value in the conveyor belt
> - Outputting all 1s will keep the current value on the belt what it is [p. 76](../AIP304/W12/AIP304_2627_Lecture_12_RNN_and_LSTM.pdf#page=76)

**The Gating Mechanism** · 新内容写入多少

> The new value (that may replace the old value) goes through what is called the gating mechanism [p. 77](../AIP304/W12/AIP304_2627_Lecture_12_RNN_and_LSTM.pdf#page=77)

> - The sigmoid acts as a **selection or attention vector**
> - For elements of the input that are important, it outputs 1, retaining all the input in the addition vector
> - For elements of the input that are not important, it outputs 0, so that they are zeroed out
> - The sigmoid and tanh vectors are **element-wise multiplied** [p. 79](../AIP304/W12/AIP304_2627_Lecture_12_RNN_and_LSTM.pdf#page=79)

**Current output** · 当前读出多少

> - We take the current value of the conveyor belt, tanh it to rescale, and element-wise multiply it by another sigmoid activated layer
> - This layer is sent out as the current output, and sent to the next cell along the second recurrent connection [p. 80](../AIP304/W12/AIP304_2627_Lecture_12_RNN_and_LSTM.pdf#page=80)

**按第 74–80 页的图写成公式** · 以下补出偏置，$\odot$ 表示逐元素相乘。图中 $y_t$ 是当前输出，$C_t$ 是记忆状态。

Let $u_t$ concatenate $y_{t-1}$ and $x_t$. The cell computes

$$
\begin{aligned}
f_t&=\sigma(W_fu_t+b_f),&i_t&=\sigma(W_iu_t+b_i),\\
\widetilde C_t&=\tanh(W_Cu_t+b_C),&o_t&=\sigma(W_ou_t+b_o),\\
C_t&=f_t\odot C_{t-1}+i_t\odot\widetilde C_t,&
y_t&=o_t\odot\tanh(C_t).
\end{aligned}
$$

| Quantity | Role |
| --- | --- |
| Forget gate $f_t$ | Retains selected components of the previous memory. |
| Input gate $i_t$ | Controls how much candidate information is written. |
| Candidate $\widetilde C_t$ | Suggests signed content to add. |
| Output gate $o_t$ | Controls how much of the transformed state is exposed now. |

**One coordinate 补充例题.** If $C_{t-1}=2$, $f_t=0.75$, $i_t=0.4$, $\widetilde C_t=-0.5$ and $o_t=0.8$, then $C_t=1.5-0.2=1.3$ and $y_t=0.8\tanh(1.3)\approx0.689$.

#### Multiple Gradient Paths 多条梯度路径

> - However, there are also paths for the gradient, in green, that travel over the conveyor belt and only encounter linear operations: this means that these gradients are perfectly preserved as they travel back through time, and can be used to pick up on long range dependencies
> - The conveyor belt functions as a **long term memory** preserving good gradients, and the rest of the functions as a **short term memory**, making nonlinear projections of the input and using them to manipulate the output and the contents of the conveyor belt [p. 81](../AIP304/W12/AIP304_2627_Lecture_12_RNN_and_LSTM.pdf#page=81)

![The direct state path and the longer nonlinear routes through the LSTM cell](../AIP304/W12/image/L12/zh-p81.jpg)

**条件说明** · 第 81 页的绿色路径绕过了反复的非线性激活。若只沿直接通路反传，仍要乘上每一步的遗忘门。

On the direct state path the multiplier over $k$ steps is the elementwise product of forget gates. Ten consecutive values of 0.9 give $0.9^{10}\approx0.349$. Other paths through the gates also contribute to the full derivative.

遗忘门接近 1 时，旧状态沿直接通路容易保留下来。输出门接近 0 时，当下可以几乎不输出，记忆内部仍可能保有信息。不能把“暂时不读出”当成“已经忘掉”。

### LSTM Language Model 语言模型

> - We’ll train a language model autoregressively, as we did with the markov model, but this time we’ll train it at character level
> - We cut a corpus of text into large chunks of character sequences, and we feed these to our model, teaching it to predict the **next character** at each position in the sequence [p. 83](../AIP304/W12/AIP304_2627_Lecture_12_RNN_and_LSTM.pdf#page=83)

> After training, we start with a small seed of characters, and we sample sequentially [p. 84](../AIP304/W12/AIP304_2627_Lecture_12_RNN_and_LSTM.pdf#page=84)

#### Generative Sequence Model 生成序列

> We sample a single vector from a standard normal distribution and feed it to a sequence-to-sequence network [p. 87](../AIP304/W12/AIP304_2627_Lecture_12_RNN_and_LSTM.pdf#page=87)

> - We can feed the latent vector to the network as the **initial hidden state**
> - We can then set the input sequence to zero [p. 88](../AIP304/W12/AIP304_2627_Lecture_12_RNN_and_LSTM.pdf#page=88)

> For an auto**encoder**, we can simply use a sequence-to-label network as our encoder, and interpret the last vector of the output as the latent vector representing the whole input [p. 89](../AIP304/W12/AIP304_2627_Lecture_12_RNN_and_LSTM.pdf#page=89)

#### Teacher Forcing 教师强制

> - Since we’d left the input sequence blank, we can feed the decoder a **character-shifted version** of the input as well as the latent vector
> - This way, we are training a decoder that gets **global information** from the latent vector, and generates the finer details by autoregressive sampling [p. 90](../AIP304/W12/AIP304_2627_Lecture_12_RNN_and_LSTM.pdf#page=90)

第 90 页用 `hello` 展示错位输入。下表的 `<start>` 对应图中开头的空位。训练时给出上一步的真实字符。

| Step | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- |
| Decoder input | `<start>` | h | e | l | l |
| Target | h | e | l | l | o |

At generation time, sample or select a token from the model's predicted distribution and feed it back. A mistake can change every later prefix. Training can expose the entire shifted input in advance, although the recurrent state transitions still run sequentially.

> - To gather data, Google set up a website, challenged users to quickly draw a sketch of something using their mouse, and the drawing was captured as a **sequence of points** in the plane
> - Researchers then trained a variational sequence-to-sequence autoencoder with **teacher forcing** and a mixture density output at each step of the sequence [p. 92](../AIP304/W12/AIP304_2627_Lecture_12_RNN_and_LSTM.pdf#page=92)

<a id="quiz-w12-l12"></a>

### Self-check 补充自测 · Hidden Memory · 关闭输出门

Use idealised gate values. Let $C_{t-1}=2$, $f_t=1$, $i_t=0$ and $o_t=0$. At the following step keep $f_{t+1}=1$ and $i_{t+1}=0$ but set $o_{t+1}=1$. What are the cell states and exposed outputs?

<details><summary>Show answer · 展开答案与中文提示</summary>

At time $t$, $C_t=2$ and $y_t=0$. The memory survives. At time $t+1$, $C_{t+1}=2$ and $y_{t+1}=\tanh(2)\approx0.964$. The two outputs differ although the stored value is unchanged.

把状态更新和输出读出分成两行。输出门关闭只限制当前读出，遗忘门和输入门才控制这一步怎样改写记忆。

</details>

<a id="w13-l13"></a>

## L13 Attention and Transformer 注意力与 Transformer

[Lecture slides](../AIP304/W13/AIP304_2627_Lecture_13.pdf) · [逐页译文](../AIP304/W13/L13.md) · [Self-check](#quiz-w13-l13) · [Contents](#contents)

### Self-Attention 自注意力

> - RNNs have the benefit that they can look far back into the sequence, but they require sequential processing, making them slow
> - For convolution, we can compute each output vector in parallel, but the downside is that they are limited in how far back they can look into the sequence [p. 5](../AIP304/W13/AIP304_2627_Lecture_13.pdf#page=5)

> Self-attention is another sequence-to-sequence layer, and one which provides us with the best of both worlds: **parallel processing** and a potentially infinite memory [p. 6](../AIP304/W13/AIP304_2627_Lecture_13.pdf#page=6)

> - perfect long-term memory
> - but, a only over a **fixed context length**
> - Fundamentally a set-to-set layer, no access to the sequential structure of the input [p. 26](../AIP304/W13/AIP304_2627_Lecture_13.pdf#page=26)

第 6 页的 “potentially infinite memory” 指的是可直接访问输入中的远处位置。第 26 页进一步限定了上下文长度。超出窗口的内容无法直接参与这一次注意力计算。

#### Simple Self-Attention 简单自注意力

> The operation that does this is very simple: every output is a **weighted sum over the inputs** We multiply each input by a weight and then sum them all up. [p. 7](../AIP304/W13/AIP304_2627_Lecture_13.pdf#page=7)

> Similar to previous network, but the fundamental trick of self-attention, is that the weights in this sum are not parameters: they are **derived from the inputs** [p. 8](../AIP304/W13/AIP304_2627_Lecture_13.pdf#page=8)

> - The more similar the two vectors are, the higher the weight
> - We express this similarity with the **dot product** between the two vectors
> - To ensure that the weights are positive and sum to 1, we pass them through a **softmax** operation [p. 9](../AIP304/W13/AIP304_2627_Lecture_13.pdf#page=9)

$$
w'_{ij}=x_i^\top x_j,\qquad w_{ij}=\frac{\exp w'_{ij}}{\sum_k\exp w'_{ik}},\qquad y_i=\sum_j w_{ij}x_j.
$$

> - **Simple self-attention has no parameters.**
> - Whatever parameterized mechanism generates $x_i$ (like an embedding layer) drives the self attention.
> - There is a linear operation between $X$ and $Y$. [p. 14](../AIP304/W13/AIP304_2627_Lecture_13.pdf#page=14)

固定权重时，加权求和对输入是线性的。完整运算还要从输入计算权重，所以整体是非线性的。没有可学习参数这一点只适用于这里的 simple self-attention。

#### Self-Attention Computation Vectorized 第 11–13 页的矩阵方向

> If we then do the same for the other output vectors, and concatenate all the w’s into a matrix $W$ as its rows, we see that the multiplication $W X^\top$ computes a matrix $Y^\top$ with all output vectors $y_i$ as its rows [p. 11](../AIP304/W13/AIP304_2627_Lecture_13.pdf#page=11)

> - That is, $X^\top X=W'$
> - Finally, apply a softmax, by going over all the weights that correspond to a single output
> - Therefore, we need to apply a **row-wise softmax**: ensure that all the rows sum to 1 [p. 13](../AIP304/W13/AIP304_2627_Lecture_13.pdf#page=13)

$$
W'=X^\top X,\qquad W=\operatorname{softmax}_{\rm row}(W'),\qquad Y^\top=WX^\top.
$$

![Vectorisation of the simple attention layer using the column convention in the lecture](../AIP304/W13/image/L13/zh-p13.jpg)

**记号对照** · 下表左列用 $X_c$ 标记课件的 $X$，右列令 $X=X_c^\top$。$S$ 和 $A$ 分别对应课件的 $W'$ 和 $W$。

| Step | Columns as in the slides | Tokens in rows |
| --- | --- | --- |
| Input shape | $X_c\in\mathbb R^{d\times T}$ | $X\in\mathbb R^{T\times d}$ |
| Pairwise scores | $S=X_c^\top X_c$ | $S=XX^\top$ |
| Normalised weights | $A=\operatorname{softmax}_{\rm row}(S)$ | Same $T\times T$ matrix |
| Output | $Y_c^\top=AX_c^\top$ | $Y=AX$ |

看矩阵时先找查询位置 $i$。同一个查询对所有候选键的权重加起来必须等于 1。若题目有 5 个词元、每个 64 维，词元之间的得分矩阵就是 $5\times5$。

#### Two Tokens by Hand 补充例题

Place $x_1=(1,0)$ and $x_2=(1,2)$ in rows. With no scaling or projections,

$$
X=\begin{bmatrix}1&0\\1&2\end{bmatrix},\quad
S=XX^\top=\begin{bmatrix}1&1\\1&5\end{bmatrix},\quad
A=\begin{bmatrix}
1/2&1/2\\
1/(1+e^4)&e^4/(1+e^4)
\end{bmatrix}.
$$

The first output is $(1,1)$. The second is $(1,2e^4/(1+e^4))\approx(1,1.964)$. The raw similarity matrix is symmetric here. The row-normalised attention matrix generally loses that symmetry because each row has its own denominator.

#### A simple example 餐厅评价

> `this restaurant was not too terrible` [p. 17](../AIP304/W13/AIP304_2627_Lecture_13.pdf#page=17)

> If the embedding vectors of not and terrible have a **high dot product** together, the weight of the input vector for not becomes high, allowing it to influence the meaning of the word terrible in the output sequence [p. 17](../AIP304/W13/AIP304_2627_Lecture_13.pdf#page=17)

把 `terrible` 当作当前位置，若它与 `not` 的点积很大，后者就能通过较大的注意力权重影响前者的表示。

### Standard Self-Attention 标准自注意力

> 1. Scaled dot product
> 2. Key, value and query transformations
> 3. Multi-head attention [p. 18](../AIP304/W13/AIP304_2627_Lecture_13.pdf#page=18)

#### Scaled Self-Attention 缩放点积

> - We use the dot product scaled by the **square root of the input dimension**
> - This ensures that the input and output of the self attention operation have similar magnitude [p. 19](../AIP304/W13/AIP304_2627_Lecture_13.pdf#page=19)

$$
w'_{ij}=\frac{x_i^\top x_j}{\sqrt{k}}.
$$

第 19 页用每一维都等于 $c$ 的向量解释尺度，长度为 $\sqrt{kc^2}=\lvert c\rvert\sqrt k$。加入投影后，点积的维度用 $d_k$ 记。

**补充推导** · 若各坐标乘积 $q_\ell k_\ell$ 独立、均值为 0 且方差为 1，求和后方差为 $d_k$，再除以 $\sqrt{d_k}$ 后方差回到 1，有助于避免 softmax 过早饱和。

#### Keys, Queries and Values 键、查询和值

> - In each self attention computation, every input vector occurs in three distinct roles:
> - **the value**: the vector that is used in the weighted sum that provides the output
> - **the query**: the input vector that corresponds to the current output, matched against every other input vector
> - **the key**: the input vector that the query is matched against to determine the weight [p. 20](../AIP304/W13/AIP304_2627_Lecture_13.pdf#page=20)

> In a dictionary, all the operations are discrete: a query only matches a single key, and returns only the value corresponding to that key [p. 21](../AIP304/W13/AIP304_2627_Lecture_13.pdf#page=21)

> - Attention is a **soft dictionary**
> - key, query and value are vectors
> - every key matches the query to some extent as determined by their dot-product
> - a mixture of all values is returned with softmax-normalized dot products as mixture weights [p. 22](../AIP304/W13/AIP304_2627_Lecture_13.pdf#page=22)

> **Self-attention** · Attention with keys, queries and values from the same set. [p. 22](../AIP304/W13/AIP304_2627_Lecture_13.pdf#page=22)

#### Key, Query and Value Transformation 可学习的线性变换

> Here is how that is done in practice: we multiply each input vector by **three different k-by-k parameter matrices**, which gives us a different vector to act as key, query and value [p. 23](../AIP304/W13/AIP304_2627_Lecture_13.pdf#page=23)

$$
k_i=Kx_i+b_k,\qquad q_i=Qx_i+b_q,\qquad v_i=Vx_i+b_v.
$$

Page 23 uses the capital letters for **projection matrices** acting on individual column vectors. In the row notation below, $W_Q,W_K,W_V$ are learned matrices and $Q,K,V$ are the projected representations. Bias terms are omitted for clarity.

$$
Q=XW_Q,\qquad K=XW_K,\qquad V=XW_V,
$$

下表和后续计算采用行向量约定，$M$ 是加到得分上的掩码，没有掩码时设为零。

| Role | Question | Shape with $T$ input rows |
| --- | --- | --- |
| Query $Q$ | What does this position seek? | $T\times d_k$ |
| Key $K$ | What can each position match? | $T\times d_k$ |
| Value $V$ | What content should the position contribute? | $T\times d_v$ |

$$
A=\operatorname{softmax}_{\rm row}\left(\frac{QK^\top}{\sqrt{d_k}}+M\right),
\qquad O=AV\in\mathbb R^{T\times d_v}.
$$

缩放的是查询和键的点积，分母用单个头的键维度。值向量的维度决定输出宽度，序列长度决定每个查询能比较多少个位置。

#### Multi-head Self-Attention 多头注意力

> - The idea is just that we apply multiple smaller copies of the self-attention **in parallel**, each with their own key/query/value projections, so that each can behave differently
> - The idea behind multi-head self-attention is that multiple relations are best captured by different self-attention operations [p. 24](../AIP304/W13/AIP304_2627_Lecture_13.pdf#page=24)

> - To achieve this, the data is projected down to separate keys, queries and values of dimensionality of **k/h**, where k is the original input dimension and h is the number of heads being computed in parallel
> - Each of these smaller inputs is fed to a separate self-attention and the results are **concatenated** [p. 25](../AIP304/W13/AIP304_2627_Lecture_13.pdf#page=25)

$$
\operatorname{MHA}(X)=\operatorname{Concat}(O_1,\ldots,O_h)W_O.
$$

**Dimension check.** For the 1024-dimensional, 16-head example on p. 51, an equal split gives $d_k=d_v=64$ and a scale divisor of 8. With 512 tokens each head has $512\times512$ scores. Concatenating sixteen $512\times64$ results restores $512\times1024$.

在第 24 页的餐厅评价里，`not` 表示否定，`too` 影响程度，`restaurant` 是被描述的对象。不同的头可以分别学习这些关系，训练时没有指定每个头的语言学职责。

### Transformer Block 模块内部

> - Here are the three main ones
> - Feed-forward layer
> - Layer normalization
> - Residual connections [p. 29](../AIP304/W13/AIP304_2627_Lecture_13.pdf#page=29)

#### Feed Forward 前馈层

> - The idea is that they apply the same feedforward network to each input vector **individually**
> - This doesn’t allow information to propagate between the different positions in the sequence, but it allows some nonlinear processing of the individual tokens
> - The first projects up to a hidden size of **4k**, where k is the input size
> - This is followed by a **ReLU** nonlinearity, after which we project down again to k, with no nonlinearity [p. 30](../AIP304/W13/AIP304_2627_Lecture_13.pdf#page=30)

#### Layer Normalization 层归一化

> - We just compute their mean, and standard deviation, and then subtract the mean and divide by the standard deviation
> - Since this computation is entirely differentiable, we can make it part of the neural network, and backpropagate through it [p. 32](../AIP304/W13/AIP304_2627_Lecture_13.pdf#page=32)

> - For instance, if we normalize a tensor of intermediate values so that along the batch dimension, each value is a mean-centered with variance 1, we call that **batch normalization**
> - In layer normalization, as it is used in transformers, we apply the normalization **internally to each vector** [p. 33](../AIP304/W13/AIP304_2627_Lecture_13.pdf#page=33)

> Finally, we can optionally multiply element-wise $y_3$ by a vector of weights $w$ and a vector of biases $b$ [p. 34](../AIP304/W13/AIP304_2627_Lecture_13.pdf#page=34)

**手算** · 课件的可学习参数为 $w,b$。实际计算时可在方差中加很小的 $\epsilon$ 以避免除以零。

For one token $x\in\mathbb R^d$,

$$
\mu=\frac1d\sum_jx_j,\qquad
v=\frac1d\sum_j(x_j-\mu)^2,\qquad
y_j=w_j\frac{x_j-\mu}{\sqrt{v+\epsilon}}+b_j.
$$

For $x=(1,3,5)$ the mean is 3 and $v=8/3$. Ignoring $\epsilon$ and setting $w_j=1,b_j=0$ gives $(-\sqrt{3/2},0,\sqrt{3/2})$. Other tokens do not enter this calculation. Learned scales and offsets can change the final mean and variance.

#### Residual Connections 残差连接

> - We take the input of the block and add it to the output (sometimes multiplied by a single scalar parameter)
> - This does require that the input of the block has the **same dimensions** as the output, but it's usually possible to design your network in these kinds of blocks
> - This is called a residual connection [p. 35](../AIP304/W13/AIP304_2627_Lecture_13.pdf#page=35)

> The benefit of the residual connection is that at the start of training, when the gradient signal through the block is weak because of the limits of initialization, there is a **second signal** through the residual that doesn't suffer this decay [p. 36](../AIP304/W13/AIP304_2627_Lecture_13.pdf#page=36)

对于 $y=x+F(x)$，雅可比矩阵为 $I+J_F$。其中的 $I$ 提供了直接回传梯度的路径。

#### Transformer Block 读图与课堂问题

> - The details differ per transformer, but the basic ingredients are usually:
> - Self-attention
> - A feed-forward layer applied individually to each token in the sequence
> - A layer normalization **before** the self-attention and the feed-forward
> - **Residual connections** around the self attention and around the feed-forward [p. 37](../AIP304/W13/AIP304_2627_Lecture_13.pdf#page=37)

**图与代码** · 第 37 页左边的示意代码在首次赋值前就使用了 `y`，后面的 `attention(x)`、`linear(x)` 也没有用上刚刚归一化的结果。依照中间方框图和右侧文字，先归一化，再做对应运算并加上残差。

$$
U=X+\operatorname{Attn}(\operatorname{LN}_1(X)),\qquad
Y=U+\operatorname{FFN}(\operatorname{LN}_2(U)).
$$

> - Which parts of the block propagate information along the time dimension?
> - That is, imagine that output $y_2$ is determined in part by the input $x_3$; in which part of the block can this information propagate?
> - Answer: **Only in the self-attention**
> - If we remove that from the block the value of $y_2$ depends only on $x_2$ [p. 38](../AIP304/W13/AIP304_2627_Lecture_13.pdf#page=38)

| Component | Function | Mixes different token positions? |
| --- | --- | --- |
| Self-attention | Uses visible positions to build contextual representations. | Yes |
| Position-wise feed-forward network | Applies the same nonlinear feature transformation independently at each position. | No |
| Layer normalization | Standardises features within each token, then optionally rescales and shifts them. | No |
| Residual connection | Adds the original input to a same-shaped transformation. | No |

若改成因果自注意力，第 2 个位置不能访问第 3 个位置，因此 $x_3$ 不能影响 $y_2$。

### Position Information 位置信息

> - More of a **set model** than a **sequence model**. No access to the sequential information.
> - Permutation equivariant. [p. 15](../AIP304/W13/AIP304_2627_Lecture_13.pdf#page=15)

> To reduce this to one vector representing the whole sentence, we **average over the time dimension**, resulting in a single vector representing the whole sentence [p. 40](../AIP304/W13/AIP304_2627_Lecture_13.pdf#page=40)

> - This is not a real restaurant, it’s a filthy burger joint.
> - This is not a filthy burger joint, it’s a real restaurant. [p. 41](../AIP304/W13/AIP304_2627_Lecture_13.pdf#page=41)

> - And since the transformer block is **permutation equivariant**, the outputs will also be the same, but shuffled
> - In short, our model will assign these two sentences the same label, whatever we do [p. 41](../AIP304/W13/AIP304_2627_Lecture_13.pdf#page=41)

> - It treats the input as a set, and it can't look at the ordering of the tokens
> - In other words, we need to break the equivariance [p. 42](../AIP304/W13/AIP304_2627_Lecture_13.pdf#page=42)

**补充推导** · 用置换矩阵 $P$ 交换词元的行。先看注意力输出怎样变化，再看平均池化会消去哪部分信息。

Without positional information or an order-dependent mask, permuting the input rows by $P$ permutes both axes of the score matrix. Row softmax gives $A'=PAP^\top$ and values become $PV$. The result is $A'PV=PAV$. This is **permutation equivariance**. Averaging all output rows then gives **permutation invariance**.

#### Position Embedding 位置嵌入

> The idea behind **position embeddings** is just like we assign each word in our vocabulary an embedding vector, which is always the same regardless of where the word appears, we also assign each position in the sentence an embedding vector, which is always the same regardless of which word appears at that position [p. 43](../AIP304/W13/AIP304_2627_Lecture_13.pdf#page=43)

> - This breaks our equivariance: the position information becomes part of our embedding vectors, and is fed into the self attention
> - The only drawback is that we can’t run the model very well on sequences that are longer than the largest position embedding observed during training [p. 44](../AIP304/W13/AIP304_2627_Lecture_13.pdf#page=44)

按第 43 页的 `the man pets the cat again`，两次 `the` 的输入分别是 $v_{\rm the}+v_1$ 和 $v_{\rm the}+v_4$。词嵌入相同，位置嵌入不同。

### Tokenization 分词

> - What does one input vector correspond to? We call these the tokens of our data
> - If we break our sequence into words, we will have to deal with a very large vocabulary
> - That means a large output layer if we’re doing next-word prediction [p. 45](../AIP304/W13/AIP304_2627_Lecture_13.pdf#page=45)

> - An alternative is to break the text up into a sequence of characters
> - The upside here is that we can deal with any word we encounter
> - The downside is that we get a **very long sequence**
> - Note that in self-attention the matrix of attention weights we compute is of size l × l
> - In short, long sequences are the main bottleneck for transformers [p. 46](../AIP304/W13/AIP304_2627_Lecture_13.pdf#page=46)

长度为 $T$ 的序列每个头有 $T^2$ 个注意力分数，长度翻倍后分数个数变成四倍。

#### Sub-word Tokenization 子词分词

> - The middle ground between these two options is sub-word tokenization
> - These could be words, but also parts of words, or individual characters
> - Then, when we process a piece of text, we break it up into character chunks that are in our vocabulary
> - We try to do this in such a way that the text is fully represented in as few chunks as possible
> - These chunks then become our tokens [p. 48](../AIP304/W13/AIP304_2627_Lecture_13.pdf#page=48)

> - A common amount is about 50 000-100 000, which covers a lot of the most common words
> - If there are typos, or uncommon words, we will need to revert back to single-letter tokens
> - We’ll get a longer sequence, but we can still represent everything in the sequence [p. 49](../AIP304/W13/AIP304_2627_Lecture_13.pdf#page=49)

| Token unit | Benefit | Cost |
| --- | --- | --- |
| Word | Shorter sequences for ordinary text | Large vocabulary and difficulty with unseen spellings |
| Character | Can spell uncommon words from known characters | Long sequences |
| Subword | Frequent words stay short and rarer words can be assembled from smaller pieces | One word may require several tokens |

#### Building the vocabulary 构建词表

> - The most common approach is to look at our training data, to start with a character-level tokenization, and to **merge pairs of tokens recursively**
> - For example, we first merge the character bigram “a n” into a single token; we then re-tokenize the sequence with this addition to our vocabulary, and repeat the process
> - It’s possible that in future steps two multi character tokens get merged into an even larger token, for example, we can merge the tokens “m” and “an” into the three-character token “man” [p. 50](../AIP304/W13/AIP304_2627_Lecture_13.pdf#page=50)

> - **Bytepair tokenization** · Merge the bigram with the highest frequency in the data.
> - **Wordpiece tokenization (used in BERT)** · Merge the bigram which most increases the likelihood of the data [p. 50](../AIP304/W13/AIP304_2627_Lecture_13.pdf#page=50)

第 50 页用 `a` 和 `n` 合并为 `an`，再用 `m` 和 `an` 合并为 `man`。比较两种方法时，区分最高频率和最大似然提升。

### BERT (2018) 双向语言模型

> - Our first real-world transformer model: BERT (**Bidirectional Encoder Representations from Transformers**)
> - BERT consists of a single stack of **24 transformer blocks**
> - The idea was to pre-train the model on a large amount of text in an unsupervised way, and then to fine-tune the model on labeled data [p. 51](../AIP304/W13/AIP304_2627_Lecture_13.pdf#page=51)

> For pre-training we are looking for tasks that (1) don’t require any labels, and (2) are likely to lead the model to learn representations that capture a lot of structure and meaning of the text [p. 52](../AIP304/W13/AIP304_2627_Lecture_13.pdf#page=52)

#### BERT Task 1 · Masking (Bidirectional Language Model) 掩码预测

> - BERT used two tasks for pre-training: the first/most important is **masked language modeling (MLM)**
> - We then we corrupt **15%** of the tokens in the input sequence
> - The model’s task is to predict what was originally in the place of the corrupted tokens [p. 53](../AIP304/W13/AIP304_2627_Lecture_13.pdf#page=53)

> - The loss is a simple log-loss on the correct answer, and is **only computed on the corrupted tokens**
> - We corrupt tokens in one of three ways, for **80%** of the corrupted tokens, we replace the original token with a special token (called a masking token) only used for this purpose
> - For the rest, we replace the original token with a randomly chosen other token for the vocabulary
> - For a small proportion, we leave the original token, but still treat it as a corrupted token (that is, we still compute a loss on this position) [p. 54](../AIP304/W13/AIP304_2627_Lecture_13.pdf#page=54)

For 100 eligible tokens, expect 15 prediction targets and about 12 visible `[MASK]` symbols. The loss still covers the selected locations that lack an explicit mask symbol.

#### BERT Task 2 · Classification 句段分类

> - Some that had a label for every token in the sentence (like POS tagging), but also some that had a label for every sentence (like sentiment classification)
> - During pre-training, each sequence is started with a special token, written as **[CLS]** in the diagram
> - For the classification task, we look only at the corresponding output token and discard the rest [p. 56](../AIP304/W13/AIP304_2627_Lecture_13.pdf#page=56)

> - We then feed the model with either one sequence of 512 tokens taken from a random position in the data (case A), or with two sequences of 256 tokens from two different parts of the corpus, concatenated together (case B); in both , a special token, written as **[sep]** indicates the halfway point
> - The model’s job is to predict whether the two halves of the input sequence were next to each other in the corpus (case A) or not (case B) [p. 57](../AIP304/W13/AIP304_2627_Lecture_13.pdf#page=57)

**图文核对** · 第 57 页上图的 (a) 表示来自不同位置，(b) 表示原文相邻。下方正文的 case A 和 case B 顺序相反。题意是判断两段是否本来相邻，分类用的是 `[CLS]` 位置的输出。

#### Pre-Training Data 与 BERT Fine-tuning 预训练与微调

> - The pretraining was done on a corpus (a natural language dataset) containing text from 2500M words from English Wikipedia and from 800M words from BooksCorpus (11K self-published, free books scraped from smashwords.com)
> - The data was tokenized (with the **WordPiece tokenizer**), and fed to the model in chunks of 512 tokens [p. 58](../AIP304/W13/AIP304_2627_Lecture_13.pdf#page=58)

> - After pretraining, we fine-tune on **labeled data**
> - For example, in MNLI you are given two sentences: a premise and a hypothesis
> - The task is to predict whether the hypothesis follows from the premise
> - This is a sequence-level classification task: we predict one label for a sequence of text [p. 59](../AIP304/W13/AIP304_2627_Lecture_13.pdf#page=59)

### Autoregressive Modeling 自回归建模

> But like convolutions, self-attention needs to be made **causal** in order to be used in autoregressive settings [p. 60](../AIP304/W13/AIP304_2627_Lecture_13.pdf#page=60)

#### Causal Self-Attention 因果自注意力

> - The solution is simple: when computing the third output, we simply apply the self-attention only over the **first three elements**
> - Note that we apply the softmax only over these three weights
> - The rest of inputs should get weight 0 and the weights up to the current position always sum to one
> - We call this a causal self-attention [p. 61](../AIP304/W13/AIP304_2627_Lecture_13.pdf#page=61)

> - Note that we compute all weights, and then mask out the ones we don’t want
> - These, we set to **negative infinity**, so that they become 0 **after the softmax** [p. 62](../AIP304/W13/AIP304_2627_Lecture_13.pdf#page=62)

![The visible lower triangle of the score matrix for causal self-attention](../AIP304/W13/image/L13/zh-p62.jpg)

按第 62 页，若 $j>i$，令 $W'_{ij}\leftarrow-\infty$。写成加法掩码时，对角线及下方加 0，上方加 $-\infty$。

$$
M=\begin{bmatrix}
0&-\infty&-\infty\\
0&0&-\infty\\
0&0&0
\end{bmatrix}.
$$

The diagonal stays visible because the prediction target has been shifted. The exponential of a masked score is zero, so the allowed weights still sum to one. In the two-token example the first score row becomes $(1,-\infty)$. Its weights become $(1,0)$ and its output becomes $(1,0)$. The second row is unchanged.

**Separate scores and values 补充例题.** Suppose one row of scaled scores is $(0,\ln3)$ and the two values are $(2,0)$ and $(0,4)$. The weights are $(1/4,3/4)$ and the output is $(0.5,3)$. If the second position is forbidden, the valid output is $(2,0)$. Simply deleting the second term after softmax would leave $(0.5,0)$ and lose normalisation.

> - Since the self attention is the only part of the transformer block that propagates information across the time dimension, making that part causal, makes the whole block causal
> - Then the targets for the prediction are just the sequence **shifted one token to the left**; that is, for each point in the sequence, we predict, in parallel, what the next token will be [p. 63](../AIP304/W13/AIP304_2627_Lecture_13.pdf#page=63)

训练时可一次提供整段已错位的输入，用掩码保证每个位置只能看到允许的前缀。生成时下一个输入还没有出现，需要先生成它，才能继续后面的步骤。

MLM 的 mask 改变的是被选中的输入内容。因果掩码改变的是哪些位置能彼此看见。前者可以用右侧上下文还原被选词，后者必须防止模型看到下一词的答案。

#### GPT-2 (2019) 与 GPT-3 (2020)

> - The GPT family of models are built as a stack of **causal transformer blocks**, trained to do **next token prediction**
> - One innovation in GPT-2 was the recognition that training data should be high quality [p. 64](../AIP304/W13/AIP304_2627_Lecture_13.pdf#page=64)

> - The architecture hadn’t changed much from GPT-2, but they had massively scaled it up
> - The number of parameters in the model had grown from 1.5 billion to a whopping 175 billion
> - The model was still pretrained purely for autoregressive language modeling, but this time on a dataset of around 800 Gb of text [p. 67](../AIP304/W13/AIP304_2627_Lecture_13.pdf#page=67)

#### In-context Learning 上下文学习

> - GPT-3 was very good at **recognizing patterns** in its input, and continuing them in a natural way
> - This means that you could set up some examples of a learning problem
> - An instance, followed by its label, then another instance, the label for that instance, and so on
> - Then show the instance you actually want a prediction, and from there, let GPT-3 predict the rest of the sequence, If it is successful, it will continue the pattern and predict a class label [p. 69](../AIP304/W13/AIP304_2627_Lecture_13.pdf#page=69)

> The aim is to use an invented word in a sentence, given a one-sentence definition [p. 70](../AIP304/W13/AIP304_2627_Lecture_13.pdf#page=70)

#### The original transformer 翻译模型

> - It consisted of two stacks of transformer blocks: one function as an encoder and one as a decoder,
> - The original transformer was not trained for unsupervised language modeling, but for **machine translation** [p. 73](../AIP304/W13/AIP304_2627_Lecture_13.pdf#page=73)

> For this reason, it made sense to train one half of the model to read and represent the input sentence in language A, and another half of the model to generate the predicted sentence in language B [p. 74](../AIP304/W13/AIP304_2627_Lecture_13.pdf#page=74)

**补充对照** · 三种课件模型的输入范围和训练目标如下。

| Model in the lecture | Visible context | Learning or generation task |
| --- | --- | --- |
| BERT, encoder-only | Left and right context around a position | Recover selected tokens and learn sequence representations. |
| GPT, decoder-only | Prefix through the current position | Predict the next token and generate autoregressively. |
| Original translation Transformer | Encoder reads the source. Decoder sees the target prefix and attends to source representations. | Generate a target-language sequence conditioned on the source. |

In **self-attention** all three sets of vectors come from the same sequence. In **cross-attention** the query may come from a decoder while keys and values come from an encoder. With $T_q$ queries and $T_s$ source positions, the weight matrix then has shape $T_q\times T_s$.

### Turning GPT into a chatbot 对话模型

> - Chat interface
> - Instruction tuning
> - Reinforcement learning from human feedback (RLHF) [p. 76](../AIP304/W13/AIP304_2627_Lecture_13.pdf#page=76)

#### Chat interface 对话上下文

> The main idea is that GPT follows patterns it finds in the prompt [p. 77](../AIP304/W13/AIP304_2627_Lecture_13.pdf#page=77)

> - Prompting is one way to specify the context
> - The pattern in the prompt shows the sort of thing we want GPT to do [p. 80](../AIP304/W13/AIP304_2627_Lecture_13.pdf#page=80)

#### Instruction Tuning 指令微调

> - Instruction tuning: researchers at Google discovered that when they finetuned a large next-token predicting model on a set of tasks in natural language, then the behavior on other tasks, not seen during training, also got better
> - That is, the model **generalized** very well from the few tasks it was trained on to novel tasks [p. 81](../AIP304/W13/AIP304_2627_Lecture_13.pdf#page=81)

#### Reinforcement learning from human feedback 人类反馈强化学习

> - We simply take a small army of human annotators and we have them tell the system which of its responses are good or bad
> - The key idea in learning from human feedback, was that after a model has been pretrained, it can actually learn very well from a modest number of human annotations, how to behave in general [p. 83](../AIP304/W13/AIP304_2627_Lecture_13.pdf#page=83)

> The method that OpenAI uses is called reinforcement learning from human feedback (**RLHF**) [p. 84](../AIP304/W13/AIP304_2627_Lecture_13.pdf#page=84)

> - **Step 1** · Collect demonstration data, and train a supervised policy.
> - **Step 2** · Collect comparison data, and train a reward model.
> - **Step 3** · Optimize a policy against the reward model using reinforcement learning. [p. 84](../AIP304/W13/AIP304_2627_Lecture_13.pdf#page=84)

> - A labeler ranks the outputs from best to worst.
> - The reward is used to update the policy using PPO. [p. 84](../AIP304/W13/AIP304_2627_Lecture_13.pdf#page=84)

第 84 页标题印作 RHLF，正文和第 76 页均作 **RLHF**。区分三个训练阶段的信号，依次为人写的示范答案、同题多个答案的偏好排序和奖励模型给出的分数。

#### Plugin and Retrieval 工具与检索

> - The idea is simply to add a third party to the process of generating the prompt
> - Some parts are typed by the user and some parts are generated by GPT, as before, but whenever GPT generates an instruction to run a program, the program is run in a python shell, and the output is **appended to the prompt** [p. 87](../AIP304/W13/AIP304_2627_Lecture_13.pdf#page=87)

**复习对照** · 判断信息是作为当前上下文输入，还是用于更新模型参数。

| Mechanism | Where the extra information enters | Are base model parameters updated in that step? |
| --- | --- | --- |
| Supervised fine-tuning | Labelled examples and a training loss | Yes, for trainable parameters |
| Instruction tuning | Examples expressed as instructions with desired responses | Yes, for trainable parameters |
| In-context learning | Demonstrations placed before a new query | No |
| Retrieval or a tool result | Documents or computed outputs added to the current context | No, for the inference step |

> - From self-attention to transformers:
> - Define a transformer block
> - Mask the self-attention if a causal model is needed
> - Stack a bunch of transformer blocks
> - Add positional information to the input vectors [p. 71](../AIP304/W13/AIP304_2627_Lecture_13.pdf#page=71)

<a id="quiz-w13-l13"></a>

### Self-check 补充自测 · Mask Before Softmax · 掩码与归一化

For one query the scaled scores are $(0,\ln 2,\ln 3)$, and the scalar values are $(2,5,100)$. The last position is in the future. Find the causal output. What result would you get by simply zeroing its weight after an ordinary softmax?

<details><summary>Show answer · 展开答案与中文提示</summary>

Masking the last score gives weights $(1/3,2/3,0)$ and output $2/3+10/3=4$. An unrestricted softmax gives $(1/6,2/6,3/6)$. Dropping the last term without renormalising gives only $2/6+10/6=2$. The remaining weights sum to $1/2$.

掩码必须影响归一化分母。计算结束时检查允许访问的位置权重之和是否为 1。

</details>
