# ADS305 Big Data Analytics 大数据分析

**Final examination** · [Section marks](#w12-l12) · [Design answers](#w13-l12)

> The final paper: two hours, seven sections, 100 marks
>
> The paper is closed book; a calculator is allowed. [W13 slide 45](../ADS305/W13/Slides_1_to_56_ADS305_Week13.pptx)

带页码的英文引文摘自各讲课件。p. 为 PDF 文件页码，slide 为第 13 周 PPT 的幻灯片序号。加粗和数学排版方便复习。引文外的推导、例题、中文提示及自测是辅助笔记。

<a id="contents"></a>

| Week | Lecture                                                                    | 中文逐页翻译                        |
| ------ | ---------------------------------------------------------------------------- | ------------------------------------- |
| W1   | [L1 Introduction to ADS305 数据科学与数据挖掘](#w1-l1) | [第 1–59 页](../ADS305/W1/L1.md)   |
| W2   | [L2 What is data? 数据类型与表示](#w2-l2)                                  | [第 1–41 页](../ADS305/W2/L2.md)   |
| W3   | [L3 The data mining pipeline 数据挖掘流程](#w3-l3)                         | [第 1–64 页](../ADS305/W3/L3.md)   |
| W4   | [L4 Get the Data 网页数据收集](#w4-l4)                                     | [第 1–60 页](../ADS305/W4/L4.md)   |
| W5   | [L5 Data Visualization 数据可视化](#w5-l5)                                 | [第 1–41 页](../ADS305/W5/L5.md)   |
| W6   | [L6 Infrastructure that supports Big Data processing 大数据处理基础设施](#w6-l6)     | [第 1–29 页](../ADS305/W6/L6.md)   |
| W7   | [L7 Which ad earns the slot? 特征工程与降维](#w7-l7) | [第 1–53 页](../ADS305/W7/L7.md)   |
| W8   | [L8 Pay the refund, or check it? 监督学习与集成](#w8-l8)                                  | [第 1–41 页](../ADS305/W8/L8.md)   |
| W9   | [L9 Is the click score honest? 评估、泄漏与伦理](#w9-l9)                    | [第 1–38 页](../ADS305/W9/L9.md)   |
| W10  | [L10 Which members get which promotion? 聚类](#w10-l10)                                            | [第 1–32 页](../ADS305/W10/L10.md) |
| W11  | [L11 Would Mei like dish 1? 推荐系统](#w11-l11)                               | [第 1–26 页](../ADS305/W11/L11.md) |
| W12  | [L12 Review: one pipeline, eleven lectures 复习与分步解题](#w12-l12)                   | [第 1–43 页](../ADS305/W12/L12.md) |
| W13  | [W13 Lecture 12 Review · One pipeline, eleven lectures 跨讲联系与考前复习](#w13-l12)               | [第 1–56 页](../ADS305/W13/L12.md) |

<a id="w1-l1"></a>

## L1 Introduction to ADS305 数据科学与数据挖掘

[Lecture slides](../ADS305/W1/Lecture1-2025-1.pdf) · [逐页译文](../ADS305/W1/L1.md) · [Self-check](#quiz-w1-l1) · [Contents](#contents)

### What Is Data Mining? 数据挖掘

> “**Data Mining is the study of collecting, processing, analyzing, and gaining useful insights from data**” – Charu Aggarwal [p. 22](../ADS305/W1/Lecture1-2025-1.pdf#page=22)

**W13 · Review session** 复习课把这条定义列为填空题的记忆重点。

> - Data mining is the study of **collecting, processing, analysing and gaining useful insight from data**
> - Remember the definition of data mining word for word; it is a typical blank. [W13 slide 9](../ADS305/W13/Slides_1_to_56_ADS305_Week13.pptx)

两处定义的意思相同。导论用 **analyzing** 和复数 **insights**，复习课用 **analysing** 和单数 **insight**。按复习课默写时用第二版。

> - **The ability to take data**
> - To be able to understand it,
> - To process it,
> - To extract value from it,
> - To visualize it,
> - To communicate [p. 22](../ADS305/W1/Lecture1-2025-1.pdf#page=22)

#### Data Mining · Confluence of Multiple Disciplines 多学科交汇

> Every human, physical, or machine activity generates data. [p. 11](../ADS305/W1/Lecture1-2025-1.pdf#page=11)

> - Multiple types of data: database tables, text, time series, images, videos, graphs, etc
> - Spatial and temporal aspect [p. 12](../ADS305/W1/Lecture1-2025-1.pdf#page=12)

> - Database Technology
> - Statistics
> - Machine Learning
> - Visualization
> - Pattern Recognition
> - Algorithms
> - Distributed Computing [p. 25](../ADS305/W1/Lecture1-2025-1.pdf#page=25)

**补充例子** · 以推荐系统为例，几门学科各负责哪一步？

| Discipline            | Contribution to the same recommendation problem                                                                       |
| ----------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| Databases             | Store impressions and clicks, associate each click with the correct impression and retrieve a user's earlier history. |
| Statistics            | Quantify uncertainty and decide whether an observed increase could be sampling variation.                             |
| Machine learning      | Learn a function that estimates a response for an unseen user–page pair.                                             |
| Distributed computing | Fit and serve the model when the logs exceed the resources of one machine.                                            |

### Five Key Facets of an Investigation Using Data 用数据开展研究

> 1. **data collection**; data wrangling, cleaning, and sampling to get a suitable data set
> 2. **data management**; accessing data quickly and reliably
> 3. **exploratory data analysis**; generating hypotheses and building intuition
> 4. **prediction or statistical learning**
> 5. **communication**; summarizing results through visualization, stories, and interpretable summaries. [p. 32](../ADS305/W1/Lecture1-2025-1.pdf#page=32)

**Experimental data, randomized trials and observational studies** 实验与观察

> - Does fertilizer increase crop yields? Answer: Collect and analyze agricultural experimental data
> - Does streptomycin cure Tuberculosis? Answer: Collect and analyze randomized trial data
> - Does smoking cause lung-cancer? Answer: Collect and analyze observational studies data [p. 8](../ADS305/W1/Lecture1-2025-1.pdf#page=8)

观察性研究中，组间差异可能来自其他因素。随机分配处理能帮助比较因果效应。预测只问某个新样本的结果，能预测的变量未必是原因。

### Analyzing Hubway Data 共享单车案例

> - **The Data**: In April 2017, Hubway held a Data Visualization Challenge, releasing 5 years of trip data.
> - **The Question**: What does the data tell us about the ride share program? [p. 45](../ADS305/W1/Lecture1-2025-1.pdf#page=45)

> - Before we can refine the question, we have to look at the data!
> - Based on the data, what kind of questions can we ask? [p. 46](../ADS305/W1/Lecture1-2025-1.pdf#page=46)

One row in the lecture table records **one trip**. The first record includes the bicycle identifier, start and end stations, start and end times, subscription type and some rider attributes.

#### The Data Exploration/Question Refinement Cycle 探索数据，细化问题

> Who? Who’s using the bikes? [p. 47](../ADS305/W1/Lecture1-2025-1.pdf#page=47)

> - Where? Where are bikes being checked out?
> - Sometimes the data is given to you in pieces and must be merged! [p. 48](../ADS305/W1/Lecture1-2025-1.pdf#page=48)

> - When? When are the bikes being checked out?
> - More during the weekend than on the weekdays?
> - Sometimes the feature you want to explore doesn’t exist in the data, and must be engineered! [p. 49](../ADS305/W1/Lecture1-2025-1.pdf#page=49)

> - Why? For what reasons/activities are people checking out bikes?
> - Do we have the data to answer these questions with reasonable certainty? What data do we need to collect in order to answer these questions? [p. 50](../ADS305/W1/Lecture1-2025-1.pdf#page=50)

> - How? Questions that combine variables.
> - How does weather or traffic conditions impact bike usage?
> - How questions are about modeling relationships between different variables. [p. 51](../ADS305/W1/Lecture1-2025-1.pdf#page=51)

| Question                     | Evidence available                          | Operation or additional data                                           |
| ------------------------------ | --------------------------------------------- | ------------------------------------------------------------------------ |
| Who rides?                   | Subscription type and recorded demographics | Compare distributions and report missing values.                       |
| Where do rides start?        | Start station ID                            | Join a station table to obtain city and neighbourhood.                 |
| When do people ride?         | Start timestamp                             | Derive hour, day of week and season.                                   |
| Why do they ride?            | Trip purpose is unobserved                  | Collect a survey response or justify and validate a proxy.             |
| How does weather affect use? | Time and location                           | Join weather observations using compatible time windows and locations. |

**Unit of analysis 分析单位.** If one person makes 20 trips, counting rows gives that person 20 contributions. A claim about distinct riders needs a reliable rider identifier. A bike identifier follows the bicycle and may be shared by many riders.

#### A small comparison 补充例题

Suppose a complete seven-day period contains 500 weekday trips and 260 weekend trips. A comparison of activity **per day** divides each total by the corresponding number of days.

$$
\bar n_{\text{weekday}}=\frac{500}{5}=100,\qquad
\bar n_{\text{weekend}}=\frac{260}{2}=130.
$$

Weekend activity per day is $(130-100)/100=30\%$ higher, even though the weekday total is larger. If the two periods have different numbers of operating stations, a comparison per station-day may be more appropriate.

先把问题中的单位写清楚。问一周里的总次数就比较总数，问典型的一天就要除以天数。两者可以得出方向相反的结论。

### Exploiting Similarities 利用相似性

> - Suppose that you were creating the Chinese Facebook. What kind of data would you collect and store?
> - Interactions with feed: Clicks, Likes, Comments, Shares
> - Ads seen, ads clicked
> - What would you do with this data? [p. 52](../ADS305/W1/Lecture1-2025-1.pdf#page=52)

> Consider the following data for six users: Number of times they have clicked on posts from these pages [p. 53](../ADS305/W1/Lecture1-2025-1.pdf#page=53)

下表按 [p. 55](../ADS305/W1/Lecture1-2025-1.pdf#page=55) 隐去 C 的一个点击数。

| User | NBA | ESPN | Sports.com | MSNBC | NY Times | Wall Street | Politico |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| A | 100 | 50 | 73 | 10 | 1 | 1 | 4 |
| B | 500 | 200 | 400 | 20 | 10 | 4 | 1 |
| C | 80 | 100 | **???** | 1 | 3 | 1 | 1 |
| D | 4 | 2 | 1 | 12 | 90 | 100 | 80 |
| E | 9 | 3 | 4 | 9 | 100 | 80 | 70 |
| F | 3 | 4 | 5 | 30 | 300 | 200 | 500 |

> - Two types of users and two types of pages
> - Sports and politics
> - How do we compute similarity?
> - How do we group similar users? **Clustering** [p. 54](../ADS305/W1/Lecture1-2025-1.pdf#page=54)

> - What if we were missing this entry?
> - Can we fill this value?
> - **Similar users like items similarly**: Recommendation systems [p. 55](../ADS305/W1/Lecture1-2025-1.pdf#page=55)

A、B、C 的点击集中在体育页，D、E、F 则偏向政治新闻页。同一张表上，先问哪些用户相似，再问能否补出 C 在 Sports.com 上的点击次数。

C 的空格表示这次预测要留出的答案。若把 60 用来挑邻居，再检查能否预测出 60，就发生了泄漏。B 的点击总量远高于 A，用原始点击数计算距离还会混入活跃程度的差异。

没有使用原始点击预测 是因为 原始点击中包含了 perference 和 activity level 所以如果直接使用活跃度 可能反而会让d更接近c

**核对距离** · 在这张表的六个已知维度上，$d(C,D)=\sqrt{39112}\approx197.8$，而 $d(C,B)=\sqrt{186819}\approx432.2$。直接算欧氏距离时，偏好新闻的 D 确实排在同样偏爱体育的 B 前面。

### Making Predictions 从缺失值到预测任务

> - Filling the missing value can also be viewed as a prediction task
> - Predicting a real value (e.g. number of clicks): **Regression**
> - Predicting a YES/NO value (e.g., will the user click?): **Binary classification**
> - Predicting over multiple classes (e.g., what is the topic of a post): **Classification** [p. 56](../ADS305/W1/Lecture1-2025-1.pdf#page=56)

> - E1: CAN YOU THINK OF PREDICTION/CLASSIFICATION TASKS FOR YOUR SOCIAL NETWORK?
> - Predict if a post is offensive
> - Like prediction
> - Predict if a user will like a post over another [p. 57](../ADS305/W1/Lecture1-2025-1.pdf#page=57)

**More examples 补充对照** · 课件把多类别预测写作 Classification，下表用 Multiclass classification 区别于二分类。

| Requested output             | Task                      | Example                                         |
| ------------------------------ | --------------------------- | ------------------------------------------------- |
| A numerical value 一个实数值            | Regression                | How many times will C click the page?           |
| One of two outcomes 是/否          | Binary classification     | Will C click the next post?                     |
| One of several categories    | Multiclass classification | Which topic describes the post? 这个帖子的主题是什么                 |
| Groups without target labels | Clustering                | Which users have similar preferences?           |
| An ordered list              | Ranking                   | Which three available posts should C see first? |

### The Data Mining Pipeline (LinkedIn) 从数据到服务

![Feature processing, model fitting, online serving and evaluation in the lecture example](../ADS305/W1/image/L1/page-21.jpg)

> - **Data Pipeline**
> - feature extraction → feature transformation → user modeling [p. 21](../ADS305/W1/Lecture1-2025-1.pdf#page=21)

> - **Model Fitting Pipeline (Hadoop)**
> - offline modeling fitting (cold-start model)
> - daily/weekly
> - nearline modeling fitting (warm-start model)
> - minutes/hourly [p. 21](../ADS305/W1/Lecture1-2025-1.pdf#page=21)

> - **Online Serving System**
> - candidates generation
> - multi-pass rankers
> - real-time feedback
> - data tracking & logging
> - online A/B test
> - model evaluation [p. 21](../ADS305/W1/Lecture1-2025-1.pdf#page=21)

读图时看箭头方向。候选生成后进入多轮排序，实时反馈也流向排序器。曝光与点击日志回到数据处理和在线评估两条路径。

只保留点击日志会丢掉曝光的分母。看到某页点击少，还要区分它很少被展示和它经常被展示却很少被点击。

<a id="quiz-w1-l1"></a>

### Self-check 补充自测 · Comparing Click Rates · 点击率与曝光量

Page A received 60 clicks from 3,000 impressions. Page B received 30 from 1,000. Which page had the higher observed click-through rate? Does this prove that switching to that page will improve the result for every user?

<details><summary>Show answer · 展开答案与中文提示</summary>

A had $60/3000=2\%$. B had $30/1000=3\%$. B had the higher observed rate, but the previous ranking policy may have shown it to a different audience or in a better position. To estimate the effect of a switch, randomly assign eligible impressions to the two alternatives under comparable conditions and compare the resulting rates.

先补齐曝光分母，再检查谁看到了哪个页面。现有日志里的比例差异不一定由页面本身造成。

</details>

<a id="w2-l2"></a>

## L2 What is data? 数据类型与表示

[Lecture slides](../ADS305/W2/Lecture2%20What%20is%20data.pdf) · [逐页译文](../ADS305/W2/L2.md) · [Self-check](#quiz-w2-l2) · [Contents](#contents)

The data mining pipeline: collection 收集, preprocessing 预处理, mining 挖掘, and post-processing 后处理

### What Is Data? 对象、属性和值

> - Collection of **data objects and their attributes**
> - **An attribute** is a property or characteristic of an object
> - Attribute is also known as variable, field, characteristic, or feature
> - The collection of attribute-value pairs describes a specific object
> - **Object** is also known as record, point, case, sample, entity, or instance [p. 5](../ADS305/W2/Lecture2%20What%20is%20data.pdf#page=5)

> - **Size (n)**: Number of objects
> - **Dimensionality (d)**: Number of attributes
> - **Density/Sparsity**: Number of populated object-attribute pairs [p. 5](../ADS305/W2/Lecture2%20What%20is%20data.pdf#page=5)

> - Attributes = Table columns
> - Objects = Table rows [p. 6](../ADS305/W2/Lecture2%20What%20is%20data.pdf#page=6)

#### Numeric Relational Data 数值型关系数据

> - If data objects have the same fixed set of numeric attributes, then the data objects can be thought of as **points/vectors** in a multi-dimensional space, where each dimension represents a distinct attribute
> - Such data set can be represented by an **n-by-d data matrix**, where there are n rows, one for each object, and d columns, one for each attribute [p. 8](../ADS305/W2/Lecture2%20What%20is%20data.pdf#page=8)

矩阵 $X\in\mathbb R^{n\times d}$ 的第 $i$ 行对应对象 $i$，第 $j$ 列对应属性 $j$，$x_{ij}$ 是该属性在该对象上的取值。

> - We can use geometric analogues to define concepts like distance or similarity
> - We can use linear algebra to process the data matrix [p. 9](../ADS305/W2/Lecture2%20What%20is%20data.pdf#page=9)

**Vector Databases 向量数据库**

> - Different from before, the vectors do not store the attribute values for the object, but rather the **embedding of the object** as it is produced by some Machine Learning algorithm.
> - Embedding vectors are fully dense and have no clear interpretation. [p. 10](../ADS305/W2/Lecture2%20What%20is%20data.pdf#page=10)

这里的向量由模型生成，维度未必像温度、湿度、气压那样各有直观含义。课件所说的 dense 指这里讨论的稠密嵌入。

### Types of Attributes 属性类型

**Numeric 数值型**

> - Examples: dates, temperature, time, length, value, count.
> - **Discrete** (counts) vs **Continuous** (temperature)
> - Special case: **Binary/Boolean** attributes (yes/no, exists/not exists) [p. 7](../ADS305/W2/Lecture2%20What%20is%20data.pdf#page=7)

**Categorical 类别型**

> - Examples: eye color, zip codes, strings, rankings (e.g, good, fair, bad), height in {tall, medium, short}
> - **Nominal** (no order or comparison) vs **Ordinal** (order but not comparable) [p. 7](../ADS305/W2/Lecture2%20What%20is%20data.pdf#page=7)

#### W13 · The Four Types 复习课中的四种尺度

> Attribute types decide what arithmetic makes sense [W13 slide 10](../ADS305/W13/Slides_1_to_56_ADS305_Week13.pptx)

> - Nominal values are names (colour), ordinal values have an order (small, medium, large), interval values have meaningful differences, and ratio values also have a true zero (income).
> - Coding a nominal attribute as 0, 1, 2 invents an order. [W13 slide 10](../ADS305/W13/Slides_1_to_56_ADS305_Week13.pptx)

| Scale         | Ordered? | Meaningful differences? | Meaningful ratios? | Example                             |
| --------------- | ---------- | ------------------------- | -------------------- | ------------------------------------- |
| Nominal 名义  | No       | No                      | No                 | Colour, postcode, account ID        |
| Ordinal 顺序  | Yes      | No fixed spacing        | No                 | Small, medium, large                |
| Interval 区间 | Yes      | Yes                     | No                 | Temperature in degrees Celsius      |
| Ratio 比率    | Yes      | Yes                     | Yes                | Duration, distance, number of trips |

A rise from $10^\circ\mathrm C$ to $20^\circ\mathrm C$ is a rise of ten degrees. The claim that the temperature doubled depends on the arbitrary origin of the Celsius scale. A trip lasting 20 minutes really does last twice as long as a trip lasting 10 minutes.

“取值是否离散”和“能不能做倍数比较”是两件事。乘车次数是离散的，也有真实的零点。

### Mixed Relational Data 混合数据与独热编码

> Data that consists of a collection of records, each of which consists of a fixed set of both numeric and categorical attributes [p. 12](../ADS305/W2/Lecture2%20What%20is%20data.pdf#page=12)

> - Boolean attributes can be thought as both numeric and categorical
> - When appearing together with other attributes they make more sense as categorical
> - They are often represented as numeric though [p. 14](../ADS305/W2/Lecture2%20What%20is%20data.pdf#page=14)

> - Sometimes it is convenient to represent categorical attributes as boolean.
> - **Add a Boolean attribute for each possible value of the attribute**
> - We can now view the whole vector as numeric [p. 15](../ADS305/W2/Lecture2%20What%20is%20data.pdf#page=15)

**One-hot encoding 独热编码** · Zip Code

Consider the three postcodes 45221, 45223 and 45224. Assigning arbitrary codes 0, 1 and 2 makes the first and third twice as far apart as the first and second. One-hot encoding gives each category its own coordinate.

| Postcode | 45221 | 45223 | 45224 |
| ---------- | ------: | ------: | ------: |
| 45221    |     1 |     0 |     0 |
| 45223    |     0 |     1 |     0 |
| 45224    |     0 |     0 |     1 |

For any two distinct one-hot vectors, exactly two positions differ. Their Euclidean distance is $\sqrt{1^2+(-1)^2}=\sqrt2$. Matching categories have distance zero.

独热编码让不同类别之间没有人为的远近顺序。如果题目需要地理距离，还需要经纬度等真正表达位置的信息。单选类别每行只有一个 1，购物篮可同时买多种商品，属于多热表示。

### Binning and Bucketization 分箱与分桶

> - Sometimes it is convenient to represent numerical attributes as categorical.
> - Group the values of the numerical attributes into bins [p. 16](../ADS305/W2/Lecture2%20What%20is%20data.pdf#page=16)

> - Idea: split the range of the domain of the numerical attribute into bins (intervals).
> - Every bucket defines a categorical value
> - How do we decide the number of bins?
> - Depends on the granularity of the data that we want
> - Sometimes domain knowledge is also used [p. 17](../ADS305/W2/Lecture2%20What%20is%20data.pdf#page=17)

> - **Equi-width bins**: All bins have the same size
> - Problem: some bins may be very sparse or empty
> - **Equi-size (depth) bins**: Select the bins so that they all contain the same number of elements
> - This splits data into quantiles: top-10%, second 10% etc
> - Some bins may be very small [p. 18](../ADS305/W2/Lecture2%20What%20is%20data.pdf#page=18)

> - **Equi-log bins**: log end − log start is constant
> - Better for skewed distributions
> - **Optimized bins**: Use a 1-dimensional clustering algorithm to create the bins [p. 18](../ADS305/W2/Lecture2%20What%20is%20data.pdf#page=18)

等宽固定 $h=(x_{\max}-x_{\min})/k$，等频按分位数划界，遇到重复值时每箱的样本数未必完全相等。等对数间隔固定 $\log b_{j+1}-\log b_j$，要求边界为正数，相邻边界的比值相同。

#### Worked comparison 补充例题

For $1,2,3,4,5,6,7,8,91$ and $k=3$, the range is 90 and the equal width is 30.

- With intervals $[1,31)$, $[31,61)$ and $[61,91]$, the counts are $8,0,1$.
- Equal-depth groups can be $(1,2,3)$, $(4,5,6)$ and $(7,8,91)$. The last group covers a much larger numeric range.
- A constant ratio of two would give boundaries $1,2,4,8,16,\ldots$. These are equally spaced on a log scale.

分箱会丢掉箱内差异。答题时要写边界点归哪一边，特别是最大值是否被最后一个区间包含。

### Physical Data Storage 物理存储

> - Stored in a Relational Database Assumes a strict schema and relatively dense data (few missing/Null values)
> - Tab or Comma separated files (TSV/CSV), Excel sheets, relational tables
> - Flat file with triplets (record id, attribute, attribute value)
> - A very flexible data format, allows multiple values for the same attribute (e.g., phone number)
> - JSON, XML format Standards for data description that are more flexible than relational tables [p. 20](../ADS305/W2/Lecture2%20What%20is%20data.pdf#page=20)

> There are specialized Databases for semi-structured data such as JSON data [p. 23](../ADS305/W2/Lecture2%20What%20is%20data.pdf#page=23)

关系表预先确定列。三元组可为同一对象写多条记录。JSON 和 XML 还能表达嵌套关系。存储方式会影响我们怎样把每条记录转回建模用的向量。

### Beyond Relational Data 从集合到依赖数据

> - Each record is a set of items from a space of possible items
> - Example: Transaction data
> - Also called market-basket data [p. 24](../ADS305/W2/Lecture2%20What%20is%20data.pdf#page=24)

**Market-basket data 购物篮**

> - The vector is defined over the set of all possible items
> - The values are **binary** (the item appears or not in the set)
> - Sparsity: Most entries are zero. Most baskets contain few items [p. 26](../ADS305/W2/Lecture2%20What%20is%20data.pdf#page=26)

**Document data 文档**

> - The vector is defined over the set of all possible words
> - The values are the **counts** (number of times a word appears in the document)
> - Sparsity: Most entries are zero. Most documents contain few of the words [p. 27](../ADS305/W2/Lecture2%20What%20is%20data.pdf#page=27)

A set records membership once. A count vector records multiplicity. Both discard the original order. A basket containing tea twice and cake once may be $(1,1)$ as a presence vector or $(2,1)$ as a count vector.

#### Dependent Data 依赖数据

> - **Ordered/Temporal data**: We know the time order of the data
> - **Spatial data**: Data that is placed on specific locations
> - **Spatiotemporal data**: data with location and time
> - **Networked/Graph data**: data with pairwise relationships between entities [p. 29](../ADS305/W2/Lecture2%20What%20is%20data.pdf#page=29)

> **Time series** · Sequence of ordered (over “time”) numeric values. [p. 31](../ADS305/W2/Lecture2%20What%20is%20data.pdf#page=31)

> - Sequence data: Similar to the time series but in this case, we have categorical values rather than numerical ones.
> - Example: Event logs [p. 32](../ADS305/W2/Lecture2%20What%20is%20data.pdf#page=32)

| Structure                       | Information to preserve             | Suitable representation                       |
| --------------------------------- | ------------------------------------- | ----------------------------------------------- |
| Set or basket                   | Membership                          | One indicator per item, or a list of item IDs |
| Document                        | Counts or weights over a vocabulary | Bag of words, TF-IDF or an embedding          |
| Sequence                        | Relative order                      | An ordered list of events or symbols          |
| Time series                     | Time order and sampling intervals   | Timestamped observations                      |
| Spatial or spatio-temporal data | Position, and possibly time         | Coordinates, trajectories or a grid           |
| Graph                           | Entities and relationships          | Vertices and directed or undirected edges     |

### Graph Data 图数据

> - Graph data: a collection of entities and their pairwise relationships.
> - Who links to whom [p. 35](../ADS305/W2/Lecture2%20What%20is%20data.pdf#page=35)

> **Adjacency matrix** · Very sparse, very wasteful, but useful conceptually [p. 37](../ADS305/W2/Lecture2%20What%20is%20data.pdf#page=37)

> **Adjacency list** · Not so easy to maintain [p. 38](../ADS305/W2/Lecture2%20What%20is%20data.pdf#page=38)

> **List of pairs** · The simplest and most efficient representation [p. 39](../ADS305/W2/Lecture2%20What%20is%20data.pdf#page=39)

“最有效”要结合操作理解。存边、查一条边、遍历某个点的邻居是不同的问题。

#### Worked example 有向图表示

Consider the directed edges $A\to B$, $A\to C$ and $C\to B$. With rows as sources and columns as destinations, the adjacency matrix is

$$
M=\begin{bmatrix}
0&1&1\\
0&0&0\\
0&1&0
\end{bmatrix}.
$$

**Adjacency list 邻接表** · $A:[B,C]$, $B:[\,]$, $C:[B]$. **List of pairs 边列表** · $(A,B),(A,C),(C,B)$.

- An adjacency matrix uses $O(|V|^2)$ entries and gives direct edge lookup.
- An adjacency list uses $O(|V|+|E|)$ space and makes it natural to enumerate neighbours.
- An edge list is convenient for scanning or streaming edges. A lookup can require a scan unless an index is available.

在此约定下，A 的出度等于第 1 行之和 2，B 的入度等于第 2 列之和 2。无向图的邻接矩阵对称，有向图一般不对称。

#### The Data Matrix 回到数据矩阵

> In almost all types of data we can find a way to transform the data into a matrix, where the **rows** correspond to different records, and the **columns** to numeric attributes [p. 40](../ADS305/W2/Lecture2%20What%20is%20data.pdf#page=40)

<a id="quiz-w2-l2"></a>

### Self-check 补充自测 · Recoding a Category · 类别编码与距离

A query has postcode 45221. Its candidate neighbours have 45223 and 45224. Suppose the three codes are represented by 0, 1 and 2. What happens to the nearest neighbour if the last two codes are swapped? Assume this is the only feature.

<details><summary>Show answer · 展开答案与中文提示</summary>

The distances change from $(1,2)$ to $(2,1)$, so the prediction can change even though the addresses stayed the same. With full one-hot encoding both candidates have distance $\sqrt2$. The available data then give a tie. To measure actual geographical closeness we need location information.

把类别编号互换一次，看结论会不会跟着变。邮编能判断是否相同，不能直接量出物理距离。

</details>

<a id="w3-l3"></a>

## L3 The data mining pipeline 数据挖掘流程

[Lecture slides](../ADS305/W3/Lecture3%20Data%20mining%20pipeline26.pdf) · [逐页译文](../ADS305/W3/L3.md) · [Self-check](#quiz-w3-l3) · [Contents](#contents)

### The Four Stages 数据挖掘的四个阶段

**Data Collection → Preprocessing → Data Analysis → Post-processing → Result**

> When talking about Data Mining we usually think of the Data Analysis part, but the Data Mining pipeline has several steps [p. 6](../ADS305/W3/Lecture3%20Data%20mining%20pipeline26.pdf#page=6)

> - Preprocessing: Real data is **large, noisy, incomplete and inconsistent**. We need to preprocess it before we use it
> - The preprocessing step determines the input to the data mining algorithm
> - It is often the most important step for the analysis [p. 8](../ADS305/W3/Lecture3%20Data%20mining%20pipeline26.pdf#page=8)

> - **Reducing the data**: Sampling, Dimensionality Reduction
> - **Data cleaning**: deal with missing or inconsistent information
> - **Feature extraction and selection**: create a useful representation of the data by extracting useful features [p. 9](../ADS305/W3/Lecture3%20Data%20mining%20pipeline26.pdf#page=9)

| Stage           | Decision                                     | Example for restaurant reviews                                                  |
| ----------------- | ---------------------------------------------- | --------------------------------------------------------------------------------- |
| Collection      | Define the population and the observation.   | One review per row, with its restaurant and submission time.                    |
| Preprocessing   | Select rows, clean, represent and normalize. | Remove duplicates, tokenize reviews and build term vectors.                     |
| Analysis        | Fit a model or find a pattern.               | Find terms that distinguish one restaurant from the others.                     |
| Post-processing | Evaluate, interpret and use the result.      | Check the words in their original sentences before naming a restaurant profile. |

> - **Never throw out raw data!**
> - Keep the output of intermediate steps
> - Carefully document the pre-processing steps [p. 63](../ADS305/W3/Lecture3%20Data%20mining%20pipeline26.pdf#page=63)

### Sampling and Representativeness 抽样与代表性

> - Sampling is the main technique employed for data selection.
> - Statisticians sample because **obtaining** the entire set of data of interest is too expensive or time consuming.
> - Sampling is used in data mining because **processing** the entire set of data of interest is too expensive or time consuming. [p. 11](../ADS305/W3/Lecture3%20Data%20mining%20pipeline26.pdf#page=11)

> - using a sample will work almost as well as using the entire data sets, if the sample is **representative**
> - A sample is representative if it has approximately the **same property (of interest)** as the original set of data
> - Otherwise, we say that the sample introduces some **bias** [p. 12](../ADS305/W3/Lecture3%20Data%20mining%20pipeline26.pdf#page=12)

**Simple Random Sampling 简单随机抽样**

> - There is an equal probability of selecting any particular item
> - **Sampling without replacement** · As each item is selected, it is removed from the population
> - **Sampling with replacement** · Objects are not removed from the population as they are selected for the sample.
> - In sampling with replacement, the same object can be picked up more than once. This makes analytical computation of probabilities easier [p. 13](../ADS305/W3/Lecture3%20Data%20mining%20pipeline26.pdf#page=13)

#### Two Draws with and without Replacement 有放回与无放回

> E.g., we have 100 people, 51 are women P(W) = 0.51, 49 men P(M) = 0.49. If I pick two persons what is the probability P(W,W) that both are women? [p. 13](../ADS305/W3/Lecture3%20Data%20mining%20pipeline26.pdf#page=13)

The class example has 51 women and 49 men. Let $W_i$ denote the event that draw $i$ selects a woman. With replacement, the second draw starts from the original population.

$$
P(W_1\cap W_2)=\frac{51}{100}\frac{51}{100}=0.2601.
$$

Without replacement, one selected woman has left the pool, leaving 50 women among 99 people.

$$
P(W_1\cap W_2)=\frac{51}{100}\frac{50}{99}\approx0.2576.
$$

分母与分子必须同时更新。“独立抽取”和“抽取互不相同的记录”是两种不同要求。

#### Stratified Sampling 分层抽样

> - Split the data into several groups; then draw random samples from each group.
> - Ensures that all groups are represented. [p. 14](../ADS305/W3/Lecture3%20Data%20mining%20pipeline26.pdf#page=14)

> - Example 1. I want to understand the differences between legitimate and fraudulent credit card transactions. 0.1% of transactions are fraudulent. What happens if I select 1000 transactions at random?
> - I get 1 fraudulent transaction (in expectation). Not enough to draw any conclusions. Solution: sample 1000 legitimate and 1000 fraudulent transactions
> - Probability Reminder: If an event has probability p of happening and I do N trials, the expected number of times the event occurs is pN [p. 14](../ADS305/W3/Lecture3%20Data%20mining%20pipeline26.pdf#page=14)

Suppose the fraud rate is $p=0.001$. In $n=1000$ independent draws, the expected number of frauds is $np=1$. The probability of finding none is still large.

$$
P(X=0)=(1-p)^n=0.999^{1000}\approx0.368.
$$

期望抽中一笔，仍有约 36.8% 的概率一笔也抽不到。每层分别抽样可保证能比较两类交易。若要估计总体欺诈率，还须按原总体占比加权。

#### Biased Sampling 偏倚抽样

> - Sometimes we want to bias our sample towards some subset of the data
> - Example: When sampling temporal data, we want to increase the probability of sampling recent data
> - Introduce **recency bias**
> - Typical: Probability decreases exponentially with time [p. 15](../ADS305/W3/Lecture3%20Data%20mining%20pipeline26.pdf#page=15)

**Bootstrap sample 自助样本** · Draw $n$ times with replacement from $n$ records.

**Bootstrap coverage 补充推导.** A specific record is missed on a single draw with probability $1-1/n$. Its chance of being selected at least once is

$$
1-\left(1-\frac1n\right)^n\longrightarrow1-e^{-1}\approx0.632.
$$

因此一次大小为 $n$ 的自助样本平均覆盖约 63.2% 的不同原始记录。剩余部分是该次抽样的袋外记录。

### Dimensionality Reduction 降维

> - Real data is high-dimensional: typically it has several hundreds, thousands, or even million of attributes.
> - Data is extremely sparse and noisy
> - Dimensionality reduction aims to: Reduce the amount of data
> - Extract the useful information. [p. 18](../ADS305/W3/Lecture3%20Data%20mining%20pipeline26.pdf#page=18)

抽样减少记录数 $n$，降维减少属性数 $d$。

> - Consider the following 6-dimensional dataset
> - What do you observe? Can we reduce the dimension of the data? [p. 19](../ADS305/W3/Lecture3%20Data%20mining%20pipeline26.pdf#page=19)

In the six-dimensional example on pp. 19–20, define

$$
u=(1,2,3,0,0,0),\qquad v=(0,0,0,1,2,3).
$$

Every row has the form $au+bv$. The coefficient pairs are $(1,0),(2,0),(0,1),(0,2),(1,1),(2,2)$. For instance,

$$
(2,2)\begin{bmatrix}1&2&3&0&0&0\\0&0&0&1&2&3\end{bmatrix}
=(2,4,6,2,4,6).
$$

This reduction is exact because every row lies in the span of $u$ and $v$. Real data may only approximately satisfy a low-dimensional model.

### Data Quality and Data Cleaning 数据质量与清洗

> - Noise and outliers
> - Missing values
> - Duplicate data
> - A mistake or a millionaire? [p. 22](../ADS305/W3/Lecture3%20Data%20mining%20pipeline26.pdf#page=22)

> We should always be careful not to throw out useful information. [p. 23](../ADS305/W3/Lecture3%20Data%20mining%20pipeline26.pdf#page=23)

> - Deal with compatibility issues
> - Time measurements should be brought into the same time zone.
> - Financial units should be normalized [p. 24](../ADS305/W3/Lecture3%20Data%20mining%20pipeline26.pdf#page=24)

**Missing values 缺失值**

> - Ignore the data
> - **Replace with random value** · Not a good idea, but you can understand how the missing value affects the output
> - **Replace with the mean** · Relatively common practice. Should be careful for cases where this does not make sense (e.g., year of birth/death)
> - Replace with nearest neighbor value
> - Replace with cluster mean
> - Infer the value [p. 25](../ADS305/W3/Lecture3%20Data%20mining%20pipeline26.pdf#page=25)

> - Use nearest neighbor and fill in 3
> - Use cluster mean and fill in 2.5
> - The last column is twice the first one: fill in 5
> - Linear interpolation [p. 26](../ADS305/W3/Lecture3%20Data%20mining%20pipeline26.pdf#page=26)

**Too good or too bad to be true 结果异常时先检查数据**

> When using the data, we should be careful of cases where our results are too good to be true, or too bad to be true [p. 28](../ADS305/W3/Lecture3%20Data%20mining%20pipeline26.pdf#page=28)

> The attribute Fined is the same as the class label we want to predict [p. 29](../ADS305/W3/Lecture3%20Data%20mining%20pipeline26.pdf#page=29)

> The ids for the class labels are not aligned with the ids of the data [p. 30](../ADS305/W3/Lecture3%20Data%20mining%20pipeline26.pdf#page=30)

第 29 页把答案 Fined 当成了输入，导致指标虚高。第 30 页的标签与记录 ID 错位，正确的预测也可能被判错。

| Defect                 | Question to ask before modifying the record                                                               |
| ------------------------ | ----------------------------------------------------------------------------------------------------------- |
| Noise                  | Is the value a noisy measurement or an actual sudden change?                                              |
| Incompatible values    | Do sources use the same units, spelling, date formats and definitions?                                    |
| Missing value          | Did the event fail to occur, or was it never recorded?                                                    |
| Outlier                | Can a separate instrument log confirm an error? Could this be the event of interest?                      |
| Suspicious performance | Is a target copied into a feature, a column misaligned or the same person represented in both partitions? |

每项清洗决定都可能改变研究对象。极端交易有可能正是要寻找的欺诈，删除前要查证。

### Feature Extraction · TF-IDF 特征提取

> - Collect all reviews for the top-10 most reviewed restaurants in NY in Yelp
> - Feature extraction: Find few terms that best describe the restaurants. [p. 35](../ADS305/W3/Lecture3%20Data%20mining%20pipeline26.pdf#page=35)

> - Each review is a long string. We need to transform it into words
> - “normalize” the data (remove punctuation, make into lower case, clear white spaces, other?)
> - Break into words
> - Some times we can break into n-grams, or combinations of words. [p. 38](../ADS305/W3/Lecture3%20Data%20mining%20pipeline26.pdf#page=38)

> Most frequent words are stop words [p. 40](../ADS305/W3/Lecture3%20Data%20mining%20pipeline26.pdf#page=40)

#### Document Frequency and Inverse Document Frequency 文档频率与逆文档频率

> - Important words are the frequent words that are unique to the document (differentiating) compared to the rest of the collection
> - All reviews use the word “like”. This is not interesting
> - We want the words that characterize the specific restaurant [p. 44](../ADS305/W3/Lecture3%20Data%20mining%20pipeline26.pdf#page=44)

> - Document Frequency $DF(w)$: fraction of documents that contain word $w$.
> - $D(w)$: num of docs that contain word $w$
> - $D$: total number of documents [p. 44](../ADS305/W3/Lecture3%20Data%20mining%20pipeline26.pdf#page=44)

$$
DF(w)=\frac{D(w)}{D},\qquad IDF(w)=\log\left(\frac{1}{DF(w)}\right)=\log\frac{D}{D(w)}.
$$

第 44 页的 **$D(w)$ 是篇数，$DF(w)$ 是比例**。若某词只出现在一篇文档中，$IDF(w)=\log D$。若每一篇都出现，$IDF(w)=0$。

> The words that are best for describing a document are the ones that are **important for the document**, but also **unique to the document**. [p. 45](../ADS305/W3/Lecture3%20Data%20mining%20pipeline26.pdf#page=45)

**$TF(w,d)$ · term frequency**

> - Number of times that the word appears in the document
> - Natural measure of importance of the word for the document [p. 45](../ADS305/W3/Lecture3%20Data%20mining%20pipeline26.pdf#page=45)

**$IDF(w)$ · inverse document frequency**

> Natural measure of the uniqueness of the word w [p. 45](../ADS305/W3/Lecture3%20Data%20mining%20pipeline26.pdf#page=45)

$$
\mathrm{TF\text{-}IDF}(w,d)=TF(w,d)\times IDF(w).
$$

> - TF-IDF takes care of stop words as well
> - Important: **IDF is collection-dependent!**
> - For some other corpus the words get, like, eat, may be important [p. 47](../ADS305/W3/Lecture3%20Data%20mining%20pipeline26.pdf#page=47)

本讲用出现次数作 TF。L7 与 L11 也用归一化的词频。用题目给定的定义，先判断收集了哪些文档，再决定分母和分子。

#### Word and Document Representations 词与文档表示

> - Recent trend: Use **word embeddings**
> - Map every word into a multidimensional vector
> - Use the notion of context: the words that surround a word in a phrase
> - Similar words appear in similar contexts
> - Similar words should be mapped to close-by vectors
> - Example: words “movie” and “film” [p. 49](../ADS305/W3/Lecture3%20Data%20mining%20pipeline26.pdf#page=49)

> - **CBOW**: Learn an embedding for words so that given the context you can predict the missing word
> - **Skip-Gram**: Learn an embedding for words such that given a word you can predict the context [p. 50](../ADS305/W3/Lecture3%20Data%20mining%20pipeline26.pdf#page=50)

### Column Normalization 按列归一化

> - In this data, different attributes take very different range of values.
> - For distance/similarity the small values will disappear
> - We need to make them comparable [p. 53](../ADS305/W3/Lecture3%20Data%20mining%20pipeline26.pdf#page=53)

> Divide (the values of a column) by the maximum value for each attribute [p. 54](../ADS305/W3/Lecture3%20Data%20mining%20pipeline26.pdf#page=54)

> Subtract the minimum value and divide by the difference of the maximum value and minimum value for each attribute [p. 55](../ADS305/W3/Lecture3%20Data%20mining%20pipeline26.pdf#page=55)

> - Subtract the mean value for each column – centering of features
> - All columns have mean zero [p. 56](../ADS305/W3/Lecture3%20Data%20mining%20pipeline26.pdf#page=56)

> - Divide with the length of the centered column vector
> - All columns are unit vectors [p. 57](../ADS305/W3/Lecture3%20Data%20mining%20pipeline26.pdf#page=57)

**Formula comparison 公式对照** · 前四行对应课件第 54–57 页，最后一行补充 standardization，方便区分单位长度与单位方差。

| Operation                       | Formula                                    | What changes?                                                         |
| --------------------------------- | -------------------------------------------- | ----------------------------------------------------------------------- |
| Divide by maximum               | $x_i/\max_j x_j$                           | The largest positive value becomes one.                               |
| Min–max                        | $(x_i-x_{\min})/(x_{\max}-x_{\min})$       | Training endpoints become zero and one.                               |
| Centre                          | $x_i-\bar x$                               | The transformed mean is zero.                                         |
| Centre and scale to unit length | $(x_i-\bar x)/\sqrt{\sum_j(x_j-\bar x)^2}$ | The entire centred column has Euclidean norm one.                     |
| Standardize                     | $(x_i-\bar x)/\sigma$                      | The transformed column has unit variance under the chosen convention. |

The denominator of the unit-length transform equals $\sqrt n\,\sigma$ when $\sigma$ is the population standard deviation. Check for a zero denominator before dividing.

**Worked check, pp. 53–57.** The humidity column is $(0.8,0.5,0.3)$ and pressure is $(90,80,95)$. Min–max scaling gives

$$
h'_2=\frac{0.5-0.3}{0.8-0.3}=0.4,\qquad
p'_1=\frac{90-80}{95-80}=\frac23.
$$

第 55 页表内分别印为 $0.6$ 和 $0.33$，按同页公式重算应为 $0.4$ 和 $2/3$。每一列都用自己的最大、最小值。只除以最大值时，还要留意该列是否有负数、最大值是否为零。

### Row Normalization 按行归一化

> - Are these documents similar?
> - Divide by the sum of values for each document (row in the matrix)
> - Transform a vector into a distribution* [p. 59](../ADS305/W3/Lecture3%20Data%20mining%20pipeline26.pdf#page=59)

> - Do these two users rate movies in a similar way?
> - Subtract the mean value for each user (row) – centering of data
> - Captures the deviation from the average behavior [p. 61](../ADS305/W3/Lecture3%20Data%20mining%20pipeline26.pdf#page=61)

> - What if we want to transform the score into a probability that the user will visit the restaurant again
> - Different from “probability that the user will select one among the three”. [p. 62](../ADS305/W3/Lecture3%20Data%20mining%20pipeline26.pdf#page=62)

- Word counts $(28,50,22)$ and $(12,25,13)$ become relative frequencies $(0.28,0.50,0.22)$ and $(0.24,0.50,0.26)$ after division by their row totals.
- Ratings $(1,2,3)$ and $(2,3,4)$ become the same pattern $(-1,0,1)$ after subtracting each user's mean.
- Dividing a rating by the user's highest rating forces at least one result to equal one. This does not establish a probability of returning to that restaurant.

<a id="quiz-w3-l3"></a>

### Self-check 补充自测 · Fitting a Transformation · 变换参数的来源

A model must predict future visits. Where should its imputation and scaling statistics come from? The historical range is 10 to 50. What min–max value should a future observation of 60 receive if clipping is disabled?

<details><summary>Show answer · 展开答案与中文提示</summary>

Fit the imputer and scaler on the training period. Apply the saved parameters to later observations. In cross-validation, repeat the fit inside each training fold. Here the value is $(60-10)/(50-10)=1.25$. Updating the maximum to 60 would use future information and change the coordinates of earlier points.

训练范围只约束训练样本。测试值可以超出 $[0,1]$，先检查变换所用的上下界。

</details>

<a id="w4-l4"></a>

## L4 Get the Data 网页数据收集

[Lecture slides](../ADS305/W4/202603_Web_Scraping.pdf) · [逐页译文](../ADS305/W4/L4.md) · [Self-check](#quiz-w4-l4) · [Contents](#contents)

### What Is Web Scraping? 网页数据收集

> - the process of extracting information from the web
> - automate, rerun the process [p. 4](../ADS305/W4/202603_Web_Scraping.pdf#page=4)

> - Identify your target website
> - Extract info from the web
> - Store it in a structured format / database [p. 5](../ADS305/W4/202603_Web_Scraping.pdf#page=5)

#### Things to Consider Before You Scrape 抓取前的三个问题

> - Can I get the data in an easier way?
> - Is the data already available somewhere? [p. 6](../ADS305/W4/202603_Web_Scraping.pdf#page=6)

> - Can this website be scraped, **technically**?
> - Any restrictions, e.g. CAPTCHAS (“I’m not a robot” test)? Any rules to follow, e.g. no. of requests per min?
> - Can this website be scraped, **legally**?
> - Any restrictions on copyright, or privacy issues in scraping or sharing?
> - Check “Terms of Use”, “robots.txt”, any official API available, copyright / data sharing policies. [p. 10](../ADS305/W4/202603_Web_Scraping.pdf#page=10)

#### When to Use What 怎样选工具

> - Simple static webpage → Power Query / Google Sheets
> - Static & a few webpages (w/ pagination) → Web Scraper plug-in
> - Dynamic webpage, large scale projects → Programming, API [p. 36](../ADS305/W4/202603_Web_Scraping.pdf#page=36)

> `=IMPORTHTML(url, query, index)` (table or list) [p. 18](../ADS305/W4/202603_Web_Scraping.pdf#page=18)

**Web Scraper plug-in 浏览器插件**

> 1. Create a sitemap
> 2. Add selectors
> 3. Preview data
> 4. Scrape
> 5. Refresh to check results
> 6. Export data (.csv or .xlsx) [p. 32](../ADS305/W4/202603_Web_Scraping.pdf#page=32)

### Inspect, Request, Parse 检查、请求与解析

> Inspect, download, parse, select, then extract what you need [W13 slide 16](../ADS305/W13/Slides_1_to_56_ADS305_Week13.pptx)

> STEP 1: INSPECT YOUR DATA SOURCE Explore the Website [p. 43](../ADS305/W4/202603_Web_Scraping.pdf#page=43)

> - STEP 2: SCRAPE HTML CONTENT FROM A PAGE
> - This code issues an HTTP GET request to the given URL. It retrieves the HTML data that the server sends back and stores that data in a Python object. [p. 45](../ADS305/W4/202603_Web_Scraping.pdf#page=45)

> STEP 3: PARSE HTML CODE WITH BEAUTIFUL SOUP [p. 46](../ADS305/W4/202603_Web_Scraping.pdf#page=46)

The browser can execute JavaScript after the initial response arrives. A parser working on downloaded HTML sees only the content provided to it. Before debugging a selector, check that the returned HTML actually contains the requested element.

#### HTML · Structure of a Webpage 网页层次

> **Hierarchy** · Like family tree, e.g. `<div>` Parent → `<p>` Child [p. 20](../ADS305/W4/202603_Web_Scraping.pdf#page=20)

> - **Attributes**
> - `<class = “...”>`
> - `<id = “...”>`
> - `<href = “...”>` [p. 21](../ADS305/W4/202603_Web_Scraping.pdf#page=21)

A tag names the element. Attributes such as `id`, `class` and `href` are metadata on that element. Text is found inside it.

第 21 页列出属性名。实际 HTML 里它们写在开始标签内，如 `<a class="job" href="/apply/101">`。

#### Find Elements by ID and HTML Class Name 根据 ID 和类名查找

> - The element you’re looking for is a `<div>` with an `id` attribute that has the value `"ResultsContainer"`.
> - Beautiful Soup allows you to find that specific HTML element by its ID:
> - `results = soup.find(id="ResultsContainer")` [p. 47](../ADS305/W4/202603_Web_Scraping.pdf#page=47)

> - `## all a tags`
> - `soup.findAll('a')`
> - `## first a`
> - `soup.find('a')` [p. 48](../ADS305/W4/202603_Web_Scraping.pdf#page=48)

> You’ve seen that every job posting is wrapped in a `<div>` element with the class `card-content`. [p. 49](../ADS305/W4/202603_Web_Scraping.pdf#page=49)

> - `job_elements = results.find_all("div", class_="card-content")`
> - Here, you call `.find_all()` on a Beautiful Soup object, which returns an iterable containing all the HTML for all the job listings displayed on that page. [p. 49](../ADS305/W4/202603_Web_Scraping.pdf#page=49)

> - `for job_element in job_elements:`
> - `title_element = job_element.find("h2", class_="title")`
> - `company_element = job_element.find("h3", class_="company")`
> - `location_element = job_element.find("p", class_="location")` [p. 50](../ADS305/W4/202603_Web_Scraping.pdf#page=50)

第 48 页用 `findAll`，第 49 页用 `find_all`。两处都取全部匹配项。第 50 页的三次 `find` 都在当前 `job_element` 内执行，标题、公司、地点才会来自同一条记录。

#### Find Elements and Extract Attributes 查找元素与提取属性

> - Select elements with `find` (first match) or `find_all` (every match), by tag, `id=`, `class_=` or text; then extract `.text`, attributes, or move to `.parent`.
> - `class_` has an underscore because `class` is a Python keyword: a favourite blank. [W13 slide 16](../ADS305/W13/Slides_1_to_56_ADS305_Week13.pptx)

**Worked example 补充示例** · 先跟踪标签，再看每个表达式返回什么类型。

```html
<article class="book">
  <h2 class="title"> Data Science from Scratch </h2>
  <span class="price">£18.50</span>
  <a href="/books/42">Details</a>
</article>
```

| Expression                                | Result and type                                                                   |
| ------------------------------------------- | ----------------------------------------------------------------------------------- |
| `soup.find("article", class_="book")`     | The first matching tag or `None`                                                  |
| `soup.find_all("article", class_="book")` | An iterable collection of all matching tags, possibly empty                       |
| `book.find("h2").text.strip()`            | A string with surrounding whitespace removed                                      |
| `book.find("a")["href"]`                  | The value of the link attribute, here `"/books/42"`                               |
| `link.parent`                             | The direct parent tag of the link                                                 |
| `float(price.text.strip()[1:])`           | A floating-point number, given the single leading currency symbol in this example |

先问当前变量是什么类型。循环之前通常得到一组元素，进入循环后一次只处理一个标签。取出字符串后，才能做去空格、切片与数值转换。

> A bookshop’s search page returns the HTML below. The program should print the title and price of every book (not adverts) that costs less than £20. Fill in the ten numbered blanks. Each blank is worth 1 mark. [W12 p. 24](../ADS305/W12/ADS305-Lecture12-booklet-COMPLETE.pdf#page=24)

### Worked Example · Selecting Books under £20 逐步跟踪

The following offline example adapts the HTML question in L12. It adds a missing-price case so the result can be checked without contacting a website.

```python
from bs4 import BeautifulSoup

html = """
<div id="results">
  <article class="book"><h2> Data Science from Scratch </h2><span>£18.50</span></article>
  <article class="book"><h2>Python for Data Analysis</h2><span>£34.99</span></article>
  <article class="book"><h2>Naked Statistics</h2><span>£9.99</span></article>
  <article class="ad"><h2>Sponsored</h2><span>£5.00</span></article>
  <article class="book"><h2>Price pending</h2></article>
</div>
"""
soup = BeautifulSoup(html, "html.parser")
results = soup.find(id="results")
rows = []
for book in results.find_all("article", class_="book"):
    title, price = book.find("h2"), book.find("span")
    if title is None or price is None:
        continue
    value = float(price.text.strip()[1:])
    if value < 20:
        rows.append((title.text.strip(), value))
```

**1. Select a record.** The parent selector finds four books. It excludes the sponsored article even though the advertised price passes the numeric test.

**2. Convert the price.** For the first item, the transformation is `"£18.50" → "18.50" → 18.5`. Comparing strings would place `"9.99"` after `"20"` in lexicographic order.

**3. Keep fields aligned.** Extract the title and price inside the same book. The missing span is detected before reading its text. Separate global title and price lists could silently pair a title with the next book's price.

**4. Check the output.**

```text
[('Data Science from Scratch', 18.5), ('Naked Statistics', 9.99)]
```

### Access Parent Elements 提取链接与父元素

> - You know that job titles in the page are kept within `<h2>` elements. To filter for only specific jobs, you can use the `string` argument:
> - `python_jobs = results.find_all("h2", string="Python")` [p. 51](../ADS305/W4/202603_Web_Scraping.pdf#page=51)

> - With this information in mind, you can now use the elements in `python_jobs` and fetch their great-grandparent elements instead to get access to all the information you want:
> - `python_jobs = results.find_all("h2", string=lambda text: "python" in text.lower())`
> - `python_job_elements = [h2_element.parent.parent.parent for h2_element in python_jobs]` [p. 52](../ADS305/W4/202603_Web_Scraping.pdf#page=52)

第 51 页的 `string="Python"` 要求整个文本相等，无法匹配图中的 `Senior Python Developer`。第 52 页先转为小写再检查是否包含 `python`，然后按这一页的 HTML 结构向上找三层。

> - Start by fetching all the `<a>` elements in a job card. Then, extract the value of their `href` attributes using square-bracket notation:
> - `links = job_element.find_all("a")`
> - `link_url = link["href"]` [p. 53](../ADS305/W4/202603_Web_Scraping.pdf#page=53)

**L12 · Job board 职位列表题**

> A job board lists jobs as below. The program should print, for every link whose text contains “Apply”, the job’s role and the link’s full address. Fill in the ten numbered blanks (1 mark each). [W12 p. 27](../ADS305/W12/ADS305-Lecture12-booklet-COMPLETE.pdf#page=27)

> `BASE = "https://jobs.example.com"` [W12 p. 27](../ADS305/W12/ADS305-Lecture12-booklet-COMPLETE.pdf#page=27)

> `print(role, BASE + link[___(9)___])` [W12 p. 28](../ADS305/W12/ADS305-Lecture12-booklet-COMPLETE.pdf#page=28)

In the job-board exercise, an `a` tag holds the action and its address. The role sits in a sibling `span` inside the same `li`. Starting at a link, test whether `"Apply" in link.text`, move to `link.parent`, then find the role within that parent.

**核对完整输出** · 第 9 空填 `"href"`。相对路径前要加题干里的 `BASE`，只有 `Apply now` 通过筛选。

```text
Data Analyst https://jobs.example.com/apply/101
ML Engineer https://jobs.example.com/apply/102
```

如果页面上有十个职位，直接从整个文档找第一个 `span` 会让每个申请链接都配上同一职位。回到当前链接的父节点，查找范围才与当前记录一致。

### Pagination and Validation 分页与核查

> - A course catalogue is split over three pages, `https://courses.example.com/list?page=1` to `page=3`. Each course title is an `<h3>` inside `<li class="item">`.
> - Page 1 lists “Python Basics”, “Excel Skills” and “Python for Finance”; page 2 lists “Statistics I” and “Advanced Python”; page 3 lists “Data Ethics”.
> - The program should collect every title containing “Python”. [W12 p. 30](../ADS305/W12/ADS305-Lecture12-booklet-COMPLETE.pdf#page=30)

A three-page catalogue numbered 1, 2, 3 requires `range(1, 4)`. Construct the page-specific URL inside the loop, parse each returned page and append matching titles to a list initialized **before** the loop.

| Failure                                | Observable symptom                                          | Check                                                                   |
| ---------------------------------------- | ------------------------------------------------------------- | ------------------------------------------------------------------------- |
| Initialize the list inside the loop    | Only the final page survives.                               | Trace its length after every page.                                      |
| Use an exclusive stop of 3             | Page 3 is skipped.                                          | Print or inspect the page numbers.                                      |
| Select every article                   | Ads enter the results.                                      | Check the enclosing class.                                              |
| Take text instead of an attribute      | The result says “Apply now” in place of the link address. | Inspect the anchor's `href`.                                            |
| Assume generated code matches the site | A program can succeed with zero or incorrect matches.       | Compare several extracted records and counts against the supplied HTML. |

### Web Scraping with AI 与 AI 一起调试

> - Describe your goal, as specific as possible
> - Specify the needed information
> - Specify any libraries to use, if applicable
> - Mention the desired output format [p. 55](../ADS305/W4/202603_Web_Scraping.pdf#page=55)

> - AI tools may not be able to generate fully correct code on the first attempt. It's usually a process of constantly refining questions to get better answers.
> - Errors are usually caused by wrong class or id. In such cases, we still need to inspect the HTML, copy the HTML of one example element, and feed to AI to give it some “hints”. [p. 59](../ADS305/W4/202603_Web_Scraping.pdf#page=59)

发给工具的示例只需包含一条能代表页面结构的记录。核对选中的字段、返回类型和样本输出。

<a id="quiz-w4-l4"></a>

### Self-check 补充自测 · A Missing Price · 字段错位

Three book cards have titles A, B and C. Only A and C have prices, £18 and £9 respectively. A parser collects all titles in one list and all prices in another, then pairs the lists by position. What goes wrong, and which records should survive the £20 filter?

<details><summary>Show answer · 展开答案与中文提示</summary>

Pairing by position returns A at £18 and B at £9, losing C. Iterate over each book card, look for its own title and price, and handle an absent price inside that card. Comparing the two available numeric values with 20 keeps A at £18 and C at £9.

以一张卡片为一条记录。只检查输出行数抓不到这个错误，因为错误版本也恰好返回了两行。

</details>

<a id="w5-l5"></a>

## L5 Data Visualization 数据可视化

[Lecture slides](../ADS305/W5/Lecture5%20Data%20Visualization.pdf) · [逐页译文](../ADS305/W5/L5.md) · [Self-check](#quiz-w5-l5) · [Contents](#contents)

### Visualization Motivation 为什么要画图

> The following four data sets comprise the **Anscombe’s Quartet**; all four sets of data have **identical simple summary statistics**. [p. 3](../ADS305/W5/Lecture5%20Data%20Visualization.pdf#page=3)

> Summary statistics clearly don’t tell the story of how they differ. But a picture can be worth a thousand words: [p. 4](../ADS305/W5/Lecture5%20Data%20Visualization.pdf#page=4)

![Four data sets with similar summary statistics and different patterns](../ADS305/W5/image/L5/zh-p04.jpg)

| Panel | What the points show                           | What to investigate                                            |
| ------- | ------------------------------------------------ | ---------------------------------------------------------------- |
| I     | A roughly linear cloud                         | Check the residual spread around the line.                     |
| II    | A curved pattern                               | The slope averages over different parts of a curve.            |
| III   | One point far above the trend                  | Check the observation and compare the fit with and without it. |
| IV    | Nearly constant $x$ except for one observation | One high-leverage point largely determines the slope.          |

图中四组数据的均值、方差、相关系数和回归直线在常用精度下几乎一样。读图时要分清 **outlier** 与 **leverage**。纵向残差特别大，说明在给定 $x$ 下这个 $y$ 很意外。$x$ 远离其他点，即使自身残差小，也可能大幅影响拟合直线。

> - If I tell you that the average score for Homework 0 was: 7.64 last year, what does that suggest?
> - And what does the graph suggest? [p. 5](../ADS305/W5/Lecture5%20Data%20Visualization.pdf#page=5)

作业均分 7.64 能说明整体水平，却看不出 0 分处有一根很高的柱。先确认 0 分代表真实得分、缺交还是系统编码，再决定怎样分析。直接删掉 0 分会改变研究对象。

> - Visualizations help us to analyze and explore the data.
> - Identify hidden patterns and trends
> - Formulate/test hypotheses
> - Communicate any modeling results
> - Present information and ideas succinctly
> - Provide evidence and support
> - Influence and persuade
> - Determine the next step in analysis/modeling [p. 6](../ADS305/W5/Lecture5%20Data%20Visualization.pdf#page=6)

### Principles of Visualizations · Edward Tufte 图形设计原则

> 1. Maximize data to ink ratio: show the data
> 2. Don’t lie with scale (Lie Factor) [p. 8](../ADS305/W5/Lecture5%20Data%20Visualization.pdf#page=8)

> 3. Minimize chart-junk: show data variation, not design variation
> 4. Clear, detailed and thorough labeling [p. 10](../ADS305/W5/Lecture5%20Data%20Visualization.pdf#page=10)

读图时逐项检查数据是否突出、刻度是否放大变化、装饰是否干扰比较、标签是否交代单位和范围。

#### Lie Factor 图形夸大程度

$$
\text{Lie factor}=
\frac{\text{relative size of the effect shown in the graphic}}
{\text{relative size of the effect in the data}}.
$$

**Worked example 补充例题.** Values rise from 100 to 110. Bars drawn from 90 have visible heights 10 and 20. The relative change in the data is $10/100=10\%$. The relative change in visible height is $10/10=100\%$. The lie factor is $1/0.1=10$.

柱形图用长度表达数值，零点对长度比较尤其重要。折线图若要展示很小的波动，可以明确标出较窄的纵轴范围，并说明实际变化量。

### Types of Visualizations 根据问题选图

> What do you want your visualization to show about your data? [p. 12](../ADS305/W5/Lecture5%20Data%20Visualization.pdf#page=12)

> - **Distribution**: how a variable or variables in the dataset distribute over a range of possible values.
> - **Relationship**: how the values of multiple variables in the dataset relate
> - **Composition**: how a part of your data compares to the whole. [p. 12](../ADS305/W5/Lecture5%20Data%20Visualization.pdf#page=12)

> - These are used to compare the magnitude of values to each other and to easily identify the lowest or highest values in the data.
> - If you want to compare values over time, line or bar charts are often the best option. [p. 24](../ADS305/W5/Lecture5%20Data%20Visualization.pdf#page=24)

**Chart selection · Hubway 补充应用** · 把 L1 的问题换成具体的图。

| Question                                                      | Graphic                       | Reason                                                    |
| --------------------------------------------------------------- | ------------------------------- | ----------------------------------------------------------- |
| Distribution · How long do riders travel?                    | Histogram                     | Bin intervals show concentrations, gaps and tails.        |
| Distribution by group · Do members and visitors differ?      | Side-by-side boxplots         | Compare medians, middle spreads and unusual observations. |
| Relationship · How does distance vary with time?             | Scatter plot                  | Each point preserves a pair of measurements.              |
| Comparison · Which five stations have the most departures?   | Sorted horizontal bars        | A common baseline supports comparison of lengths.         |
| Change · How did use vary over the year?                     | Line chart                    | Ordered positions preserve timing and intervals.          |
| Composition · What fraction of trips used each plan?         | 100% stacked bars             | Each period has the same total height.                    |
| Composition and volume · How did trip counts change by plan? | Ordinary stacked bars or area | Total height retains the number of trips.                 |

#### Distribution · Histograms 直方图

> By looking at the shape of the data, the user can identify features such as value range, central tendency and outliers. [p. 14](../ADS305/W5/Lecture5%20Data%20Visualization.pdf#page=14)

> - A histogram is a way to visualize how 1-dimensional data is distributed across certain values.
> - Note: Trends in histograms are **sensitive to number of bins**. [p. 15](../ADS305/W5/Lecture5%20Data%20Visualization.pdf#page=15)

直方图按数值区间分组，柱状图用于比较类别。比较两组直方图时要对齐分箱边界。

**Bin width and normalization 补充推导**

Let $n_j$ observations fall in an interval of width $w_j$, and let $n$ be the total. The following quantities answer different questions.

$$
\text{count}=n_j,\qquad
\text{relative frequency}=\frac{n_j}{n},\qquad
\text{density}=\frac{n_j}{nw_j}.
$$

For a density histogram, the **area** of the bar equals the fraction of observations in the interval. With unequal widths, comparing heights as if they were counts gives the wrong conclusion.

若两班人数不同，比较人数就用频数，比较分布形状可以用比例或密度。箱宽不同的时候，密度直方图要读面积。

#### Comparison · Boxplots 箱线图

> A boxplot is a simplified visualization to compare a quantitative variable across groups. It highlights the **range, quartiles, median and any outliers** present in a data set. [p. 26](../ADS305/W5/Lecture5%20Data%20Visualization.pdf#page=26)

> If the data do not appear to be symmetric, does each sample show the same kind of asymmetry? [p. 27](../ADS305/W5/Lecture5%20Data%20Visualization.pdf#page=27)

**Quartiles and whiskers 四分位数与须**

The box extends from the 25th percentile $Q_1$ to the 75th percentile $Q_3$. The line inside is the median $Q_2$.

$$
IQR=Q_3-Q_1,\qquad
L=Q_1-1.5IQR,\qquad U=Q_3+1.5IQR.
$$

The usual whiskers extend to the most extreme **observed** values within these fences. Points outside the fences are displayed separately.

**Worked example 补充例题.** The sorted sample is $2,4,5,6,8,9,10,28$. Use the median of each half to obtain the quartiles.

1. $Q_1=(4+5)/2=4.5$, $Q_2=(6+8)/2=7$, $Q_3=(9+10)/2=9.5$.
2. $IQR=5$. The lower and upper fences are $-3$ and $17$.
3. The whiskers end at $2$ and $10$. The value $28$ is flagged for inspection.

上下界是判定标准，须端仍应落在真实观测上。右偏指长尾向右延伸。仅有一枚高值还不足以判断整个总体的分布。

#### Relationship · Scatter Plots and Bubble Charts 散点图与气泡图

> - A scatter plot is a way to visualize how multi-dimensional data are distributed across certain values.
> - A scatter plot is also a way to visualize the relationship between two different attributes of multi-dimensional data. [p. 16](../ADS305/W5/Lecture5%20Data%20Visualization.pdf#page=16)

> - They are used to find correlations, outliers, and clusters in your data.
> - While the human eye can only appreciate three dimensions together, you can visualize additional variables by mapping them to the **size, color or shape** of your data points. [p. 18](../ADS305/W5/Lecture5%20Data%20Visualization.pdf#page=18)

> - For 3D data, color coding a categorical attribute can be “effective”
> - This visualizes a set of Iris measurements. The variables are: petal length, sepal length, Iris type (setosa, versicolor, virginica). [p. 19](../ADS305/W5/Lecture5%20Data%20Visualization.pdf#page=19)

> For 3D data, a quantitative attribute can be encoded by size in a bubble chart. [p. 21](../ADS305/W5/Lecture5%20Data%20Visualization.pdf#page=21)

> Relationships may be easier to spot by producing multiple plots of lower dimensionality. [p. 22](../ADS305/W5/Lecture5%20Data%20Visualization.pdf#page=22)

Iris 图用两轴表示 petal length 和 sepal length，用颜色区分品种。若气泡面积代表成本，半径翻倍就意味着面积变为四倍。维度过多时，可画多张二维图并统一颜色与坐标尺度。

#### Composition · Pie Chart and Stacked Area Graph 构成关系

> - A pie chart is a way to visualize the static composition (aka, distribution) of a variable (or single group).
> - Pie charts are often frowned upon (and bar charts are used instead). Why? [p. 30](../ADS305/W5/Lecture5%20Data%20Visualization.pdf#page=30)

> A stacked area graph is a way to visualize the composition of a group as it changes over time (or some other quantitative variable). This shows [p. 31](../ADS305/W5/Lecture5%20Data%20Visualization.pdf#page=31)

饼图适合表示一个时点的构成。当各份额相近时，共同基线上的长度通常比角度更容易比较。堆积面积图还能展示构成随时间的变化。

#### An Example · Bacteria and Drugs 分组前后

> A bar graph showing resistance of each bacteria to each drug: What do you notice? [p. 36](../ADS305/W5/Lecture5%20Data%20Visualization.pdf#page=36)

> Bar graph showing resistance of each bacteria to each drug (grouped by Group Number): Now what do you notice? [p. 37](../ADS305/W5/Lecture5%20Data%20Visualization.pdf#page=37)

The final lecture example rearranges the same four rows by group. The two large values in the third measurement then appear together. The recorded negative value is a reason to check the measurement definition before applying a logarithm.

<a id="quiz-w5-l5"></a>

### Self-check 补充自测 · Reading a Scatter Plot · 杠杆点

In panel IV of Anscombe’s quartet, almost every point has the same horizontal coordinate. Suppose the single point far to the right is removed. What happens to the fitted slope?

<details><summary>Show answer · 展开答案与中文提示</summary>

All remaining observations have the same $x$. The least-squares slope divides by $\sum_i(x_i-\bar x)^2=0$, so a separate slope and intercept cannot be identified. The isolated point gave the original regression almost all of its information about horizontal variation.

远离其余横坐标的点可以决定斜率，即使它到拟合直线的纵向距离很小。删点之后不能把“斜率无法确定”写成“斜率为 0”。

</details>

<a id="w6-l6"></a>

## L6 Infrastructure that supports Big Data processing 大数据处理基础设施

[Lecture slides](../ADS305/W6/Lecture6-Infrastructure%20that%20supports%20Big%20Data%20processing.pdf) · [逐页译文](../ADS305/W6/L6.md) · [Self-check](#quiz-w6-l6) · [Contents](#contents)

### Large-Scale Computing 大规模计算

#### Cluster Architecture 集群结构

> - Each rack contains 16-64 nodes
> - 1 Gbps between any pair of nodes in a rack
> - 2-10 Gbps backbone between racks [p. 5](../ADS305/W6/Lecture6-Infrastructure%20that%20supports%20Big%20Data%20processing.pdf#page=5)

第 5 页给的是示意集群。跨机架的数据共享主干带宽，解释了后面为什么尽量让计算靠近数据。

#### Large-Scale Computing 机器故障

> - How do you distribute computation?
> - How can we make it easy to write distributed programs? [p. 6](../ADS305/W6/Lecture6-Infrastructure%20that%20supports%20Big%20Data%20processing.pdf#page=6)

> - One server may stay up 3 years (1,000 days)
> - If you have 1,000 servers, expect to lose 1/day
> - With 1M machines 1,000 machines fail every day! [p. 6](../ADS305/W6/Lecture6-Infrastructure%20that%20supports%20Big%20Data%20processing.pdf#page=6)

按课件的估算，$N$ 台机器的每日预期故障数为

$$
E[\text{daily failures}]\approx \frac{N}{1000}.
$$

> - Copying data over a network takes time
> - **Bring computation to data**
> - **Store files multiple times for reliability**
> - Google: GFS. Hadoop: HDFS [p. 7](../ADS305/W6/Lecture6-Infrastructure%20that%20supports%20Big%20Data%20processing.pdf#page=7)

两条设计原则分别应对不同问题。让计算靠近数据能减少网络传输，多副本存储能在机器失效时保留可读的数据。

### Distributed File System 分布式文件系统

> - If nodes fail, how to store data persistently?
> - Huge files (100s of GB to TB)
> - Data is rarely updated in place
> - Reads and appends are common
> - **Distributed File System**
> - Provides global file namespace [p. 8](../ADS305/W6/Lecture6-Infrastructure%20that%20supports%20Big%20Data%20processing.pdf#page=8)

**Chunk servers 分块服务器**

> - File is split into contiguous chunks
> - Typically each chunk is 16-64MB
> - Each chunk replicated (usually 2x or 3x)
> - Try to keep replicas in different racks [p. 9](../ADS305/W6/Lecture6-Infrastructure%20that%20supports%20Big%20Data%20processing.pdf#page=9)

**Master node 主节点**

> - a.k.a. Name Node in Hadoop’s HDFS
> - Stores metadata about where files are stored
> - Might be replicated [p. 9](../ADS305/W6/Lecture6-Infrastructure%20that%20supports%20Big%20Data%20processing.pdf#page=9)

**Client library for file access 客户端库**

> Talks to master to find chunk servers Connects **directly** to chunk servers to access data [p. 9](../ADS305/W6/Lecture6-Infrastructure%20that%20supports%20Big%20Data%20processing.pdf#page=9)

> - Data kept in “chunks” spread across machines
> - Each chunk replicated on different machines
> - Seamless recovery from disk or machine failure [p. 10](../ADS305/W6/Lecture6-Infrastructure%20that%20supports%20Big%20Data%20processing.pdf#page=10)

客户端向 master 询问位置，再连接 chunk server 读实际数据。把同一块的副本放在不同机架上，能降低同一机架故障造成全部副本丢失的风险。这里的块大小和副本数沿用第 9 页的例子。

#### Capacity Calculation 补充例题

A 150 MB file uses 64 MB blocks and a replication factor of 3. Ignore metadata and use the same units throughout.

$$
\text{blocks}=\left\lceil\frac{150}{64}\right\rceil=3,\qquad
\text{block copies}=3\times3=9.
$$

The block payloads are 64, 64 and 22 MB. Together the replicas carry $3(64+64+22)=450$ MB of file data. A map job reading the file once processes 150 MB of logical input. Reading every replica would triple the counts.

最后一块只包含剩下的 22 MB。文件块、物理副本、Map 任务是三个概念，题目只有在指定分片策略后才能确定任务数。

### MapReduce · Distributed Computing Programming Model 分布式计算模型

> - MapReduce is a style of programming designed for: Easy parallel programming
> - Invisible management of hardware and software failures
> - Easy management of very-large-scale data [p. 12](../ADS305/W6/Lecture6-Infrastructure%20that%20supports%20Big%20Data%20processing.pdf#page=12)

> - **MAP**: Read input and produces a set of key-value pairs
> - **Group by key**: Collect all pairs with same key (Hash merge, Shuffle, Sort, Partition)
> - **Reduce**: Collect all values belonging to the key and output [p. 13](../ADS305/W6/Lecture6-Infrastructure%20that%20supports%20Big%20Data%20processing.pdf#page=13)

![Map tasks, key partitioning and grouped inputs to reduce tasks](../ADS305/W6/image/L6/zh-p13.jpg)

#### 3 Steps of MapReduce 三个阶段

> - **Map:** Apply a user-written Map function to each input element
> - The output of the Map function is a set of **0, 1, or more** key-value pairs.
> - **Group by key:** Sort and shuffle
> - System sorts all the key-value pairs by key, and outputs key-(list of values) pairs
> - **Reduce:** User-written Reduce functions applied to each key-(list of values) [p. 14](../ADS305/W6/Lecture6-Infrastructure%20that%20supports%20Big%20Data%20processing.pdf#page=14)

| Stage                   | Input                               | Output                                                |
| ------------------------- | ------------------------------------- | ------------------------------------------------------- |
| Map                     | One input record $(k_1,v_1)$        | Zero, one or many intermediate pairs $(k_2,v_2)$      |
| Shuffle, sort and group | Intermediate pairs from all mappers | A key and the collection of values associated with it |
| Reduce                  | $(k_2,[v_2,\ldots])$                | Zero or more output records $(k_3,v_3)$               |

> The system, not the programmer, handles distribution and failures [W13 slide 20](../ADS305/W13/Slides_1_to_56_ADS305_Week13.pptx)

同一个中间键的值必须分到同一组。一个 reducer 可以依次处理很多组。

#### Word Counting 词频统计

> - **Provided by the programmer**
> - Only sequential reads [p. 21](../ADS305/W6/Lecture6-Infrastructure%20that%20supports%20Big%20Data%20processing.pdf#page=21)

第 21 页的 “Provided by the programmer” 分别标在 Map 和 Reduce 上方。中间的分组由系统完成。

**Word Count Using MapReduce** · 以下按 [p. 22](../ADS305/W6/Lecture6-Infrastructure%20that%20supports%20Big%20Data%20processing.pdf#page=22) 的伪代码保留参数和注释。

```text
map(key, value):
    # key: document name; value: text of the document
    for each word w in value:
        emit(w, 1)

reduce(key, values):
    # key: a word; value: an iterator over counts
    result = 0
    for each count v in values:
        result += v
    emit(key, result)
```

**Trace 补充例题.** Two input documents contain `red blue red` and `blue`.

| Operation      | Records                          |
| ---------------- | ---------------------------------- |
| Map document 1 | (red, 1), (blue, 1), (red, 1)    |
| Map document 2 | (blue, 1)                        |
| Group by word  | red → [1, 1] and blue → [1, 1] |
| Reduce         | (red, 2), (blue, 2)              |

Two input documents yield four intermediate pairs and two output rows. The sum of the final counts is four, the number of tokens. If `Red` and `red` should count together, normalize case **before** emitting the key.

#### Example · Join by Map-Reduce 购物清单中的重复项

> Design a MapReduce job that outputs grocery item (e.g., “ice cream”) as key and the count of the number of people as value (e.g., 2) who have that item on their list. [p. 23](../ADS305/W6/Lecture6-Infrastructure%20that%20supports%20Big%20Data%20processing.pdf#page=23)

> - **A Map process turns:**
> - Each input: A line from the input List File.
> - Output: The grocery item as the key and a count of 1 as the value. [p. 24](../ADS305/W6/Lecture6-Infrastructure%20that%20supports%20Big%20Data%20processing.pdf#page=24)

> - **A Reduce process turns:**
> - Each input: Key-value pairs from the mappers, where the key is a grocery item and the value is a list.
> - Output: Key-Value Pairs: The grocery item as the key and the sum of the values (count of people) as the value. [p. 24](../ADS305/W6/Lecture6-Infrastructure%20that%20supports%20Big%20Data%20processing.pdf#page=24)

Pages 23–24 show two records for Mike and ice cream. Alice and Peter each list tofu once.

| Product   | Map each record to 1 and sum | Count distinct customers |
| ----------- | -----------------------------: | -------------------------: |
| Ice cream |                            2 |                        1 |
| Tofu      |                            2 |                        2 |

第 23 页的题干问人数。第 24 页的做法对每条记录发出 1，只有每个人对同一商品最多出现一次时，求和才等于人数。Mike 的 ice cream 在图里重复了两次。

**补充解法** · To count distinct customers, emit `(product, customer)` and count distinct names per product. For a two-pass solution, deduplicate `(product, customer)` first, then emit `(product, 1)` for each distinct pair and sum by product.

#### Join by Key 补充例题

Suppose one input stores `(station_id, city)` and another stores `(station_id, trip_id)`. Emit the same station key for both and tag the values by source. For each group, associate each trip with the corresponding station information.

A key with $m$ matching rows on the left and $n$ on the right produces $mn$ rows in an ordinary inner join. Unexpected duplicates on the dimension side can therefore inflate a trip count.

### True or False 课件判断题

> - Each mapper/reducer must generate the same number of output key/value pairs as it receives on the input. (Wrong)
> - The output type of keys/values of mappers/reducers must be of the same type as their input. (Wrong)
> - The inputs to reducers are grouped by key. (True)
> - It is possible to start reducers while some mappers are still running . (Wrong) [p. 19](../ADS305/W6/Lecture6-Infrastructure%20that%20supports%20Big%20Data%20processing.pdf#page=19)

按第 19 页，四题依次为 **Wrong, Wrong, True, Wrong**。最后一句按课件的三阶段模型判断。某个键的完整聚合结果需要所有相关 Map 输出。实际执行时，中间数据的传输可以和剩余的 Map 工作重叠。

**Skew 数据倾斜** · If one key holds almost all records, a single group can dominate the running time.

**Local aggregation 局部汇总** · Partial counts can be summed again. To compute a mean, pass $(\mathrm{sum},\mathrm{count})$.

例如两台机器上分别有 1 条和 9 条记录，均值为 0 和 10。直接平均两个均值得 5，全局均值应为 $(1\times0+9\times10)/10=9$。

### Spark · Extends MapReduce 内存计算

> - Open source software (Apache Foundation)
> - Supports Java, Scala and Python
> - Key construct/idea: **Resilient Distributed Dataset (RDD)** [p. 26](../ADS305/W6/Lecture6-Infrastructure%20that%20supports%20Big%20Data%20processing.pdf#page=26)

**Hadoop** · 课件此处讨论基于磁盘的 MapReduce。

> Disk-based computation where the results of each step are written to disk. [p. 27](../ADS305/W6/Lecture6-Infrastructure%20that%20supports%20Big%20Data%20processing.pdf#page=27)

**RDD**

> - Distributed computing in memory
> - Greatly improving the speed of data processing [p. 27](../ADS305/W6/Lecture6-Infrastructure%20that%20supports%20Big%20Data%20processing.pdf#page=27)

**Example · K-means 反复使用同一批数据**

In an iterative algorithm such as K-means, every round reuses the points. Caching the transformed points can avoid repeatedly reading and parsing the input. Shuffling by cluster still has a network cost, and caching is limited by available memory.

**Storage and execution.** HDFS determines where the data live. A MapReduce job or a Spark computation determines how they are processed. Spark can read a file stored in HDFS.

<a id="quiz-w6-l6"></a>

### Self-check 补充自测 · Combining Local Means · 分布式平均值

For one station, mapper A sees two trips averaging 10 minutes. Mapper B sees eight trips averaging 25 minutes. What should each mapper emit so that a reducer can calculate the mean trip duration?

<details><summary>Show answer · 展开答案与中文提示</summary>

Emit the station key with $(20,2)$ and $(200,8)$ as the local sums and counts. The reducer adds both coordinates and returns $220/10=22$ minutes. Averaging 10 and 25 gives 17.5 minutes and gives the two-trip group the same influence as the eight-trip group.

先合并总时长和总行数，最后只除一次。直接平均两个局部均值隐含了两组样本量相同的假设。

</details>

<a id="w7-l7"></a>

## L7 Which ad earns the slot? 特征工程与降维

[Lecture slides](../ADS305/W7/ADS305-Lecture7-booklet-COMPLETE.pdf) · [逐页译文](../ADS305/W7/L7.md) · [Self-check](#quiz-w7-l7) · [Contents](#contents)

> Build the features, then cut the columns [p. 1](../ADS305/W7/ADS305-Lecture7-booklet-COMPLETE.pdf#page=1)

### A Feature Is a Column the Model Can Use 特征工程

> - Data → Features → Models
> - Features are the useful attributes for your modelling task. [p. 5](../ADS305/W7/ADS305-Lecture7-booklet-COMPLETE.pdf#page=5)

> A semantic feature has a physical meaning. An unsemantic feature does not. [p. 5](../ADS305/W7/ADS305-Lecture7-booklet-COMPLETE.pdf#page=5)

> “**Feature engineering** is the process of transforming raw data into features that better represent the underlying problem to the predictive models, resulting in improved model accuracy on unseen data.” Jason Brownlee [p. 5](../ADS305/W7/ADS305-Lecture7-booklet-COMPLETE.pdf#page=5)

#### One Row Is One Impression 一次展示对应一行

> - Each row = one instance (a user-content impression)
> - Each column = one engineered feature [p. 9](../ADS305/W7/ADS305-Lecture7-booklet-COMPLETE.pdf#page=9)

> **Label (target)** · The column the model must predict; here, `clicked`. [p. 45](../ADS305/W7/ADS305-Lecture7-booklet-COMPLETE.pdf#page=45)

| Raw field for user u18, p. 10     | Representation                                      | Reason                                                |
| ----------------------------------- | ----------------------------------------------------- | ------------------------------------------------------- |
| Tuesday 08:30 in New York         | Hour bin 2, Tuesday, weekend indicator 0            | Use local time. The interval $[8,11)$ includes 08:30. |
| Mobile                            | $(0,1,0)$ in the order desktop, mobile, tablet      | There is no natural ranking of platforms.             |
| Ad 423654                         | Earlier click-through rate $1355/18339\approx0.074$ | Estimate how the ad performed before this decision.   |
| *best running shoes for marathon* | Weight of *marathon* $\approx0.081$                 | Downweight terms common to many documents.            |
| Click recorded later              | $y=1$                                               | Use the outcome to train or evaluate the model.       |

看到时间戳，先画出预测时点。统计“过去 24 小时”时，窗口应停在本次展示之前。若点击结果有延迟，只能使用当时已知的标签。

### Min-max and Z-score Put Columns on One Scale 缩放

> Min-max scaling squeezes a column into [0, 1] by subtracting its minimum and dividing by its range. Z-scoring subtracts the mean and divides by the standard deviation, so the column ends up with mean 0 and variance 1. [p. 13](../ADS305/W7/ADS305-Lecture7-booklet-COMPLETE.pdf#page=13)

$$
x_{\text{min–max}}=\frac{x-x_{\min}}{x_{\max}-x_{\min}},
\qquad
z=\frac{x-\mu}{\sigma}.
$$

Estimate each column's parameters on the training rows. Page 12 gives ten view counts with minimum 12, maximum 2,400, mean 444.70 and population standard deviation 698.43.

| New count $x$ | Min–max calculation |         Standardization |
| --------------: | ---------------------: | ------------------------: |
|            50 |      $38/2388=0.016$ | $-394.70/698.43=-0.565$ |
|         2,400 |        $2388/2388=1$ |  $1955.30/698.43=2.800$ |
|         3,000 |    $2988/2388=1.251$ |  $2555.30/698.43=3.659$ |

> `fit` learns the minimum, maximum or mean from the training rows; `transform` then reuses those numbers on new rows. A new value outside the training range is not an error: it simply scales to a number outside [0, 1]. [p. 13](../ADS305/W7/ADS305-Lecture7-booklet-COMPLETE.pdf#page=13)

> Min-max and z-score change only the scale: the relative differences between rows, and the shape of the distribution, stay the same. Scale each feature (column), not each sample (row). [p. 13](../ADS305/W7/ADS305-Lecture7-booklet-COMPLETE.pdf#page=13)

同一列按正比例缩放，列内排序不变。多列各自缩放，会改变每列对距离的贡献，所以近邻、聚类和 PCA 的结果都可能改变。

#### Shape, Bins and Missing Values 长尾、分箱与缺失

> Taking a logarithm squeezes the huge values and spreads out the small ones. We use $\log(1+x)$ rather than $\log(x)$ so that a user with zero views gives 0 instead of an error. [p. 13](../ADS305/W7/ADS305-Lecture7-booklet-COMPLETE.pdf#page=13)

> **Equal-count (quantile) bins** · Bins cut so that each holds about the same number of rows. [p. 45](../ADS305/W7/ADS305-Lecture7-booklet-COMPLETE.pdf#page=45)

**Example** · $1,2,3,4,6,8,12,15,40,60,150,900$

- **Equal width** · Four bins hold $11,0,0,1$ users.
- **Equal count** · Cuts at $3.75,10,45$ give $3,3,3,3$ users.

> Imputation fills a missing number from the values you still have. The mean suits roughly symmetric data without outliers; the median suits skewed data because extreme values hardly move it; the mode suits categories. [p. 19](../ADS305/W7/ADS305-Lecture7-booklet-COMPLETE.pdf#page=19)

填充值从训练数据估计。若前后插值用于实时预测，还要检查后一个观测在当时是否已经出现。

### Encoding Categories 类别编码

> - **Cardinality** · The number of distinct values in a column.
> - **Hashing** · Mapping a name to one of m buckets by arithmetic on its characters.
> - **Collision (hashing)** · Two different names landing in the same bucket. [p. 45](../ADS305/W7/ADS305-Lecture7-booklet-COMPLETE.pdf#page=45)

> One-hot encoding avoids any order: desktop (1, 0, 0), mobile (0, 1, 0), tablet (0, 0, 1). [p. 22](../ADS305/W7/ADS305-Lecture7-booklet-COMPLETE.pdf#page=22)

| Method          | Information retained                                | Cost or risk                                                                                     |
| ----------------- | ----------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| One-hot         | One Boolean column per category                     | 418,295 different ad IDs would create 418,295 columns. Sparse storage reduces the cost of zeros. |
| Feature hashing | A reproducible bucket such as $h(\text{ID})\bmod B$ | Memory is bounded by $B$. Different ads can collide.                                             |
| Target encoding | An estimate of the outcome for that category        | Ads with equal rates look alike. Small samples are noisy and labels can leak.                    |

#### Replace the Category with Its CTR 点击率与平滑

> - A CTR encoding replaces each ad’s name with a single number: its clicks divided by its views.
> - For u18’s ad, 423654, that is 1,355 ÷ 18,339 = 0.074, so the model sees 0.074, not the identifier.
> - One column replaces 418,295 one-hot columns. [p. 24](../ADS305/W7/ADS305-Lecture7-booklet-COMPLETE.pdf#page=24)

> Two risks. A CTR that includes this row, or the test rows, leaks the label. Few views make a noisy CTR (next slide). [p. 24](../ADS305/W7/ADS305-Lecture7-booklet-COMPLETE.pdf#page=24)

> **Smoothing** · Pulling a rate based on few views towards the overall rate. [p. 46](../ADS305/W7/ADS305-Lecture7-booklet-COMPLETE.pdf#page=46)

Let $c$ be the observed clicks in $v$ earlier impressions, $r$ the overall historical rate and $\alpha$ the number of pseudo-impressions.

$$
\operatorname{CTR}=\frac{c}{v},\qquad
\widetilde{\operatorname{CTR}}=
\frac{c+\alpha r}{v+\alpha}
=\frac{v}{v+\alpha}\frac cv+\frac{\alpha}{v+\alpha}r
\quad (v>0).
$$

**Check your understanding · Question 2**

> An ad has 6 clicks in 80 views. All ads together have an overall CTR of $r=0.05$. Compute the raw CTR and the smoothed CTR with $\alpha=20$. In which direction did smoothing move it, and why? [p. 47](../ADS305/W7/ADS305-Lecture7-booklet-COMPLETE.pdf#page=47)

$$
\operatorname{CTR}=\frac6{80}=0.075,\qquad
\widetilde{\operatorname{CTR}}=\frac{6+20(0.05)}{80+20}
=\frac7{100}=0.070.
$$

> It moved towards the overall rate of 0.05, because a rate based on only 80 views is unreliable. [p. 47](../ADS305/W7/ADS305-Lecture7-booklet-COMPLETE.pdf#page=47)

当 $v=c=0$ 且 $\alpha>0$ 时，结果就是总体点击率 $r$。当 $v\gg\alpha$ 时，广告本身的记录占主导。

平滑解决小样本波动。一个广告只出现一行时，如果把这一行的点击也拿来编码，即使加了平滑，特征依然透露了自己的答案。

### Time, Location and Text 时间、空间与文本

> A timestamp is stored as seconds since a reference instant: Unix time counts from 00:00 UTC on 1 January 1970. [p. 27](../ADS305/W7/ADS305-Lecture7-booklet-COMPLETE.pdf#page=27)

> - The Global Positioning System (GPS) gives latitude and longitude; the haversine formula gives distance.
> - Geocoding turns an address into coordinates.
> - Speed = distance / time. A hop faster than any plane flags fraud. [p. 28](../ADS305/W7/ADS305-Lecture7-booklet-COMPLETE.pdf#page=28)

先统一时区和单位。时间间隔为零时无法计算速度。异常速度是核查线索，还要检查设备、时间戳和定位误差。跨日的 23:59 和 00:01 实际只差两分钟。

#### Two TF-IDF Conventions Give Different Numbers 两套计算约定

> Raw Text → Cleaning → Tokenising → Stop-word Removal → Stemming [p. 29](../ADS305/W7/ADS305-Lecture7-booklet-COMPLETE.pdf#page=29)

> Term frequency times inverse document frequency: a word’s weight in one text, discounted by how common it is in all texts. [p. 46](../ADS305/W7/ADS305-Lecture7-booklet-COMPLETE.pdf#page=46)

> - Collection of three titles, N = 3, “marathon” in df = 2 of them.
> - The values differ. Always use the formula the question gives. [p. 31](../ADS305/W7/ADS305-Lecture7-booklet-COMPLETE.pdf#page=31)

第 30–31 页按原始五词标题计算。记 $f_{td}$ 为词 $t$ 在文档 $d$ 内出现的次数，$df_t$ 为含该词的文档数。

| Convention              | TF                     | IDF              | Weight of *marathon*      |
| ------------------------- | ------------------------ | ------------------ | --------------------------- |
| L7                      | $f_{td}/\sum_u f_{ud}$ | $\ln(N/df_t)$    | $(1/5)\ln(3/2)=0.0811$    |
| Alternative used in L11 | $f_{td}/\max_u f_{ud}$ | $\log_2(N/df_t)$ | $(1/1)\log_2(3/2)=0.5850$ |

The word occurs in two of the three titles. Repeating it within one of those titles increases its count there but leaves $df_t$ unchanged. A term present in every title has IDF zero under these formulas.

> Embeddings will not be examined. [p. 32](../ADS305/W7/ADS305-Lecture7-booklet-COMPLETE.pdf#page=32)

这是本讲对嵌入演示的说明。计算 TF-IDF 时仍要看题目指定的 TF 分母和对数底。

### Interactions and Feature Selection 交互与选择

> An interaction occurs when the effect of one column depends on the value of another. [p. 35](../ADS305/W7/ADS305-Lecture7-booklet-COMPLETE.pdf#page=35)

$$
\hat y=b+w_1u+w_2v+w_3uv,\qquad
\frac{\partial\hat y}{\partial u}=w_1+w_3v.
$$

In the four-region exercise, cases with equal signs form one class and cases with opposite signs form the other. A single line in $(u,v)$ cannot separate the diagonally opposite regions. The sign of $uv$ separates them immediately. The model remains linear in the weights.

> Degree 2 adds $p$ squares and $p(p-1)/2$ products: 23 columns become 299. [p. 16](../ADS305/W7/ADS305-Lecture7-booklet-COMPLETE.pdf#page=16)

| Requested quantity                                   |       Formula |    $p=23$ |                    $p=300$ |
| ------------------------------------------------------ | --------------: | ----------: | ---------------------------: |
| Products of distinct pairs                           |    $p(p-1)/2$ |       253 |                     44,850 |
| Originals, squares and pair products, excluding bias | $2p+p(p-1)/2$ |       299 |                     45,450 |
| All subsets, including the empty subset              |         $2^p$ | 8,388,608 | $\approx2.04\times10^{90}$ |

> **Filter and wrapper methods** · Ways to drop weak columns: score each column alone, or train on subsets of columns and compare. [p. 45](../ADS305/W7/ADS305-Lecture7-booklet-COMPLETE.pdf#page=45)

Filter 按各列的统计量筛选。Wrapper 需要反复拟合，能比较特征一起使用时的效果。两种筛选都要放在训练折内。

### Principal Component Analysis 主成分分析

> PCA was introduced as a change of coordinates. [p. 38](../ADS305/W7/ADS305-Lecture7-booklet-COMPLETE.pdf#page=38)

> The five steps of PCA: standardise, covariance, eigenvectors, keep $m$, project [p. 40](../ADS305/W7/ADS305-Lecture7-booklet-COMPLETE.pdf#page=40)

> - **Component (principal)** · A new column built by PCA as a weighted sum of the old ones.
> - **Covariance matrix** · A table recording how each pair of columns varies together.
> - **Eigenvector, eigenvalue** · A direction, and the variance of the data along that direction. [p. 45](../ADS305/W7/ADS305-Lecture7-booklet-COMPLETE.pdf#page=45)

> - **Loadings (weights)** · The entries of $W$: how much each old column contributes to each component.
> - **Scores** · The new column values $Z=XW$ that PCA produces.
> - **Scree plot** · A plot of the variance held by each component, used to choose how many to keep. [p. 46](../ADS305/W7/ADS305-Lecture7-booklet-COMPLETE.pdf#page=46)

#### Worked steps 计算步骤

Let $X$ have $n$ rows and $p$ centred features. Standardize first when different scales should have comparable influence. The first principal direction maximizes projected variance subject to unit length.

$$
S=\frac{X^\top X}{n-1},\quad
Sv_j=\lambda_jv_j,\quad
\lambda_1\ge\cdots\ge\lambda_p\ge0.
$$

1. Learn the training means and any scales, and form the centred matrix.
2. Compute the covariance matrix $S$. Here the same sample-variance convention is used throughout.
3. Order the orthonormal eigenvectors by decreasing eigenvalue.
4. Keep $W_m=[v_1,\ldots,v_m]$ and compute the **scores** $Z=XW_m$.
5. Inspect the cumulative fraction $\sum_{j=1}^m\lambda_j/\sum_{j=1}^p\lambda_j$. For prediction, compare candidate values of $m$ on validation data.

**Example on p. 38.** Two standardized columns have correlation 0.9.

$$
S=\begin{bmatrix}1&0.9\\0.9&1\end{bmatrix},\quad
v_1=\frac1{\sqrt2}\begin{bmatrix}1\\1\end{bmatrix},\quad
v_2=\frac1{\sqrt2}\begin{bmatrix}1\\-1\end{bmatrix}.
$$

The variances are $1.9$ and $0.1$. PC1 retains $1.9/2=95\%$. For a standardized row $(2,1)$, the two scores are $3/\sqrt2$ and $1/\sqrt2$. The first records joint movement and the second records the difference.

#### Principal Component Regression 主成分回归

> Principal component analysis (new columns along the directions of greatest variance); principal component regression (regress the label on those scores, then rebuild coefficients with $\beta=W\gamma$). [p. 46](../ADS305/W7/ADS305-Lecture7-booklet-COMPLETE.pdf#page=46)

$$
\hat y=b+Z\gamma=b+XW_m\gamma=b+X\beta,
\qquad\beta=W_m\gamma.
$$

> The rebuilt coefficients are not a new model, only a different way of reading the same one: they give exactly the predictions that $\gamma$ gives on the scores. [p. 43](../ADS305/W7/ADS305-Lecture7-booklet-COMPLETE.pdf#page=43)

保留 $m$ 个方向时，原坐标下的系数必须位于这些方向张成的空间内。这里的 $X$ 仍是用于 PCA 的中心化或标准化矩阵。

#### Why 99% Can Still Fail 方差保留率的局限

In question 7, two horizontal bands at $y=2$ and $y=-2$ have the same $x$ distribution. After centring alone, the variances are approximately 400 and 4 and the covariance is near zero.

$$
\text{PC1 fraction}\approx\frac{400}{400+4}=99.01\%.
$$

> PCA maximises retained variance, not the preservation of every meaningful structure; a low-variance direction can hold the separation of interest and be lost in a one-component projection [p. 53](../ADS305/W7/ADS305-Lecture7-booklet-COMPLETE.pdf#page=53)

> Keep the second component as well, or group the original two-dimensional data with a representation that preserves the $y$ separation [p. 53](../ADS305/W7/ADS305-Lecture7-booklet-COMPLETE.pdf#page=53)

方差解释率衡量总体变化保留了多少。区分两组靠的是纵向间隔，哪怕这个方向只占约 1% 的方差，丢掉它也会失去分组依据。标准化能调整尺度，但不能保证自动选出有用方向。

### Split First, Then Fit 先划分，再拟合

> **Never fit a preprocessing step on all rows.** Scaling, imputation, bin-counting, feature selection and PCA all learn from data, so fitting them on all rows lets the test days leak into the model. [p. 44](../ADS305/W7/ADS305-Lecture7-booklet-COMPLETE.pdf#page=44)

> 1. Split by time: train on days 1–10, test on days 11–14.
> 2. Fit every transform on the training days only.
> 3. Transform both train and test with those fitted steps.
> 4. Save the fitted steps and apply them to new impressions.
> 5. Refit on a recent window as behaviour drifts. [p. 44](../ADS305/W7/ADS305-Lecture7-booklet-COMPLETE.pdf#page=44)

<a id="quiz-w7-l7"></a>

### Self-check 补充自测 · A Rare Advertisement · 低频类别平滑

Two ads have received 1 click in 1 impression and 10 clicks in 20 impressions. Smooth both rates with a prior mean of 0.05 and a prior weight of 20 impressions. Does their order change?

<details><summary>Show answer · 展开答案与中文提示</summary>

The prior contributes $20(0.05)=1$ effective click. The first ad falls from $1$ to $(1+1)/(1+20)=2/21\approx0.095$. The second falls from $0.5$ to $(10+1)/(20+20)=11/40=0.275$. The second ad now ranks first because its estimate rests on more observations.

平滑让样本很少的类别更接近总体点击率。分母加的是等效展示数，分子只加相应的等效点击数。

</details>

<a id="w8-l8"></a>

## L8 Pay the refund, or check it? 监督学习与集成

[Lecture slides](../ADS305/W8/ADS305-Lecture8-booklet-COMPLETE.pdf) · [逐页译文](../ADS305/W8/L8.md) · [Self-check](#quiz-w8-l8) · [Contents](#contents)

> Supervised learning and ensembles, on ten past refund claims [p. 1](../ADS305/W8/ADS305-Lecture8-booklet-COMPLETE.pdf#page=1)

### Tonight’s Claim · Pay It, or Send It to a Person? 退款决策

> **Supervised learning** · Learning from rows that carry their labels. [p. 36](../ADS305/W8/ADS305-Lecture8-booklet-COMPLETE.pdf#page=36)

> This is the training data: one row per claim, three features and the label. Tonight’s row is shown for reference only; it never enters a fit. [p. 6](../ADS305/W8/ADS305-Lecture8-booklet-COMPLETE.pdf#page=6)

> Deciding fake or genuine is classification; predicting a number would be regression. A model is supervised when every training row carries its label. [p. 6](../ADS305/W8/ADS305-Lecture8-booklet-COMPLETE.pdf#page=6)

The lecture gives ten inspected claims. Let $y=1$ mean a fake claim and $y=0$ mean a genuine claim. Tonight's order has value 80, an unverified phone and a regular customer account.

|   Claim | Verified | Account   | Value $x$ | Fake $y$ |
| --------: | ---------- | ----------- | ----------: | ---------: |
|       1 | Yes      | New       |       125 |        0 |
|       2 | No       | Regular   |       100 |        0 |
|       3 | No       | New       |        70 |        0 |
|       4 | Yes      | Regular   |       120 |        0 |
|       5 | No       | Returning |        95 |        1 |
|       6 | No       | Regular   |        60 |        0 |
|       7 | Yes      | Returning |       220 |        0 |
|       8 | No       | New       |        85 |        1 |
|       9 | No       | Regular   |        75 |        0 |
|      10 | No       | New       |        90 |        1 |
| Tonight | No       | Regular   |        80 |        ? |

#### Five Decisions Before the Fit 拟合前的五个决定

> 1. **Model the problem** · Classification: fake or genuine
> 2. **Extract features** · Phone verified, account type, order value (Lecture 7)
> 3. **Obtain labels** · The ten hand-checked claims; tonight’s has none
> 4. **Choose technique** · Tree, logistic, forest: by the question
> 5. **Apply at scale and check** · Score tonight’s claim; check later [p. 6](../ADS305/W8/ADS305-Lecture8-booklet-COMPLETE.pdf#page=6)

### Least Squares 最小二乘法

> Choosing the weights of a line so that the sum of squared errors (SSE) is as small as possible. [p. 35](../ADS305/W8/ADS305-Lecture8-booklet-COMPLETE.pdf#page=35)

> Assumption: Fake is associated with order value only, in a straight line. [p. 7](../ADS305/W8/ADS305-Lecture8-booklet-COMPLETE.pdf#page=7)

Choose $a,b$ to minimize the sum of squared errors, $SSE=\sum_i(y_i-a-bx_i)^2$. The required totals are

$$
n=10,\quad\sum x=1040,\quad\sum y=3,\quad
\sum x^2=126900,\quad\sum xy=95+85+90=270.
$$

$$
\begin{aligned}
b&=\frac{n\sum xy-\sum x\sum y}{n\sum x^2-(\sum x)^2}
=\frac{2700-3120}{1269000-1081600}
=-0.0022412\ldots,\\
a&=\bar y-b\bar x=0.3-104b\approx0.5331,\\
\hat y(80)&=a+80b\approx0.354.
\end{aligned}
$$

> “Linear” in linear regression means linear in the weights, not in $x$. [p. 11](../ADS305/W8/ADS305-Lecture8-booklet-COMPLETE.pdf#page=11)

At threshold 0.5 the prediction is No. Such a line can produce a score outside $[0,1]$. Adding $x^2$ permits curvature while preserving linearity in the unknown coefficients.

**Sensitivity to claim 7.** Omitting the 220-yuan genuine claim changes the slope from approximately $-0.00224$ to $-0.00088$. The prediction at 80 changes much less, from 0.354 to 0.343. This is evidence about sensitivity to the training sample. It does not establish that the record is erroneous.

### Logistic Regression 逻辑回归

> - **Logistic regression, log-odds** · A model whose linear part is the log-odds, log(p ÷ (1 − p)), turned into a probability by the sigmoid.
> - **Maximum likelihood estimation (MLE)** · Choosing the weights that make the observed labels most probable. [p. 35](../ADS305/W8/ADS305-Lecture8-booklet-COMPLETE.pdf#page=35)

> **Threshold** · The cut that turns a score or probability into a class. [p. 36](../ADS305/W8/ADS305-Lecture8-booklet-COMPLETE.pdf#page=36)

$$
z=\ln\frac{p}{1-p}=\alpha+\beta x,\qquad p=\frac{1}{1+e^{-z}}.
$$

> On order value: log-odds $0.599 - 0.0147 \times$ order; $P=0.429$ at ¥60, $0.359$ at ¥80, $0.067$ at ¥220. [p. 11](../ADS305/W8/ADS305-Lecture8-booklet-COMPLETE.pdf#page=11)

**Rounding check 补充复算** · 代入幻灯片显示的舍入系数。

$$
z=0.599-0.0147(80)=-0.577,\qquad
p=\frac{1}{1+e^{0.577}}\approx0.360.
$$

用十行数据重新拟合含截距、无正则项的逻辑回归得 $\alpha\approx0.598896$、$\beta\approx-0.0147254$，从而 $p\approx0.35913$，与课件的 0.359 一致。两种精度在阈值 0.50 下都判 No，在 0.30 下都判 Yes。

系数描述的是对数几率的变化。降阈值会让更多申请进入核查队列，真正能找出多少虚假申请，还要看独立样本上的标签。

### Support Vector Machine 支持向量机

> A classifier that keeps the separating line with the widest margin. [p. 36](../ADS305/W8/ADS305-Lecture8-booklet-COMPLETE.pdf#page=36)

> - **Margin, support vectors** · The widest empty gap between two classes; the points that touch it and fix the SVM’s line.
> - **Kernel (SVM)** · A similarity that lets an SVM act as if the points had new coordinates, without computing them. [p. 35](../ADS305/W8/ADS305-Lecture8-booklet-COMPLETE.pdf#page=35)

> A feature map gives each claim a new coordinate; an SVM kernel does this implicitly. The fakes, ¥85 to ¥95, sit between genuine claims, so no cut on order value pays only the genuine ones. [p. 14](../ADS305/W8/ADS305-Lecture8-booklet-COMPLETE.pdf#page=14)

> The constant 90 is the middle of the fake cluster, not the ¥100 limit, because a genuine claim sits at ¥100. [p. 14](../ADS305/W8/ADS305-Lecture8-booklet-COMPLETE.pdf#page=14)

**New coordinate** · $z=(x-90)^2$

|      Value | Transformed value | Interpretation                                  |
| -----------: | ------------------: | ------------------------------------------------- |
| 85, 90, 95 |         25, 0, 25 | All three fake claims are near zero.            |
|        100 |               100 | Closest genuine claim in the transformed space. |
|         80 |               100 | Tonight's unlabelled claim.                     |

The maximum-margin cut is the midpoint $(25+100)/2=62.5$. Since $100>62.5$, the prediction is No. In original units the fake region is $90-\sqrt{62.5}<x<90+\sqrt{62.5}$.

![A single cut after transforming the order value](../ADS305/W8/image/L8/zh-p14.jpg)

这道题有三个不同的数。62.5 是新坐标上的分界值，37.5 是分界线到最近一侧训练点的距离，75 是两侧支持点之间的距离。

### Decision Trees 决策树

> **Decision tree** · A model that asks yes/no questions and predicts the majority class of the leaf a row reaches. [p. 34](../ADS305/W8/ADS305-Lecture8-booklet-COMPLETE.pdf#page=34)

> - **Hunt’s algorithm** · The loop that grows a tree: choose the best question, split, and repeat on each branch.
> - **Greedy** · Keeping the best choice now without revisiting it, as a tree does with each question. [p. 35](../ADS305/W8/ADS305-Lecture8-booklet-COMPLETE.pdf#page=35)

#### Impurity · How Mixed a Node Is 节点不纯度

> Impurity is a property of a node, not of a question. A question is judged by how much it lowers impurity: the parent’s impurity minus the weighted impurity of its children, called the gain. [p. 17](../ADS305/W8/ADS305-Lecture8-booklet-COMPLETE.pdf#page=17)

> **Entropy, Gini impurity, classification error** · Three measures of how mixed a node is; all 0 on a pure node. [p. 34](../ADS305/W8/ADS305-Lecture8-booklet-COMPLETE.pdf#page=34)

> Gini is the chance that they disagree. With two classes, $G=2p(1-p)$. [p. 18](../ADS305/W8/ADS305-Lecture8-booklet-COMPLETE.pdf#page=18)

从同一个节点有放回地抽两次，观察两次的标签是否相同。令 $p$ 为节点内假申请的占比。

$$
\begin{aligned}
H(p)&=-p\log_2p-(1-p)\log_2(1-p),\\
G(p)&=1-p^2-(1-p)^2=2p(1-p),\\
E(p)&=1-\max(p,1-p)=\min(p,1-p).
\end{aligned}
$$

Use $0\log_2 0=0$. For any impurity $I$, the gain is

$$
\Delta I=I(\text{parent})-\sum_j\frac{n_j}{n}I(\text{child}_j).
$$

#### Split 1 · Is the Phone Verified? 手机验证

> Phone verified is already yes or no. Yes: claims 1, 4, 7, no fakes, impurity 0. No: claims 2, 3, 5, 6, 8, 9, 10, three fakes of seven, so p = 3/7. Entropy 0.985, Gini 0.490, error 0.429. [p. 20](../ADS305/W8/ADS305-Lecture8-booklet-COMPLETE.pdf#page=20)

| Measure              |          Parent |   Weighted children |   Gain |
| ---------------------- | ----------------: | --------------------: | -------: |
| Entropy              | $H(0.3)=0.8813$ |  $0.7H(3/7)=0.6897$ | 0.1916 |
| Gini                 |          $0.42$ | $0.7(24/49)=0.3429$ | 0.0771 |
| Classification error |          $0.30$ |     $0.7(3/7)=0.30$ |      0 |

Both children still vote genuine. Moving three genuine cases into a pure leaf improves the class proportions without changing the majority decisions. Classification error misses this improvement.

#### Split 2 · Is the Customer Regular? 常客与其他账户

Four regular customers are all genuine. Of six other customers, three are fake. The Gini gain is $0.42-(4/10)0-(6/10)(0.5)=0.12$. It exceeds the phone split's gain. Tonight's claim takes the regular branch and immediately reaches a genuine leaf.

> Growing a tree deeper always fits the training claims better, but not necessarily new claims. [p. 22](../ADS305/W8/ADS305-Lecture8-booklet-COMPLETE.pdf#page=22)

> **Overfitting, pruning** · Fitting the training rows so closely that new rows suffer; cutting a tree back to prevent it. [p. 35](../ADS305/W8/ADS305-Lecture8-booklet-COMPLETE.pdf#page=35)

深度从 1 增至 2 再增至 3，训练正确数为 7、9、10。最后一次分裂只为第 3 笔量身定制。练习第 2 题中，深度 4、10、不限的验证准确率为 82%、71%、60%，应选深度 4，并保留测试集做最终评价。

### k-Nearest Neighbours 近邻投票

> - **k-nearest neighbours (k-NN)** · Classifying a row by the vote of the k most similar training rows.
> - **Lazy learner** · A method that stores the rows and does its work only at prediction time, as k-NN does. [p. 35](../ADS305/W8/ADS305-Lecture8-booklet-COMPLETE.pdf#page=35)

> Unscaled, order value (60–220) swamps Verified (0 or 1): the nearest row to ¥80 is claim 9. [p. 23](../ADS305/W8/ADS305-Lecture8-booklet-COMPLETE.pdf#page=23)

For two feature vectors $x,z$, Euclidean distance is $\sqrt{\sum_j(x_j-z_j)^2}$ and Manhattan distance is $\sum_j|x_j-z_j|$. A classifier votes among the closest $k$ training rows. A regression model can average their responses.

On p. 23 the three nearest standardized rows have the same phone and account fields as tonight. Their distances therefore come entirely from the value column, whose training population standard deviation is $\sqrt{18740/10}\approx43.29$.

| Claim |         Distance | Fake |
| ------: | -----------------: | ------ |
|     9 |  $5/43.29=0.116$ | No   |
|     2 | $20/43.29=0.462$ | No   |
|     6 | $20/43.29=0.462$ | No   |

3-NN 得到 **No**。这里 2 和 6 号等距。把账户类型编码为 0、1、2 会引入人为顺序，独热编码可以避免这种顺序。

### Bagging, Boosting and Stacking 集成学习

> - **Bagging** · Bootstrap aggregating: models fitted on bootstrap samples and combined by an equal vote or average.
> - **Bootstrap sample** · A sample of n rows drawn with replacement from n rows, so some appear twice and some not at all. [p. 34](../ADS305/W8/ADS305-Lecture8-booklet-COMPLETE.pdf#page=34)

> **Random forest** · Bagging with trees whose splits each see a random subset of the columns. [p. 35](../ADS305/W8/ADS305-Lecture8-booklet-COMPLETE.pdf#page=35)

> A bootstrap sample draws ten claims with replacement. One possible draw is 2, 2, 5, 6, 7, 8, 8, 9, 10, 10. Claims 1, 3 and 4 are missing. Claims 2, 8 and 10 appear twice. [p. 26](../ADS305/W8/ADS305-Lecture8-booklet-COMPLETE.pdf#page=26)

> **AdaBoost** · Adaptive boosting: weak models fitted in series, each giving more weight to the rows the previous ones got wrong, combined by a weighted vote. [p. 34](../ADS305/W8/ADS305-Lecture8-booklet-COMPLETE.pdf#page=34)

> Bagging attacks variance; boosting attacks bias. On only ten rows a bagged vote dilutes one odd sample, while a long boosting sequence can chase individual mistakes and overfit. [p. 30](../ADS305/W8/ADS305-Lecture8-booklet-COMPLETE.pdf#page=30)

**Bias and variance 偏差与方差**

> **Bias (of a model)** · Error from a model too simple for the pattern; not the intercept of a line. [p. 34](../ADS305/W8/ADS305-Lecture8-booklet-COMPLETE.pdf#page=34)

> **Variance (of a model)** · How much the fitted model changes when the training rows change. [p. 36](../ADS305/W8/ADS305-Lecture8-booklet-COMPLETE.pdf#page=36)

**Gradient boosting 梯度提升**

> - Boosting in which each new model is fitted to the residual of the current score.
> - **Residual** · The label minus the current score. [p. 35](../ADS305/W8/ADS305-Lecture8-booklet-COMPLETE.pdf#page=35)

#### AdaBoost · Round 1 第一轮手算

> A stump is a tree that asks one question and stops; it has two leaves, each labelled Yes or No. [p. 27](../ADS305/W8/ADS305-Lecture8-booklet-COMPLETE.pdf#page=27)

> Four stumps tie at $e=0.3$: New, Returning, not Regular, and Order ≤ ¥95. [p. 27](../ADS305/W8/ADS305-Lecture8-booklet-COMPLETE.pdf#page=27)

Start at $w_i=0.1$. The stump *New* predicts fake for new customers and misclassifies claims 1, 3 and 5. Use signs $y_i,h_i\in\{-1,+1\}$ for the update.

$$
e_1=0.3,\qquad
\alpha_1=\frac12\ln\frac{1-e_1}{e_1}
=\frac12\ln\frac73\approx0.42365.
$$

$$
w'_i=\frac{w_i\exp(-\alpha_1 y_ih_i)}
{\sum_j w_j\exp(-\alpha_1y_jh_j)}.
$$

Each mistake gets $0.1e^{\alpha_1}\approx0.15275$ before normalization. Each correct row gets $0.1e^{-\alpha_1}\approx0.06547$. The total is about 0.91652.

$$
w'_{\text{each mistake}}=\frac16,\qquad
w'_{\text{each correct}}=\frac1{14},\qquad
3\left(\frac16\right)+7\left(\frac1{14}\right)=1.
$$

The previous stump now has weighted error $3/6=0.5$. Repeating it immediately would give vote weight zero. The next round must seek an advantage under the new weights.

#### Stacking · Left-out Scores 折外预测

> - **Stacking** · Combining models by fitting a meta-model on their left-out scores.
> - **Leave-one-out** · Scoring each row with a model fitted on all the other rows.
> - **Meta-model** · In stacking, the model fitted on the other models’ scores. [p. 35](../ADS305/W8/ADS305-Lecture8-booklet-COMPLETE.pdf#page=35)

> Score each claim with models that never saw it: here, models fitted on the other nine (leave-one-out). A tree grown until every leaf is pure copies Fake, so its in-sample score teaches the meta-model nothing. [p. 30](../ADS305/W8/ADS305-Lecture8-booklet-COMPLETE.pdf#page=30)

For each inspected claim, train the base learners on the other nine, then compute the held-out scores. The ten resulting score rows train the meta-model. Refit the base learners on all available training claims before scoring tonight's case.

The meta-model reports 0.19 for tonight. Even its 9/10 historical tally is insufficient to establish performance on fresh claims if those ten rows trained the meta-model. The whole procedure needs an independent evaluation.

#### Every Prediction, Then the Ground Truth 预测与真实标签

> - **Linear regression** 0.354, so No
> - **Logistic regression** 0.359, so No
> - **3-NN** No, from claims 9, 6 and 2
> - **SVM, new coordinate** 100, above 62.5, so No
> - **Decision tree** No, because the account is Regular
> - **Random forest** No
> - **AdaBoost** No
> - **Stacking** No
> - **Ground truth** Unknown [p. 33](../ADS305/W8/ADS305-Lecture8-booklet-COMPLETE.pdf#page=33)

> - None of these verdicts can be checked: tonight’s claim has no label, and every model rests on ten rows.
> - The sensible decision is to pay the claim, as the rule allows, and to keep hand-checking a sample of claims, so that the labels, and the models, improve. [p. 33](../ADS305/W8/ADS305-Lecture8-booklet-COMPLETE.pdf#page=33)

第 33 页的表格列了 8 个模型，旁边的段落写作 “Nine methods”。这里按表逐项列出。No 表示模型认为并非虚假申请，真实结果还需要抽查才能知道。

<a id="quiz-w8-l8"></a>

### Self-check 补充自测 · A Tied Leaf · 叶节点平票

The first split on regular-customer status puts four genuine claims on one branch and three fake plus three genuine claims on the other. What changes if a tie is classified as genuine instead of fake?

<details><summary>Show answer · 展开答案与中文提示</summary>

Training accuracy stays at $7/10$, and the split’s Gini gain stays at $0.120$. The tied branch changes which three cases are wrong. Voting fake causes three false positives, whereas voting genuine causes three false negatives. Tonight’s regular customer takes the pure branch either way.

平票规则会改变错误类型和业务成本，节点内的标签比例保持不变。注意这里把虚假申请当作正类。

</details>

<a id="w9-l9"></a>

## L9 Is the click score honest? 评估、泄漏与伦理

[Lecture slides](../ADS305/W9/ADS305-Lecture9-booklet-COMPLETE.pdf) · [逐页译文](../ADS305/W9/L9.md) · [Self-check](#quiz-w9-l9) · [Contents](#contents)

> Representations, evaluation, leakage and ethics, on fourteen days [p. 1](../ADS305/W9/ADS305-Lecture9-booklet-COMPLETE.pdf#page=1)

### Is the Click Score Honest? 这份评分能否反映实际效果

> A colleague’s click model scores 99.9% accuracy. Each step questions it; ship or not comes last. [p. 5](../ADS305/W9/ADS305-Lecture9-booklet-COMPLETE.pdf#page=5)

> A score is honest only if the metric, split and features are. [p. 27](../ADS305/W9/ADS305-Lecture9-booklet-COMPLETE.pdf#page=27)

The lecture uses 14 days of advertising data. The model can use the ad, the available view count and a score. **Clicked** is the label. Days 1–10 are for development and days 11–14 represent the future.

#### What Are the Columns? 输入表示

> **Curse of dimensionality** · With many columns, rows become sparse and distances become alike, so distance-based methods weaken. [p. 28](../ADS305/W9/ADS305-Lecture9-booklet-COMPLETE.pdf#page=28)

> Compress by variance (PCA), independence (ICA) or parts (NMF). [p. 27](../ADS305/W9/ADS305-Lecture9-booklet-COMPLETE.pdf#page=27)

> - **PCA** · Principal component analysis: new columns along the directions of greatest variance.
> - **Whitening** · Rescaling data so that its columns are uncorrelated with variance 1. [p. 29](../ADS305/W9/ADS305-Lecture9-booklet-COMPLETE.pdf#page=29)

> - **ICA** · Independent component analysis: unmixing features into statistically independent sources.
> - **NMF** · Non-negative matrix factorisation: Z ≈ WH with no negative entries.
> - **Neuron** · A weighted sum of inputs plus a bias, passed through a bending function.
> - **Forward propagation, backpropagation** · Applying a network’s weights layer by layer; adjusting those weights to reduce the error. [p. 28](../ADS305/W9/ADS305-Lecture9-booklet-COMPLETE.pdf#page=28)

| Representation | Objective                                                                          | How to read the result                                                                                                      |
| ---------------- | ------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------- |
| PCA            | Maximize projected variance along orthogonal directions.                           | The first component of standardized views and score has weights about $(0.71,0.71)$ and retains 95.2% of training variance. |
| ICA            | Recover statistically independent sources from a mixture $x=As$ using $\hat s=Wx$. | Whitening removes linear correlation. Independence is a stronger condition. Component order, sign and scale are ambiguous.  |
| NMF            | Find nonnegative $W,H$ such that $Z\approx WH$.                                    | Each row is a sum of parts with nonnegative coefficients. The parts cannot cancel one another with negative weights.        |
| Neural network | Compose learned affine maps and nonlinear activations.                             | With row inputs, $h^{(\ell)}=g(h^{(\ell-1)}W^{(\ell)}+b^{(\ell)})$. A stack of affine maps alone is still affine.           |

**Check the NMF dimensions.** Page 10 uses a separate $2\times3$ table and two components. Then $W$ is $2\times2$, $H$ is $2\times3$, and the first reconstructed entry at initialization is $0.80(1)+0.20(0.50)=0.90$. The target is 5. The squared error from that entry alone is $4.10^2=16.81$ out of approximately 17.617.

能把两个样本精确重构，不等于压缩成功。两矩阵一共存了 10 个元素，原表只有 6 个。评估一种表示时要先问它的目标是什么。

### The Confusion Matrix 混淆矩阵

> A table of true positives, false positives, false negatives and true negatives at one threshold. [p. 28](../ADS305/W9/ADS305-Lecture9-booklet-COMPLETE.pdf#page=28)

> A way to remember the cells: the prediction runs across the top and the ground truth down the left. Positive and negative follow the prediction; true and false say whether it was correct. [p. 14](../ADS305/W9/ADS305-Lecture9-booklet-COMPLETE.pdf#page=14)

> A day is called a click when Score $\ge 0.30$. [p. 26](../ADS305/W9/ADS305-Lecture9-booklet-COMPLETE.pdf#page=26)

**All 14 days** · 等于阈值的那一天也判为点击。先把四条预测为正的记录找出来，再按真实标签计数。

| Day     |    5 |   12 |   11 |    3 |
| --------- | -----: | -----: | -----: | -----: |
| Score   | 0.42 | 0.40 | 0.32 | 0.30 |
| Clicked |    1 |    0 |    1 |    0 |
| Outcome |   TP |   FP |   TP |   FP |

| Actual outcome | Predicted click | Predicted no click | Total |
| ---------------- | ----------------- | -------------------- | ------: |
| Click          | TP = 2          | FN = 6             |     8 |
| No click       | FP = 2          | TN = 4             |     6 |
| Total          | 4               | 10                 |    14 |

> **Accuracy** · The share of all predictions that are correct; misleading when one class is rare. [p. 27](../ADS305/W9/ADS305-Lecture9-booklet-COMPLETE.pdf#page=27)

> - **Precision, recall** · Of the predicted positives, the share that are positive; of the positives, the share predicted positive.
> - **True and false positive rates** · Positives caught out of all positives; negatives wrongly called positive out of all negatives. [p. 29](../ADS305/W9/ADS305-Lecture9-booklet-COMPLETE.pdf#page=29)

> **F1** · The harmonic mean of precision and recall, 2PR/(P + R). [p. 28](../ADS305/W9/ADS305-Lecture9-booklet-COMPLETE.pdf#page=28)

$$
\begin{aligned}
\text{Accuracy}&=\frac{TP+TN}{N}=\frac6{14}=0.429,\\
P&=\frac{TP}{TP+FP}=\frac24=0.50,\\
R=\operatorname{TPR}&=\frac{TP}{TP+FN}=\frac28=0.25,\\
F_1&=\frac{2PR}{P+R}=\frac{2TP}{2TP+FP+FN}=\frac4{12}=0.333,\\
\operatorname{FPR}&=\frac{FP}{FP+TN}=\frac26=0.333.
\end{aligned}
$$

Precision 的分母是预测为正的数量。Recall 的分母是真实为正的数量。Specificity 为 $1-\mathrm{FPR}$，漏报率为 $1-R$。

#### Change the Evaluation Set 换成真正留出的日期

> Days 11–14 stay out of every fit and every draw. [p. 19](../ADS305/W9/ADS305-Lecture9-booklet-COMPLETE.pdf#page=19)

| Day | Score | True | Predicted | Outcome |
| ----: | ------: | -----: | ----------: | --------- |
|  11 |  0.32 |    1 |         1 | TP      |
|  12 |  0.40 |    0 |         1 | FP      |
|  13 |  0.24 |    1 |         0 | FN      |
|  14 |  0.21 |    0 |         0 | TN      |

Accuracy, precision, recall and $F_1$ are now all 0.50. A four-row test gives little precision about future performance.

先看题目问“全部 14 天”还是“测试日”。阈值相同，换了统计范围，分母和结果都会变。

### ROC and AUC 阈值与排序

> **ROC curve** · True positive rate plotted against false positive rate as the threshold moves. [p. 29](../ADS305/W9/ADS305-Lecture9-booklet-COMPLETE.pdf#page=29)

> Plot the true positive rate (clicks caught) against the false positive rate (non-clicks called a click) as the threshold falls: each click moves the curve up by 1/8 and each non-click moves it right by 1/6. This is the ROC curve (receiver operating characteristic). At 0.30 it sits at false positive rate 2/6 and true positive rate 2/8, the same days as the confusion matrix. [p. 14](../ADS305/W9/ADS305-Lecture9-booklet-COMPLETE.pdf#page=14)

> The area under the curve (AUC) is 1 for a perfect classifier and 0.5 for random guessing (the diagonal). [p. 15](../ADS305/W9/ADS305-Lecture9-booklet-COMPLETE.pdf#page=15)

#### AUC by Counting Pairs 补充推导

**AUC** equals the fraction of positive–negative pairs in the correct order, with half credit for a tie. Using the lecture rows, sort the six negative scores as $0.12,0.16,0.21,0.22,0.30,0.40$.

| Positive score in ascending order | 0.15 | 0.18 | 0.20 | 0.24 | 0.25 | 0.28 | 0.32 | 0.42 |
| ----------------------------------- | -----: | -----: | -----: | -----: | -----: | -----: | -----: | -----: |
| Negative scores below it          |    1 |    2 |    2 |    4 |    4 |    4 |    5 |    6 |

$$
AUC=\frac{1+2+2+4+4+4+5+6}{8\times6}=\frac{28}{48}=\frac7{12}\approx0.583.
$$

This extension uses the full table to illustrate ranking. Deployment still requires an operating threshold. Increasing the threshold cannot increase recall on a fixed sample, while precision may move either way.

### Class Imbalance and Cost 类别不平衡与错误代价

> When one class is rare, accuracy misleads. With 10 clicks in 10,000 impressions, a model that always says “no click” is right 9,990 times: 99.9% accuracy and a recall of 0. [p. 15](../ADS305/W9/ADS305-Lecture9-booklet-COMPLETE.pdf#page=15)

> Three remedies make the rare class count: **undersampling** drops non-clicks; **SMOTE** (synthetic minority over-sampling technique) creates new clicks between real ones; **class weights** keep every row but make a missed click cost more in the loss. Apply them to the training rows only, and still report precision and recall, not accuracy. [p. 15](../ADS305/W9/ADS305-Lecture9-booklet-COMPLETE.pdf#page=15)

#### Practice Question 2 · Harmful Posts 有害帖子的漏报

> A moderation system flags harmful posts for human review. Missing a harmful post costs more than reviewing a harmless one. [p. 31](../ADS305/W9/ADS305-Lecture9-booklet-COMPLETE.pdf#page=31)

In the 2,000-post exercise on p. 31, harmful posts are positive. There are 12 TP, 138 FN, 30 FP and 1,820 TN.

$$
P=\frac{12}{42}\approx28.6\%,\qquad R=\frac{12}{150}=8\%,\qquad \mathrm{Accuracy}=\frac{1832}{2000}=91.6\%.
$$

> Only 12 of 150 harmful posts are caught; the 91.6% accuracy is below the 92.5% of always predicting harmless and hides 138 missed posts [p. 36](../ADS305/W9/ADS305-Lecture9-booklet-COMPLETE.pdf#page=36)

> Choose the threshold on development data to favour harmful-class recall, or to minimise the stated error costs [p. 36](../ADS305/W9/ADS305-Lecture9-booklet-COMPLETE.pdf#page=36)

**Cost check 补充推算.** Compared with always predicting harmless, the model saves 12 false negatives at the cost of 30 false positives. It improves total cost exactly when $12C_{FN}>30C_{FP}$ under this two-cost model.

### Regression Metrics 回归指标

> **MAE, RMSE, $R^2$** · Mean absolute error; root mean squared error; the share of squared error removed compared with predicting the mean. [p. 28](../ADS305/W9/ADS305-Lecture9-booklet-COMPLETE.pdf#page=28)

> $R^2=0$ means no better than the mean, and a negative $R^2$ means worse. [p. 16](../ADS305/W9/ADS305-Lecture9-booklet-COMPLETE.pdf#page=16)

Let $e_i=y_i-\hat y_i$.

$$
MAE=\frac1n\sum_i|e_i|,\quad
MSE=\frac1n\sum_i e_i^2,\quad
RMSE=\sqrt{MSE},\quad
R^2=1-\frac{\sum_i e_i^2}{\sum_i(y_i-\bar y)^2}.
$$

MAE and RMSE are in the original response units. Squaring makes RMSE more sensitive to large residuals. On the four held-out days the views-only regression has $RMSE\approx0.510959$. The two ones and two zeros have mean 0.5 and total squared deviation 1.

$$
R^2\approx1-\frac{4(0.510959)^2}{1}\approx-0.0443.
$$

A negative held-out $R^2$ means that the residual sum of squares exceeds the variation around the evaluation-set mean. That mean is a reference for the metric. A deployable constant predictor would have to learn its value from earlier data.

### Bias, Variance and Distribution Shift 诊断依据

> A model with high bias is too simple: it misses both the training and the test points. A model with high variance follows the training points so closely that it misses the test points. The gap between training and test error is the warning sign. [p. 17](../ADS305/W9/ADS305-Lecture9-booklet-COMPLETE.pdf#page=17)

> **Learning curve** · Training and test error compared as the model grows more flexible. [p. 28](../ADS305/W9/ADS305-Lecture9-booklet-COMPLETE.pdf#page=28)

> - Feature not available
> - Different population
> - Shifted measurement
> - Monitor the metric on a rolling window. [p. 23](../ADS305/W9/ADS305-Lecture9-booklet-COMPLETE.pdf#page=23)

| Evidence from the lecture                                                                   | Explanation                        | Appropriate response                                           |
| --------------------------------------------------------------------------------------------- | ------------------------------------ | ---------------------------------------------------------------- |
| Training and validation both poor with a known curved pattern                               | High bias or a missing interaction | Add a justified feature or try a more flexible class.          |
| Polynomial degree 0 → 5 lowers training MSE 0.24 → 0.15 while test MSE rises 0.26 → 3.56 | High variance                      | Reduce complexity and validate the degree on development data. |
| Both class means move up by 4 after changing a sensor                                       | Measurement shift                  | Check the calibration independently and align measurements.    |
| Old users achieve 89%, new users 54%, and 75% of users are new                              | Population mismatch                | Obtain representative labelled cases and report both groups.   |

The last line predicts an overall accuracy of $0.25(0.89)+0.75(0.54)=0.6275$. Balancing the output labels alone cannot recover an omitted population.

### How to Split and Resample 怎样选择样本

> A training, validation and test split is also common: tune on the validation part and report on the untouched test part. [p. 21](../ADS305/W9/ADS305-Lecture9-booklet-COMPLETE.pdf#page=21)

> - **Cross-validation (k-fold)** · Splitting the development rows into k groups and holding out each group once while fitting on the rest.
> - **Leave-one-out** · Cross-validation with one row held out at a time. [p. 28](../ADS305/W9/ADS305-Lecture9-booklet-COMPLETE.pdf#page=28)

> **Stratified sampling, stratified folds** · Sampling or splitting within each class so that class proportions are kept. [p. 29](../ADS305/W9/ADS305-Lecture9-booklet-COMPLETE.pdf#page=29)

**Bootstrap 自助法**

> Drawing n rows with replacement from n rows, many times, to see how much a result moves. [p. 28](../ADS305/W9/ADS305-Lecture9-booklet-COMPLETE.pdf#page=28)

对于 $n$ 条训练数据，有放回抽 $n$ 次，某一条始终没被抽中的概率为 $(1-1/n)^n\to e^{-1}\approx0.368$。本例开发集 10 天，做 leave-one-out 时每次用 9 天拟合。如果要模拟只用过去预测未来，则验证日期也要晚于训练日期。

随机抽样是从总体抽出子集，分层是控制各组占比，交叉验证是轮换训练与验证角色。先取按金额排序的前 1,200 笔再分层，无法找回从未获得入样机会的大额订单。

### Finding Leakage in Code 逐行排查泄漏

> - **Data leakage** · A test row, or something computed from it, influences a number later used to score that row.
> - **Feature leakage** · A column that would not be known when the prediction is made, such as a copy of the label. [p. 28](../ADS305/W9/ADS305-Lecture9-booklet-COMPLETE.pdf#page=28)

> - Did a test row change a number later used on that row? The neighbour search did: 1.00 with the test day in the search, 0.00 without. That is data leakage.
> - Would a column be known at prediction time? A same-day copy of Clicked would not, and it matches the label on 14 of 14 days. That is feature leakage.
> - Honest procedure: split first, then fit, and build columns only from what exists before the click. [p. 23](../ADS305/W9/ADS305-Lecture9-booklet-COMPLETE.pdf#page=23)

第 22 页查近邻时若包括测试日，最近邻就是自己。只从训练日搜索，第 11–14 天的近邻分别是第 3、5、8、1 天，四次都预测错误。另一种泄漏是把 `clicked_today` 当成输入，即使按时间正确划分，预测时也无法知道当天的最终点击结果。

#### Corrected Workflow · A Runnable Example 补充代码

The example uses independent, synthetic binary observations. It selects $k$ by mean validation $F_1$. The chronological advertising case needs a chronological split instead.

```python
from sklearn.datasets import make_classification
from sklearn.impute import SimpleImputer
from sklearn.model_selection import GridSearchCV, StratifiedKFold, train_test_split
from sklearn.neighbors import KNeighborsClassifier
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import StandardScaler

X, y = make_classification(n_samples=600, n_features=8, n_informative=5,
                           weights=[0.8, 0.2], random_state=9)
Xdev, Xtest, ydev, ytest = train_test_split(
    X, y, test_size=0.2, stratify=y, random_state=9
)
folds = StratifiedKFold(n_splits=5, shuffle=True, random_state=9)
model = make_pipeline(SimpleImputer(strategy="median"),
                      StandardScaler(), KNeighborsClassifier())
search = GridSearchCV(model, {"kneighborsclassifier__n_neighbors": [3, 5, 9]},
                      cv=folds, scoring="f1", refit=True)
search.fit(Xdev, ydev)
test_f1 = search.score(Xtest, ytest)
```

Each candidate has five validation scores. Each fold learns its own imputer and scaler. After selection, `refit=True` fits the winning pipeline on all 480 development rows. Only the final line evaluates the remaining 120 rows.

| Question on pp. 32–38         | Four points to verify                                                                                                                    |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| Q6 · Random sample            | Sample across the whole table, stratify the folds, fit the scaler inside each fold, score validation rows.                               |
| Q7 · Proportional sample      | Take 300 positives and 1,200 negatives for a 20% share, sample without replacement, scale within folds, compute validation recall.       |
| Q8 · Repeated samples         | Use distinct rows per sample, vary the sampling seed by run, train on the current fold's training indices, report the mean of the folds. |
| Q9 · Tune $k$                 | Randomly draw the required sample, put scaling in the pipeline, use development data alone, maximize mean $F_1$.                         |
| Q10 · Bootstrap within a fold | Draw from the training fold with replacement, keep the labels paired with their rows, assess the unchanged validation fold.              |

有放回与无放回取决于题目的目标。要求抽出不同的观测就不能重复，要求 bootstrap 则必须允许重复。特征和标签必须始终用同一组索引。

### Decision Unit and Fairness 决策单位与分组差异

> The unit of the score must match the unit of the decision. [p. 24](../ADS305/W9/ADS305-Lecture9-booklet-COMPLETE.pdf#page=24)

A, B and C have 4, 3 and 1 sessions. Only C churns. Always predicting *stay* is correct for $7/8$ sessions but finds $0/1$ customers who leave. If an offer is sent once per person, evaluate at the person level.

> **Fairness screen** · A comparison of error and approval rates between groups at the decision threshold. [p. 28](../ADS305/W9/ADS305-Lecture9-booklet-COMPLETE.pdf#page=28)

| Group at $t=0.30$ | TP | FP | FN | TN |   TPR |   FPR | Predicted positive rate |
| ------------------- | ---: | ---: | ---: | ---: | ------: | ------: | ------------------------: |
| Ad_A              |  2 |  1 |  2 |  1 | $2/4$ | $1/2$ |                   $3/6$ |
| Ad_B              |  0 |  1 |  4 |  3 | $0/4$ | $1/4$ |                   $1/8$ |

A common threshold can lead to different outcomes. Identify the group, the decision being made and who bears the cost of each error. Report sample sizes alongside the rates.

**Arithmetic check on p. 30.** If groups X and Y have TPRs 0.6 and 0.3, their miss rates are 0.4 and 0.7. The miss-rate ratio is $0.7/0.4=1.75$. The ratio of two applies to the TPRs in the opposite order.

#### Data Use 数据使用

> **Purpose limitation, consent** · Data collected for one purpose should not be reused for another; people are told what and why, and may refuse. [p. 29](../ADS305/W9/ADS305-Lecture9-booklet-COMPLETE.pdf#page=29)

> **Anonymised, pseudonymised** · Data that cannot be linked back to a person; data that can, by whoever holds the key. [p. 27](../ADS305/W9/ADS305-Lecture9-booklet-COMPLETE.pdf#page=27)

> - Choose the metric by the decision and its costs.
> - Test on later data; read a learning curve for bias and variance.
> - Fit every learned step on training rows only. A column that copies Clicked leaks even when the split is honest.
> - Harm enters through data, algorithm and use. [p. 27](../ADS305/W9/ADS305-Lecture9-booklet-COMPLETE.pdf#page=27)

<a id="quiz-w9-l9"></a>

### Self-check 补充自测 · Moving a Threshold · 阈值与混淆矩阵

In the 14-day example, replace the rule “score at least 0.30” by “score strictly above 0.30”. Only one day has exactly 0.30 and its label is negative. Recalculate precision, recall and $F_1$.

<details><summary>Show answer · 展开答案与中文提示</summary>

That day moves from FP to TN. The counts become $TP=2$, $FP=1$, $FN=6$, $TN=5$. Precision rises to $2/3$, recall stays at $2/8=1/4$, and $F_1=4/(4+1+6)=4/11\approx0.364$.

先找恰好等于阈值的行，再移动混淆矩阵里的一个计数。只改变这个负例，召回率的分子和分母都不变。

</details>

<a id="w10-l10"></a>

## L10 Which members get which promotion? 聚类

[Lecture slides](../ADS305/W10/ADS305-Lecture10-booklet-COMPLETE.pdf) · [逐页译文](../ADS305/W10/L10.md) · [Self-check](#quiz-w10-l10) · [Contents](#contents)

> Clustering six bubble-tea shop members, A–F, with four distances [p. 1](../ADS305/W10/ADS305-Lecture10-booklet-COMPLETE.pdf#page=1)

### Clustering 会员分群

> Clustering is unsupervised: put similar members together and keep dissimilar ones apart. [p. 6](../ADS305/W10/ADS305-Lecture10-booklet-COMPLETE.pdf#page=6)

> **Curse of dimensionality** · With many columns, distances bunch together, so nearest and farthest look alike. [p. 25](../ADS305/W10/ADS305-Lecture10-booklet-COMPLETE.pdf#page=25)

> The distance follows from how a member is recorded. [p. 24](../ADS305/W10/ADS305-Lecture10-booklet-COMPLETE.pdf#page=24)

| Member | Visits per week | Spend per visit in tens of yuan | Categories purchased |
| -------- | ----------------: | --------------------------------: | ---------------------- |
| A      |               0 |                               0 | {1}                  |
| B      |               1 |                               2 | {1, 2}               |
| C      |               2 |                               1 | {1, 2}               |
| D      |               4 |                               1 | {3, 4}               |
| E      |               5 |                               0 | {3}                  |
| F      |               5 |                               3 | {3, 4, 5}            |

> - Hierarchical clustering is **bottom-up**: start with each member alone and merge until one cluster holds everyone.
> - k-means is **partitional**: it refines one flat partition, reassigning members round by round until no member changes cluster.
> - (In class k-means was called “top-down”; top-down usually means divisive hierarchical clustering.) [p. 7](../ADS305/W10/ADS305-Lecture10-booklet-COMPLETE.pdf#page=7)

> Euclidean distance is the default; city block sums absolute differences; cosine distance compares directions and ignores magnitude; correlation distance compares patterns. [p. 9](../ADS305/W10/ADS305-Lecture10-booklet-COMPLETE.pdf#page=9)

#### Four Distances on Visits and Spend 数值距离

> - **Euclidean, city block distance** · The straight-line distance; the sum of the differences along each axis.
> - **Cosine distance** · 1 minus the cosine of the angle between two vectors; it ignores their lengths. [p. 25](../ADS305/W10/ADS305-Lecture10-booklet-COMPLETE.pdf#page=25)

For B and C, the numerical vectors are $x=(1,2)$ and $y=(2,1)$.

| Measure              | Definition                                        | Result for B and C                                                                                                   |
| ---------------------- | --------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| Euclidean            | $\sqrt{\sum_j(x_j-y_j)^2}$                        | $\sqrt{1+1}=\sqrt2$                                                                                                  |
| City block (Manhattan)| $\sum_j\lvert x_j-y_j\rvert$                      | $1+1=2$                                                                                                              |
| Cosine distance      | $1-\frac{x^\top y}{\lVert x\rVert\lVert y\rVert}$ | $1-4/5=0.2$                                                                                                          |
| Correlation distance | $1-r(x,y)$                                        | Centre each vector by its own mean first. With only two coordinates, the correlation is easily forced to an extreme. |

> Correlation distance, 1 minus the Pearson correlation, needs more than two coordinates per member to be meaningful. [p. 8](../ADS305/W10/ADS305-Lecture10-booklet-COMPLETE.pdf#page=8)

相同方向的非零向量按正倍数缩放后，余弦距离仍为 0。A 的向量为零，直接计算余弦时分母为零。

**Mahalanobis distance 马氏距离**

> Distance from a mean measured in standard deviations, allowing for the shape of the spread. [p. 26](../ADS305/W10/ADS305-Lecture10-booklet-COMPLETE.pdf#page=26)

#### Jaccard and Hamming on the Categories Bought 集合与二元向量

> - **Jaccard distance** · 1 minus the overlap divided by the union of two sets.
> - **Hamming distance** · The number of positions at which two 0/1 vectors differ. [p. 25](../ADS305/W10/ADS305-Lecture10-booklet-COMPLETE.pdf#page=25)

$$
d_J(S,T)=1-\frac{|S\cap T|}{|S\cup T|},\qquad
d_H(x,y)=\sum_j\mathbf 1[x_j\ne y_j].
$$

| Pair | Shared categories | Union size | Jaccard distance | Hamming count |
| ------ | ------------------: | -----------: | -----------------: | --------------: |
| A, B |                 1 |          2 |            $1/2$ |             1 |
| B, C |                 2 |          2 |                0 |             0 |
| A, E |                 0 |          2 |                1 |             2 |
| D, F |                 2 |          3 |            $1/3$ |             1 |

> - “Bought” is a set, so it needs a set distance. Jaccard distance is 1 minus the size of the overlap divided by the size of the union: A {1} and B {1, 2} share 1 of 2 categories, so 1 − 1/2 = 0.5.
> - Hamming distance counts the positions that differ in the 0/1 vectors over all five categories: A and B differ only in category 2, so 1.
> - The difference is in **shared zeros**: Hamming counts categories that neither member bought as agreement, while Jaccard ignores them, which usually suits sparse purchase data better. [p. 9](../ADS305/W10/ADS305-Lecture10-booklet-COMPLETE.pdf#page=9)

A、B 和 D、F 都只差一个位置，所以 Hamming 都是 1。D 与 F 共有的品类比例较大，Jaccard 距离较小。本讲的 Hamming 取不同位置的个数，若软件返回不同位置占比，计算时要区分。

### Agglomerative Clustering 凝聚式层次聚类

> Hierarchical clustering that starts with every member alone and repeatedly merges the closest clusters. [p. 25](../ADS305/W10/ADS305-Lecture10-booklet-COMPLETE.pdf#page=25)

> - **Represent**: the centroid is the average point; a clustroid is the member nearest the others.
> - **Near**: centroid distance; single linkage (closest pair); complete (farthest pair); average (every pair).
> - **Stop**: at a chosen k, or when the next merge is too wide. [p. 10](../ADS305/W10/ADS305-Lecture10-booklet-COMPLETE.pdf#page=10)

| Linkage  | Distance between clusters $U$ and $V$          | Consequence                                               |
| ---------- | ------------------------------------------------ | ----------------------------------------------------------- |
| Single   | Minimum cross-cluster pair distance            | A short chain can connect two otherwise separated groups. |
| Complete | Maximum cross-cluster pair distance            | A far-away pair can delay a merge.                        |
| Average  | Mean of all cross-cluster pair distances       | Every pair contributes.                                   |
| Centroid | Distance between the means of the two clusters | A centroid may be a location with no observed member.     |

> **Dendrogram** · The tree of merges in hierarchical clustering; height is merge distance. [p. 25](../ADS305/W10/ADS305-Lecture10-booklet-COMPLETE.pdf#page=25)

> - B and C merge first, then D and E. The linkage then decides the distance between clusters.
> - Single linkage uses the nearest pair: {B, C} and {D, E} join through C and D, A joins through B, and F joins last. Complete linkage uses the farthest pair: B and E are far apart, so A joins {B, C} and F joins {D, E} before the two groups meet. Average and centroid linkage use the mean point.
> - Keep one linkage throughout. The vertical axis of the dendrogram is the merge distance. [p. 11](../ADS305/W10/ADS305-Lecture10-booklet-COMPLETE.pdf#page=11)

**易混点** · 第 11 页末句把 average 和 centroid 都概括成 “use the mean point”。按第 10 页的区分，average 对跨簇点对的距离求平均，centroid 先求两个簇的质心再量距离。

#### Reading the Centroid Dendrogram 质心链接手算

| Merge     |                        Distance | New centroid |
| ----------- | --------------------------------: | -------------- |
| B + C     |                  $\sqrt2=1.414$ | $(1.5,1.5)$  |
| D + E     |                  $\sqrt2=1.414$ | $(4.5,0.5)$  |
| A + BC    |      $\sqrt{1.5^2+1.5^2}=2.121$ | $(1,1)$      |
| F + DE    |      $\sqrt{0.5^2+2.5^2}=2.550$ | $(14/3,4/3)$ |
| ABC + DEF | $\sqrt{(11/3)^2+(1/3)^2}=3.682$ | $(17/6,7/6)$ |

![The centroid linkage dendrogram and membership at each merge](../ADS305/W10/image/L10/zh-p11.jpg)

> - With centroid linkage, B and C merge first (1.414), then D and E (1.414), then A joins {B, C} (2.121) and F joins {D, E} (2.550); the final merge of everything is at 3.682. Each merge replaces two clusters by their centroid, for example (1.5, 1.5) for B and C. A **horizontal cut** through the tree gives the clusters: at height 3 it crosses two branches, {A, B, C} and {D, E, F}.
> - Cut the dendrogram with a horizontal line, either at a required number of clusters or at a required distance. B + C and D + E merge at the same height, 1.414, so **k = 5** has no sensible cut: one of the two pairs would have to be split arbitrarily. A cut at distance 1.5 gives four clusters: {B, C}, {D, E}, A and F. [p. 12](../ADS305/W10/ADS305-Lecture10-booklet-COMPLETE.pdf#page=12)

单链接中 C 到 D 的距离为 2，先把 BC、DE 接起来。下一次距离为 $\sqrt 5$ 时有并列，课件选择先接入 A，因此切成两簇时为 ABCDE 和 F。

合并大小不同的簇时，新质心按人数加权。A 与 BC 合并后是 $(1,1)$。把 $(0,0)$ 与 $(1.5,1.5)$ 直接平均会错误地让 A 占一半权重。

### k-means · Assign, Then Move the Centroid 分配与更新

> 1. Pick k and place k centroids.
> 2. Assign each member to the nearest centroid.
> 3. Move each centroid to the mean of its members.
> 4. Repeat until nobody moves. [p. 12](../ADS305/W10/ADS305-Lecture10-booklet-COMPLETE.pdf#page=12)

> **WCSS** · Within-cluster sum of squares: the summed squared distance from each member to its centroid. [p. 26](../ADS305/W10/ADS305-Lecture10-booklet-COMPLETE.pdf#page=26)

> Started at B and E, k-means converges at once: {A, B, C} and {D, E, F}, and in the next round no member changes cluster. Started at A and B it takes more rounds: A is alone at first; then B moves to A’s cluster, then C, and it reaches the same two groups. Different starts can need very different amounts of work. [p. 13](../ADS305/W10/ADS305-Lecture10-booklet-COMPLETE.pdf#page=13)

$$
WCSS=\sum_{j=1}^{k}\sum_{x_i\in C_j}\lVert x_i-\mu_j\rVert^2,
\qquad\mu_j=\frac1{|C_j|}\sum_{x_i\in C_j}x_i.
$$

**核对第 13 页的第一轮** · 先用到初始中心 B、E 的平方距离分组，距离开方不会改变远近顺序。

| Member                |  A |  B |  C |  D |  E |  F |
| ----------------------- | ---: | ---: | ---: | ---: | ---: | ---: |
| Squared distance to B |  5 |  0 |  2 | 10 | 20 | 17 |
| Squared distance to E | 25 | 20 | 10 |  2 |  0 |  9 |
| Assigned centre       |  B |  B |  B |  E |  E |  E |

ABC 的质心是 $(1,1)$，DEF 的质心是 $(14/3,4/3)$。再做一次分配，成员没有变化。用更新后的中心计算 WCSS。

$$
\begin{aligned}
WCSS_{ABC}&=2+1+1=4,\\
WCSS_{DEF}&=\frac59+\frac{17}9+\frac{26}9=\frac{16}3,\\
WCSS&=4+\frac{16}3=\frac{28}3\approx9.33.
\end{aligned}
$$

#### Choose k Where WCSS Stops Falling Fast 选择簇数

> **Elbow** · The k at which WCSS stops falling fast; a guide for choosing k. [p. 25](../ADS305/W10/ADS305-Lecture10-booklet-COMPLETE.pdf#page=25)

> WCSS, the within-cluster sum of squares, adds the squared distance from each member to its own centroid. It always falls as k rises and reaches 0 when every member is its own cluster, so the smallest WCSS cannot choose k. Look instead for the **elbow**, where the fall slows: here 29.67 at k = 1 drops to 9.33 at k = 2, then levels off, so two clusters. Also note that converging is not the same as being optimal: at k = 3 one start stops at 6.33 while the best split, {A, B, C}, {D, E}, {F}, has 5.00. **Run several starts and keep the lowest**. [p. 14](../ADS305/W10/ADS305-Lecture10-booklet-COMPLETE.pdf#page=14)

#### Units and the Start Both Move the Cut 起点、单位与局部解

> k-means needs Euclidean coordinates, comparable units, several starts and a chosen k. [p. 24](../ADS305/W10/ADS305-Lecture10-booklet-COMPLETE.pdf#page=24)

> k-means takes the numbers as written, so units and the starting centroids both change the answer. Started at B and E with the raw columns, it finds {A, B, C} and {D, E, F}. After **z-scoring** each column (subtract the mean, divide by the standard deviation), the same start gives {A, B, C, F} and {D, E}. Recording spend in yuan instead of tens of yuan stretches that axis tenfold and gives {B, F} against {A, C, D, E}. Scaling is therefore a **modelling choice**, to be made deliberately. [p. 15](../ADS305/W10/ADS305-Lecture10-booklet-COMPLETE.pdf#page=15)

**手算核对** · $k=3$ 时，从 B、E、A 出发得到 BC、DEF、A，平方和为 $1+16/3+0\approx6.33$。从 A、D、F 出发得到 ABC、DE、F，平方和为 $4+1+0=5$。

同一个 $k$、同一尺度才适合直接比较 WCSS。算法收敛只说明继续按当前分配和更新规则不会再改进，不能据此断定已找到全局最优。

### DBSCAN 基于密度的分组

> DBSCAN (density-based spatial clustering of applications with noise) needs no $k$. A **core point** has at least minPts members within radius $\varepsilon$, **itself included**; a **border point** is near a core but not one; anything else is **noise.** Clusters grow by walking from core to core. [p. 16](../ADS305/W10/ADS305-Lecture10-booklet-COMPLETE.pdf#page=16)

> With minPts = 2 and $\varepsilon=1.5$, B, C, D and E are cores, giving {B, C} and {D, E}, and A and F (each 2.236 from their nearest member) are noise. [p. 16](../ADS305/W10/ADS305-Lecture10-booklet-COMPLETE.pdf#page=16)

> With $\varepsilon=2$, C reaches D, so the walk continues and {B, C, D, E} becomes one cluster; A and F are still noise. [p. 16](../ADS305/W10/ADS305-Lecture10-booklet-COMPLETE.pdf#page=16)

当 minPts 为 2 并且计入自己时，在某个核心点半径内的其他点至少有两个邻居（自己和该核心点），因此本例不会出现非核心的边界点。

连成弯曲带状的数据可以由密度连接。半径过大可能把两条带连起来，过小则把同一条带分散成小块或噪声。

### Gaussian Mixture Model 高斯混合模型

> **Gaussian mixture** · A model with one Gaussian per cluster and a weight for each. [p. 25](../ADS305/W10/ADS305-Lecture10-booklet-COMPLETE.pdf#page=25)

> **Responsibility** · In a Gaussian mixture, the probability that a member belongs to a given cluster. [p. 26](../ADS305/W10/ADS305-Lecture10-booklet-COMPLETE.pdf#page=26)

> A Gaussian mixture models the members as coming from several bell-shaped clusters. Each cluster is one Gaussian with a centre (mean), a spread (covariance) and a weight (its share of members). This slide only draws the idea over the groups already found; **no mixture is fitted** to these six members. [p. 17](../ADS305/W10/ADS305-Lecture10-booklet-COMPLETE.pdf#page=17)

> - The responsibility of component $k$ for a point is the posterior probability that the point came from component $k$.
> - $\pi_k$ is the weight of the component, $\mu_k$ its centre and $\Sigma_k$ its covariance matrix. [p. 18](../ADS305/W10/ADS305-Lecture10-booklet-COMPLETE.pdf#page=18)

$$
\gamma_{ik}=P(z_i=k\mid x_i)=
\frac{\pi_k\,\mathcal N(x_i\mid\mu_k,\Sigma_k)}
{\sum_{\ell=1}^K\pi_\ell\,\mathcal N(x_i\mid\mu_\ell,\Sigma_\ell)}.
$$

#### The EM Algorithm Alternates Two Steps 期望最大化

> The E-step computes each member’s responsibilities from the current Gaussians. The M-step re-estimates each Gaussian’s weight, mean and covariance from those responsibilities. [p. 19](../ADS305/W10/ADS305-Lecture10-booklet-COMPLETE.pdf#page=19)

> No fit is run on A–F, so no value of those quantities is stated. [p. 19](../ADS305/W10/ADS305-Lecture10-booklet-COMPLETE.pdf#page=19)

> For a Gaussian mixture the M-step has closed-form updates instead: each weight is the average responsibility, each centre the responsibility-weighted mean, and each covariance the responsibility-weighted covariance. [p. 19](../ADS305/W10/ADS305-Lecture10-booklet-COMPLETE.pdf#page=19)

#### Counting parameters 参数计数

> Counting parameters, as in class, for $K$ components in $N$ dimensions with a full covariance matrix: $K$ weights, $K$ mean vectors of length $N$, and $K$ covariance matrices of $N\times N$ entries, so $K(1+N+N^2)$ numbers. [p. 18](../ADS305/W10/ADS305-Lecture10-booklet-COMPLETE.pdf#page=18)

权重加起来为 1，每个协方差矩阵对称，故独立参数数目为

$$
(K-1)+KN+K\frac{N(N+1)}2.
$$

当 $K=N=2$ 时，按完整矩阵存储共 14 个数，独立参数有 $1+4+6=11$ 个。

### Silhouette Scores One Cut 轮廓系数

> a(i) is the mean distance from i to the other members of its cluster. b(i) is the mean distance to the nearest other cluster. [p. 20](../ADS305/W10/ADS305-Lecture10-booklet-COMPLETE.pdf#page=20)

计算 $a(i)$ 时去掉自身。计算 $b(i)$ 时先分别求到其他各簇的平均距离，再选最小的平均值。

$$
s(i)=\frac{b(i)-a(i)}{\max\{a(i),b(i)\}}.
$$

For A in the partition ABC and DEF,

$$
a(A)=\frac{\sqrt5+\sqrt5}2=2.236,\qquad
b(A)=\frac{\sqrt{17}+5+\sqrt{34}}3\approx4.985,
\qquad s(A)\approx0.551.
$$

> For A: $a = 2.236$, $b = 4.985$, $s = 0.55$; the mean over all six members is 0.46. [p. 21](../ADS305/W10/ADS305-Lecture10-booklet-COMPLETE.pdf#page=21)

The six values are approximately 0.551, 0.534, 0.376, 0.410, 0.476 and 0.421. Their mean is 0.461. A value near zero indicates a boundary case. A negative value indicates that some other cluster is closer on average.

### Comparing Two Cuts · ARI and NMI 比较两种分组

> **ARI (adjusted Rand index)** · Agreement between two groupings, corrected for chance: 1 identical, 0 no better than chance. [p. 25](../ADS305/W10/ADS305-Lecture10-booklet-COMPLETE.pdf#page=25)

> **NMI (normalised mutual information)** · How much one grouping tells about another, scaled to between 0 and 1. [p. 26](../ADS305/W10/ADS305-Lecture10-booklet-COMPLETE.pdf#page=26)

> The adjusted Rand index (ARI) compares two groupings of the same members. It counts the pairs of members that the two groupings treat alike, then subtracts what chance would give, so 1 means identical groupings and 0 means agreement no better than chance. [p. 21](../ADS305/W10/ADS305-Lecture10-booklet-COMPLETE.pdf#page=21)

Compare the centroid and single-linkage cuts. Rows give one partition $U$ and columns the other $V$.

| Cut | ABCDE | F | Total |
| ------- | ------: | --: | ------: |
| ABC   |     3 | 0 |     3 |
| DEF   |     2 | 1 |     3 |
| Total |     5 | 1 |     6 |

**Adjusted Rand index.** Count within-cell pairs $S=\sum_{ij}\binom{n_{ij}}2=3+1=4$. Row-pair and column-pair totals are $R=6$ and $C=10$. Among $T=\binom62=15$ pairs, the expected overlap is $RC/T=4$.

$$
ARI=\frac{S-RC/T}{(R+C)/2-RC/T}=\frac{4-4}{8-4}=0.
$$

> Normalised mutual information (NMI) compares the same two groupings through information: how much knowing one grouping tells you about the other, divided by their **average entropy** so that 1 means identical and 0 independent. For the same two cuts NMI = 0.23. **ARI and NMI need two groupings**; silhouette scores one grouping on its own. [p. 22](../ADS305/W10/ADS305-Lecture10-booklet-COMPLETE.pdf#page=22)

**Normalised mutual information.** Let $p_{ij}=n_{ij}/6$, and use its row and column marginals. Skip the zero cell.

$$
I(U;V)=\sum_{p_{ij}>0}p_{ij}\ln\frac{p_{ij}}{p_i p_j}
=\frac36\ln\frac65+\frac26\ln\frac45+\frac16\ln2\approx0.1323.
$$

$$
NMI=\frac{2I(U;V)}{H(U)+H(V)}
\approx\frac{2(0.1323)}{0.6931+0.4506}=0.231.
$$

> ARI and NMI often agree, but NMI is not corrected for chance and tends to rise when one clustering has many small clusters, so ARI is the safer default when the numbers of clusters differ. [p. 22](../ADS305/W10/ADS305-Lecture10-booklet-COMPLETE.pdf#page=22)

ARI 扣除随机一致性的影响，NMI 衡量共享信息。交换簇名不会改变这两个分数。

### A Segment Is a Result Only If Someone Can Act on It 从分组到行动

> - **Interpretable**: you can name it from its profile (“tea lovers”).
> - **Actionable**: it changes which promotion someone receives.
> - **Stable**: dropping any one member leaves the left–right split intact, 6 times out of 6.
> - **Cohesive and separate**: silhouette well above 0. [p. 23](../ADS305/W10/ADS305-Lecture10-booklet-COMPLETE.pdf#page=23)

> The evidence agrees. Centroid, complete and average linkage and k-means all give {A, B, C} and {D, E, F}, with silhouette 0.46 and a split that survives dropping any member. Single linkage disagrees (ARI 0) because of the bridge, and DBSCAN at ε = 1.5 flags A and F as noise. So the shop runs two promotions, tea lovers and the coffee crowd, and contacts A (dormant, a win-back offer) and F (a big spender, a VIP offer) personally. [p. 23](../ADS305/W10/ADS305-Lecture10-booklet-COMPLETE.pdf#page=23)

> Two promotions: tea lovers {A, B, C}, coffee crowd {D, E, F}. Call A and F personally. [p. 23](../ADS305/W10/ADS305-Lecture10-booklet-COMPLETE.pdf#page=23)

For a large population, all pairwise distances require quadratic storage if materialized. A K-means assignment pass uses $O(nkd)$ work with $d$ attributes. DBSCAN relies on efficient neighbourhood search. A pilot sample can help choose a representation and inspect stability before scaling up.

<a id="quiz-w10-l10"></a>

### Self-check 补充自测 · Core or Border? · 核心点与边界点

Use the same six members, radius 2 and Euclidean distance. Raise minPts to 3, counting the point itself. Which members are core, border or noise?

<details><summary>Show answer · 展开答案与中文提示</summary>

The only links between distinct members are B–C, C–D and D–E. Including each point itself, C and D have three neighbours each and are core. B and E each have two and lie within reach of a core, so they are border points. A and F remain noise. The cluster contains B, C, D and E.

先用邻域大小确定全部核心点，再检查其余点能否直接接触核心点。边界点可以加入簇，但不会向外扩展簇。

</details>

<a id="w11-l11"></a>

## L11 Would Mei like dish 1? 推荐系统

[Lecture slides](../ADS305/W11/ADS305-Lecture11-booklet-COMPLETE.pdf) · [逐页译文](../ADS305/W11/L11.md) · [Self-check](#quiz-w11-l11) · [Contents](#contents)

> Recommendation systems, on six dishes and twelve customers [p. 1](../ADS305/W11/ADS305-Lecture11-booklet-COMPLETE.pdf#page=1)

### One Home Screen Slot, One Decision 推荐位决策

> - One slot, one candidate: dish 1 for user 5 (Mei).
> - Rule: show dish 1 **only if** its predicted star beats user 5’s average, 3.5.
> - A blank is not seen, not a star of 0.
> - Only a predicted star is compared with 3.5. **A content cosine is a separate score.** [p. 4](../ADS305/W11/ADS305-Lecture11-booklet-COMPLETE.pdf#page=4)

#### The Utility Matrix 效用矩阵

> The table of ratings: one row per item, one column per user, blanks for unknown. [p. 25](../ADS305/W11/ADS305-Lecture11-booklet-COMPLETE.pdf#page=25)

> - **Explicit / implicit rating** · A typed star / a rating inferred from behaviour such as an order.
> - **Centring** · Subtracting an average from the known values of a row or column so that 0 means “at the average”. [p. 24](../ADS305/W11/ADS305-Lecture11-booklet-COMPLETE.pdf#page=24)

| Dish | U1 | U2 | U3 | U4 | U5 | U6 | U7 | U8 | U9 | U10 | U11 | U12 | Dish mean |
| ------ | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ----: | ----: | ----: | ----------: |
| D1   |  1 | – |  3 | – |  ? |  5 | – | – |  5 |  – |   4 |  – |    $18/5$ |
| D2   | – | – |  5 |  4 | – | – |  4 | – | – |   2 |   1 |   3 |    $19/6$ |
| D3   |  2 |  4 | – |  1 |  2 | – |  3 | – |  4 |   3 |   5 |  – |    $24/8$ |
| D4   | – |  2 |  4 | – |  5 | – | – |  4 | – |  – |   2 |  – |    $17/5$ |
| D5   | – | – |  4 |  3 |  4 |  2 | – | – | – |  – |   2 |   5 |    $20/6$ |
| D6   |  1 | – |  3 | – |  3 | – | – |  2 | – |  – |   4 |  – |    $13/5$ |

Mei has four known ratings. Her comparison threshold is

$$
\bar r_5=\frac{2+5+4+3}{4}=3.5.
$$

> The order of steps matters. First average the known stars only: dish 1 has five, summing to 18, so the mean is 18 ÷ 5 = 3.6. Subtract 3.6 from each known star. Only then write a 0 in the blank cells, meaning “at the average”. A common mistake is to average over all twelve cells, treating blanks as zero stars; that would give 1.5 and make every real rating look enormous. [p. 6](../ADS305/W11/ADS305-Lecture11-booklet-COMPLETE.pdf#page=6)

先确认比较的是人还是菜。用户法按每个用户的已知评分求均值，物品法按每道菜的已知评分求均值。这张表里前者沿列算，后者沿行算。

### Content-Based Recommendation 基于内容的推荐

> **Content-based filtering** · Predicting from what an item is, using its features or text. [p. 24](../ADS305/W11/ADS305-Lecture11-booklet-COMPLETE.pdf#page=24)

> It needs an item profile for each dish and a user profile of Mei’s taste. [p. 7](../ADS305/W11/ADS305-Lecture11-booklet-COMPLETE.pdf#page=7)

#### TF-IDF for Dish Descriptions 菜品描述

> Term frequency (TF) says how prominent a word is inside one description; here we divide each count by the largest count in that description, so the most frequent word scores 1. Inverse document frequency (IDF) says how rare the word is across all six descriptions: $\log_2(N\div df)$, where $df$ is the number of descriptions containing it. [p. 7](../ADS305/W11/ADS305-Lecture11-booklet-COMPLETE.pdf#page=7)

> Terms (chilli, honey, rice) with df (3, 2, 6), so IDF = (1, 1.585, 0). [p. 7](../ADS305/W11/ADS305-Lecture11-booklet-COMPLETE.pdf#page=7)

$$
idf=\left(\log_2\frac63,\log_2\frac62,\log_2\frac66\right)
=(1,\log_2 3,0).
$$

Put $a=\log_2 3\approx1.585$. Mei gave D4 five stars, so compare the two candidates with D4.

| Dish | Counts    | TF            | TF-IDF      |
| ------ | ----------- | --------------- | ------------- |
| D4   | $(1,4,2)$ | $(1/4,1,1/2)$ | $(1/4,a,0)$ |
| D1   | $(4,0,2)$ | $(1,0,1/2)$   | $(1,0,0)$   |
| D2   | $(2,2,1)$ | $(1,1,1/2)$   | $(1,a,0)$   |

$$
\begin{aligned}
\cos(D1,D4)&=\frac{1/4}{\sqrt{1/16+a^2}}\approx0.16,\\
\cos(D2,D4)&=\frac{1/4+a^2}{\sqrt{1+a^2}\sqrt{1/16+a^2}}\approx0.92.
\end{aligned}
$$

> Dish 2 reads like dish 4 (0.92); dish 1 does not (0.16). [p. 7](../ADS305/W11/ADS305-Lecture11-booklet-COMPLETE.pdf#page=7)

> Exam note: there is more than one convention for TF and for the logarithm. Use the formulas the question gives. [p. 7](../ADS305/W11/ADS305-Lecture11-booklet-COMPLETE.pdf#page=7)

rice 出现在六份描述中，对区分菜品没有贡献。D2 和 D4 的描述相似能支持推荐 D2，但 D1 和 D4 不像，也不能单凭这一点断定 Mei 讨厌 D1。

#### Mei’s Profile · Centred Stars, Averaged per Flavour 口味画像

Subtract 3.5 from Mei's ratings. D3 and D5 are light, D4 is sweet and D6 is spicy. Average deviations **within each taste** in the order spicy, light, sweet.

$$
q=\left(-0.5,\frac{-1.5+0.5}{2},1.5\right)
=(-0.5,-0.5,1.5).
$$

D1 is spicy, represented by $(1,0,0)$. Thus

$$
\cos(q,D1)=\frac{-0.5}{\sqrt{0.25+0.25+2.25}}=-0.302.
$$

> The content score is a cosine, which shows how alike two things are; it is not a predicted star and cannot be compared with Mei’s average directly. [p. 4](../ADS305/W11/ADS305-Lecture11-booklet-COMPLETE.pdf#page=4)

### User–User Collaborative Filtering 基于用户的协同过滤

> **Collaborative filtering** · Predicting from other people’s ratings: user-user compares customers, item-item compares dishes. [p. 24](../ADS305/W11/ADS305-Lecture11-booklet-COMPLETE.pdf#page=24)

> To predict Mei’s star for dish 1 by user-user filtering, find customers who rated dish 1, weight each one’s star by how similar they are to Mei, and take the weighted average: $\Sigma(\mathrm{similarity}\times\mathrm{star})\div\Sigma(\mathrm{similarity})$. Negative similarities are dropped. [p. 13](../ADS305/W11/ADS305-Lecture11-booklet-COMPLETE.pdf#page=13)

#### Three Similarities for U5 and U3 同一对用户的三种度量

> - **Jaccard similarity** · Size of the overlap divided by size of the union of the items two users rated.
> - **Cosine similarity** · The cosine of the angle between two vectors: 1 for the same direction, 0 for unrelated, negative for opposed.
> - **Centred cosine (Pearson correlation)** · Cosine similarity computed after centring each row. [p. 24](../ADS305/W11/ADS305-Lecture11-booklet-COMPLETE.pdf#page=24)

这里算的是相似度，直接用交并比。L10 用的是 Jaccard distance，需要用 1 减去交并比。

1. **Jaccard similarity.** U5 rated D3, D4, D5, D6. U3 rated D1, D2, D4, D5, D6. The intersection has 3 dishes and the union 6, giving $3/6=0.5$.
2. **Raw cosine.** Temporarily fill blanks with zero for this calculation. The shared dot product is $5(4)+4(4)+3(3)=45$. The squared norms are 54 and 75. The result is $45/\sqrt{54(75)}=0.7071$.
3. **Centred cosine.** Remove each user's typical star level. The treatment of non-overlapping dishes determines which mean and norm to use.

#### Full Rows 完整向量

> Full rows: a blank star counts as 0 after centring, so users 3 and 9 both get a weight. [p. 13](../ADS305/W11/ADS305-Lecture11-booklet-COMPLETE.pdf#page=13)

In order D1 to D6, the means are 3.5 for U5, $19/5=3.8$ for U3 and $9/2=4.5$ for U9.

$$
\begin{aligned}
v_5&=(0,0,-1.5,1.5,0.5,-0.5),\\
v_3&=(-0.8,1.2,0,0.2,0.2,-0.8),\\
v_9&=(0.5,0,-0.5,0,0,0).
\end{aligned}
$$

For U3 the dot product is $1.5(0.2)+0.5(0.2)+(-0.5)(-0.8)=0.8$. For U9 the only shared observation is D3.

$$
s_{53}=\frac{0.8}{\sqrt5\sqrt{2.8}}=0.213809,\qquad
s_{59}=\frac{(-1.5)(-0.5)}{\sqrt5\sqrt{0.5}}=0.474342.
$$

| D1 rater                |      U1 |    U3 |      U6 |    U9 |     U11 |
| ------------------------- | --------: | ------: | --------: | ------: | --------: |
| Overlap with U5         |       2 |     3 |       1 |     1 |       4 |
| Full centred similarity | −0.456 | 0.214 | −0.158 | 0.474 | −0.710 |
| Rating of D1            |       1 |     3 |       5 |     5 |       4 |

Only U3 and U9 remain. Carry the unrounded similarities into the final step.

$$
\hat r_{5,D1}
=\frac{3s_{53}+5s_{59}}{s_{53}+s_{59}}
=4.378598\ldots\approx4.4.
$$

> User 9 shares one dish, yet drives the 4.4. [p. 13](../ADS305/W11/ADS305-Lecture11-booklet-COMPLETE.pdf#page=13)

#### Shared Only 只在共同项上中心化

> Shared only: compare only the dishes both rated. It is centred cosine on the dishes both users rated. [p. 13](../ADS305/W11/ADS305-Lecture11-booklet-COMPLETE.pdf#page=13)

U5 and U3 share D4, D5 and D6. Recompute the means on the intersection. Simply dropping coordinates from Method A would leave the old means in place.

$$
\begin{aligned}
(5,4,3)-4&=(1,0,-1),\\
(4,4,3)-11/3&=(1/3,1/3,-2/3),\\
s_{53}^{\text{shared}}&=\frac{1}{\sqrt2\sqrt{2/3}}=\frac{\sqrt3}{2}=0.8660.
\end{aligned}
$$

U9 has only one shared rating. Subtracting the one-element mean leaves zero length, so its shared-only cosine is **undefined**. U1 and U11 have negative similarities and U6 has only one overlap. U3 is the only eligible neighbour.

$$
\hat r_{5,D1}=\frac{0.8660(3)}{0.8660}=3.0.
$$

分母不能省。一个邻居时，加权平均一定回到该邻居的原始评分。若所有邻居都不合格，应启用后备方法，不能把分母为零解释为预测零星。

### Item–Item Collaborative Filtering 基于物品的协同过滤

> Item-item filtering turns the problem around: instead of finding customers like Mei, find dishes like dish 1, and use Mei’s own stars for those dishes. The similarity of dish 1 with each dish Mei rated comes from the centred cosine of their rows. [p. 15](../ADS305/W11/ADS305-Lecture11-booklet-COMPLETE.pdf#page=15)

| Dish | Centred values at observed user positions              | Squared norm |
| ------ | -------------------------------------------------------- | -------------: |
| D1   | U1 −2.6, U3 −0.6, U6 1.4, U9 1.4, U11 0.4            |         11.2 |
| D6   | U1 −1.6, U3 0.4, U5 0.4, U8 −0.6, U11 1.4            |          5.2 |
| D3   | U1 −1, U2 1, U4 −2, U5 −1, U7 0, U9 1, U10 0, U11 2 |           12 |

For D1 and D6, the common raters are U1, U3 and U11. For D1 and D3, they are U1, U9 and U11. The full vector norms include all observed deviations.

$$
\begin{aligned}
s_{16}&=\frac{(-2.6)(-1.6)+(-0.6)(0.4)+(0.4)(1.4)}
{\sqrt{11.2}\sqrt{5.2}}=\frac{4.48}{\sqrt{58.24}}=0.587040,\\
s_{13}&=\frac{(-2.6)(-1)+(1.4)(1)+(0.4)(2)}
{\sqrt{11.2}\sqrt{12}}=\frac{4.8}{\sqrt{134.4}}=0.414039.
\end{aligned}
$$

> Keep only positive similarities. Dishes 6 and 3 qualify (0.59 and 0.41), and Mei gave them 3 and 2 stars, so the prediction is $(0.59\times3+0.41\times2)\div(0.59+0.41)=2.6$. [p. 15](../ADS305/W11/ADS305-Lecture11-booklet-COMPLETE.pdf#page=15)

D4 和 D5 的相似度为负，D2 没有 Mei 的评分，三道菜都不参与加权。用未取整的相似度计算如下。

$$
\boxed{\hat r_{5,D1}=\frac{3s_{16}+2s_{13}}{s_{16}+s_{13}}
=2.586407\ldots\approx2.6.}
$$

D6 有 5 个评分，D3 有 8 个评分，各自与 D1 的共同评分人数都为 3。点积看对齐的位置，完整向量的范数仍使用本行所有已评分位置。

### Trust the Score with the Most Evidence 决策与冷启动

| Evidence          |     Score | Interpretation                                                |
| ------------------- | ----------: | --------------------------------------------------------------- |
| Taste profile     |    −0.30 | Weak match to spicy food, on a cosine scale.                  |
| Full user vectors | 4.4 stars | Driven by U9 with one overlapping dish.                       |
| Shared-only users | 3.0 stars | Only U3 is eligible.                                          |
| Item neighbours   | 2.6 stars | Two positively related dishes, each with three common raters. |

> Drop 4.4 for the thin overlap. Trust 2.6. It is below 3.5, so dish 1 does not get the slot. Content agrees: the cosine is negative. [p. 17](../ADS305/W11/ADS305-Lecture11-booklet-COMPLETE.pdf#page=17)

> - **Cold start** · A new user (empty column) or new item (empty row) with no ratings to work from.
> - **Hybrid** · A recommender that blends content-based and collaborative scores. [p. 24](../ADS305/W11/ADS305-Lecture11-booklet-COMPLETE.pdf#page=24)

> **Cold start** hits a new customer (an empty column: show popular dishes instead) and a new dish (an empty row: score it by content, which needs no ratings). **Thin overlap** hits any similarity built from very few shared dishes, like user 9’s single shared dish; the fix is to require a minimum overlap before a similarity counts. [p. 16](../ADS305/W11/ADS305-Lecture11-booklet-COMPLETE.pdf#page=16)

### RMSE and Precision@3 Can Pick Different Models 评分与排序

> - **RMSE** · Root mean squared error: the typical size of the gap between predicted and true values.
> - **Precision@k, recall@k** · Share of the top k that are relevant; share of all relevant items that appear in the top k. [p. 24](../ADS305/W11/ADS305-Lecture11-booklet-COMPLETE.pdf#page=24)

> - Held out: all six of user 11’s stars. n = 6 for RMSE. Nothing of user 11 is used to train.
> - Relevant means a held-out star of 4 or 5. That is D1, D3, and D6. Three relevant dishes. [p. 18](../ADS305/W11/ADS305-Lecture11-booklet-COMPLETE.pdf#page=18)

$$
RMSE=\sqrt{\frac1n\sum_i(\hat r_i-r_i)^2},\quad
P@k=\frac{|\text{top }k\cap\text{relevant}|}{k},\quad
R@k=\frac{|\text{top }k\cap\text{relevant}|}{|\text{relevant}|}.
$$

| Model | RMSE | Top 3      | Precision@3 | Recall@3 |
| ------- | -----: | ------------ | ------------: | ---------: |
| A     | 0.79 | D3, D4, D6 |       $2/3$ |    $2/3$ |
| B     | 1.12 | D1, D3, D6 |       $3/3$ |    $3/3$ |

For A, the squared errors in rank order are $0.25,2.56,0.25,0.36,0.09,0.25$. They give $\sqrt{3.76/6}=0.792$. Choose A for accurate stars and B for the displayed list. At $k=2$, A retrieves one relevant dish, so precision becomes $1/2$ and recall $1/3$.

> The home-screen decision needs precision@k. A single predicted star needs RMSE. [p. 18](../ADS305/W11/ADS305-Lecture11-booklet-COMPLETE.pdf#page=18)

### Train on Earlier Stars, Test on Later Ones 按时间划分

> When ratings have times, the test must respect them. In the example Mei rated D6, then D3, then D5, then D4. A time-ordered split trains on the earlier stars (D6 and D3) and tests on D5, so the profile never contains the future. [p. 21](../ADS305/W11/ADS305-Lecture11-booklet-COMPLETE.pdf#page=21)

> Leakage has two forms. Sample leakage, on the previous slide, puts the wrong rows in the training set. Feature leakage builds a column from the label, or from the test period, so it leaks even when the rows are split correctly. [p. 21](../ADS305/W11/ADS305-Lecture11-booklet-COMPLETE.pdf#page=21)

预测第 3 周的 D5 时，D4 是后来的评分，不能入训练集。若特征使用 D5 的平均星级，也只能用第 3 周前其他用户已经给出的评分。

#### Matrix Factorisation and Latent Factors 矩阵分解与潜在因子

> - **Matrix factorisation** · Summarising a rating table by two small tables of latent factors.
> - **Latent factors** · Learned numbers per item and per user whose dot product predicts a rating. [p. 24](../ADS305/W11/ADS305-Lecture11-booklet-COMPLETE.pdf#page=24)

> Each dish and user gets a two-number taste vector (latent factors), learned from known stars only. A predicted star is their dot product: multiply matching entries, then add. [p. 23](../ADS305/W11/ADS305-Lecture11-booklet-COMPLETE.pdf#page=23)

A rank-2 factorization represents $R_{6\times12}\approx P_{6\times2}Q_{2\times12}$. It stores $6(2)+2(12)=36$ factor entries. Predict a cell using the dot product of the dish row and user column. Fit the model on the set $\Omega$ of observed ratings, for example by minimizing

$$
\sum_{(i,u)\in\Omega}\left(r_{iu}-P_{i,:}Q_{:,u}\right)^2.
$$

> Matrix factorisation summarises the 72 cells with $6\times2+2\times12=36$ learned numbers. [p. 23](../ADS305/W11/ADS305-Lecture11-booklet-COMPLETE.pdf#page=23)

#### An Accurate List Can Still Narrow What People See 列表多样性

> - **Filter bubble** · A narrowing list that only repeats what a person already liked.
> - **Diversity** · How many different kinds of item appear in a list.
> - **A/B test** · Showing two versions to random halves of users and comparing what they do. [p. 24](../ADS305/W11/ADS305-Lecture11-booklet-COMPLETE.pdf#page=24)

A recommender should also be checked for repetitive exposure and lack of diversity. Count distinct flavours in the top $k$ and show users which previous choices influenced the ranking.

<a id="quiz-w11-l11"></a>

### Self-check 补充自测 · A Time Cutoff · 推荐时点

Mei rated D6, D3, D5 and D4 in that order. To predict D5 just before its rating arrives, a colleague builds her profile using D6, D3 and D4. The D5 cell is hidden. Is the evaluation valid?

<details><summary>Show answer · 展开答案与中文提示</summary>

D4 was rated later, so its presence leaks future information. Build Mei’s profile from D6 and D3. Restrict other users’ records and learned statistics to what was available at the same cutoff. Retrieve the hidden D5 rating only after recording the prediction.

只遮住目标格还不够。把时钟拨回预测前一刻，再检查用户画像、物品均值和近邻各自能用到哪些记录。

</details>

<a id="w12-l12"></a>

## L12 Review: one pipeline, eleven lectures 复习与分步解题

[Lecture slides](../ADS305/W12/ADS305-Lecture12-booklet-COMPLETE.pdf) · [逐页译文](../ADS305/W12/L12.md) · [Self-check](#quiz-w12-l12) · [Contents](#contents)

> How the whole module fits together, and how the final examination asks about it [p. 1](../ADS305/W12/ADS305-Lecture12-booklet-COMPLETE.pdf#page=1)

### The Final Paper 试卷结构与时间

> Time allowed: 2 hours. Total: 100 marks. Answer all nine questions. Closed book; a calculator is allowed. **Show your working**: method marks are awarded for correct steps, and an earlier error is carried forward. Give numerical answers to **three decimal places** unless told otherwise. [p. 23](../ADS305/W12/ADS305-Lecture12-booklet-COMPLETE.pdf#page=23)

**Seven sections, nine questions** · 第五部分含 Q5、Q6 和 Q7，设计题为 Q8 和 Q9。下表按第 18 页保留七部分的名称，时间列是预留 5 分钟检查的练习安排。

| Section | Task | Marks | Practice (min) | Mainly from |
| --- | --- | ---: | ---: | --- |
| 1 | Module concepts, fill in the blanks | 10 | 10 | All lectures |
| 2 | Web data collection, Python fill in the blanks | 10 | 11 | [L4](#w4-l4) |
| 3 | Sampling and validation, Python logic bugs | 20 | 23 | [L3](#w3-l3), [L9](#w9-l9) |
| 4 | Recommender computation | 12 | 14 | [L7](#w7-l7), [L11](#w11-l11) |
| 5 | Learning analysis, three questions of 8 | 24 | 29 | L7–L10 |
| 6 | Pattern recognition for recommendation, design | 12 | 14 | L7–L11 |
| 7 | Using AI to design a recommender | 12 | 14 | [L4](#w4-l4), [L11](#w11-l11) |
| 1–7 | **Total before checking** | **100** | **115** | **5 minutes left** |

**Booklet index.** Questions A occupy pp. 23–26, B pp. 27–29 and C pp. 30–32. The corresponding worked keys start on pp. 33, 37 and 41.

### Section 1 · Concept Blanks 概念填空

> - Ten blanks, 1 mark each, from any lecture. Each answer is one term or a short phrase.
> - **Use the module’s exact term**: stratified, not “balanced”; bootstrap, not “random”.
> - Read the whole sentence: the grammar often tells you whether a noun or an adjective is needed.
> - Numbers count too: the IDF of a word in every document is 0.
> - Revise from the definitions on Lecture 1–11 slides, especially the first slide on each topic. [p. 18](../ADS305/W12/ADS305-Lecture12-booklet-COMPLETE.pdf#page=18)

#### Mock Paper A · Module Concepts

> 1. Collecting, processing, analysing and gaining useful insight from data is called `__________`.
> 2. An attribute whose values are names with no order, such as a shirt’s colour, is a `__________` attribute.
> 3. Supermarket receipts, where each record is the collection of items bought together, are an example of `__________` data.
> 4. A graph stored as a table whose entry in row i and column j is 1 when nodes i and j are linked is an `__________`.
> 5. Drawing a random sample separately from each group, so that every group is represented, is `__________` sampling.
> 6. Replacing each value of a numeric attribute by the interval of its range that it falls in is called `__________`. [p. 23](../ADS305/W12/ADS305-Lecture12-booklet-COMPLETE.pdf#page=23)

> 7. Subtracting a column’s minimum and dividing by the difference between its maximum and minimum is `__________` normalisation.
> 8. With IDF = log(N / n), a word that appears in every one of the N documents has an IDF of `__________`.
> 9. Replacing a categorical attribute by one 0/1 column per category is `__________` encoding.
> 10. Applying log(1 + x) instead of log x avoids an undefined value when x = `__________`. [p. 24](../ADS305/W12/ADS305-Lecture12-booklet-COMPLETE.pdf#page=24)

<details><summary>Mark scheme · 展开 A 卷原答案</summary>

> 1. Data mining (Lecture 1).
> 2. Nominal, or categorical (Lecture 2).
> 3. Set, or market-basket (Lecture 2).
> 4. Adjacency matrix (Lecture 2).
> 5. Stratified (Lecture 3).
> 6. Binning, or discretisation (Lectures 2 and 7).
> 7. Min-max (Lectures 3 and 7).
> 8. 0 (Lectures 3 and 7).
> 9. One-hot (Lecture 7).
> 10. 0 (Lecture 7). [p. 33](../ADS305/W12/ADS305-Lecture12-booklet-COMPLETE.pdf#page=33)

</details>

#### Mock Paper B · Module Concepts

> 1. The file a website uses to tell crawlers which pages they may visit is `__________`.
> 2. In BeautifulSoup, `__________` returns the first matching element, while find_all returns every match.
> 3. A chart that compares the median and spread of several groups side by side is a `__________`.
> 4. Anscombe’s quartet has four data sets with almost identical `__________` but very different shapes when plotted.
> 5. In a distributed file system, each file is split into chunks that are stored, with copies, on `__________` servers.
> 6. In MapReduce, the step between Map and Reduce that brings together all values with the same key is `__________`.
> 7. Unlike Hadoop MapReduce, which writes each step’s results to disk, Spark keeps intermediate data in `__________`.
> 8. The training points nearest an SVM’s separating line are its `__________`.
> 9. A decision tree chooses the split with the largest `__________`: the parent’s impurity minus the weighted impurity of the children.
> 10. Bagging fits each model on a `__________` sample, drawn from the training rows with replacement. [p. 27](../ADS305/W12/ADS305-Lecture12-booklet-COMPLETE.pdf#page=27)

<details><summary>Mark scheme · 展开 B 卷原答案</summary>

> 1. robots.txt (Lecture 4).
> 2. find (Lecture 4).
> 3. Boxplot (Lecture 5).
> 4. Summary statistics (mean, variance, correlation) (Lecture 5).
> 5. Chunk (Lecture 6).
> 6. Shuffle; accept “group by key” or “sort and shuffle” (Lecture 6).
> 7. Memory (Lecture 6).
> 8. Support vectors (Lecture 8).
> 9. Gain, or information gain (Lecture 8).
> 10. Bootstrap (Lecture 8). [p. 37](../ADS305/W12/ADS305-Lecture12-booklet-COMPLETE.pdf#page=37)

</details>

#### Mock Paper C · Module Concepts

> 1. Subtracting each user’s mean rating from that user’s ratings is `__________` normalisation, or centring.
> 2. Sampling reduces the number of records; reducing the number of attributes is called `__________`.
> 3. A feature that uses information not available at the moment of prediction causes `__________`.
> 4. In k-fold cross-validation, every row is used for testing exactly `__________`.
> 5. Precision for the positive class is TP divided by `__________`.
> 6. An ROC curve plots the true positive rate against the `__________` rate as the threshold changes.
> 7. k-means assigns each point to its nearest `__________`.
> 8. In DBSCAN, a point with at least minPts neighbours within distance ε is a `__________` point.
> 9. Recommending items whose features match those of items a user liked is `__________` recommendation.
> 10. A new user with no ratings, or a new item with no ratings, is the `__________` problem. [p. 30](../ADS305/W12/ADS305-Lecture12-booklet-COMPLETE.pdf#page=30)

<details><summary>Mark scheme · 展开 C 卷原答案</summary>

> 1. Row (Lecture 3).
> 2. Dimensionality reduction (Lecture 3).
> 3. Leakage, or feature leakage (Lectures 7 and 9).
> 4. Once (Lecture 9).
> 5. TP + FP (Lecture 9).
> 6. False positive (Lecture 9).
> 7. Centroid (Lecture 10).
> 8. Core (Lecture 10).
> 9. Content-based (Lecture 11).
> 10. Cold-start (Lecture 11). [p. 41](../ADS305/W12/ADS305-Lecture12-booklet-COMPLETE.pdf#page=41)

</details>

### Section 2 · Trace the HTML Before You Fill the Code 网页数据收集

> 1. Read the HTML: which tag, id and class hold the data?
> 2. Read the code top to bottom, naming what each variable holds: a page, a soup, a list of elements, one element, a string.
> 3. Fill each blank to match: `find` for one element, `find_all` for a list, `class_=`, `.text.strip()`, `["href"]`, `.parent`.
> 4. Run the program in your head on the given HTML and check the expected output. [p. 19](../ADS305/W12/ADS305-Lecture12-booklet-COMPLETE.pdf#page=19)

| Paper          | Decisive operations                                                                                                                         | Expected output                                                                |
| ---------------- | --------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| A · Books     | Find the results container, iterate over `article` tags of class `book`, strip the currency symbol, convert to float and test `price < 20`. | *Data Science from Scratch* at 18.5 and *Naked Statistics* at 9.99             |
| B · Jobs      | Iterate over `a` tags, test `"Apply" in link.text`, find the role inside `link.parent` and read `link["href"]`.                             | Data Analyst at `https://jobs.example.com/apply/101` and ML Engineer at `https://jobs.example.com/apply/102` |
| C · Catalogue | Initialize the list once, loop over `range(1, 4)`, insert the current page number, inspect each `h3` and append titles containing Python.   | 3 matches, in order *Python Basics*, *Python for Finance*, *Advanced Python*   |

**Mark scheme · A / B / C** · 以下三行依次对应三套题的十个空。

> (1) `BeautifulSoup`; (2) `get`; (3) `content`; (4) `html.parser`; (5) `id`; (6) `find_all`; (7) `book`; (8) `strip`; (9) `float`; (10) `<`. [p. 33](../ADS305/W12/ADS305-Lecture12-booklet-COMPLETE.pdf#page=33)

> (1) `import`; (2) `BeautifulSoup`; (3) `find_all`; (4) `a`; (5) `in`; (6) `text`; (7) `parent`; (8) `class_`; (9) `"href"`; (10) `2`. [p. 37](../ADS305/W12/ADS305-Lecture12-booklet-COMPLETE.pdf#page=37)

> (1) `[]`; (2) `range`; (3) `4`; (4) `{n}`; (5) `content`; (6) `find_all`; (7) `h3`; (8) `in`; (9) `append`; (10) `len`. [p. 41](../ADS305/W12/ADS305-Lecture12-booklet-COMPLETE.pdf#page=41)

### Section 3 · Compare Every Line with the Claim 逐行检查抽样与验证

> Four mistakes, 5 marks each: about 2 for the line and the problem, 3 for why it matters and a working correction. [p. 19](../ADS305/W12/ADS305-Lecture12-booklet-COMPLETE.pdf#page=19)

> - How was the sample drawn? First N rows of a sorted file? A rare class without stratification?
> - What was fitted before the split? Scalers, imputers, PCA and feature selection belong inside the training folds.
> - Does the split match the claim? Future weeks need a time split; new users need a split by user.
> - Where is the score computed, and is it the right metric? Training accuracy, or accuracy on a rare class, flatters the model. [p. 19](../ADS305/W12/ADS305-Lecture12-booklet-COMPLETE.pdf#page=19)

下表行号均对应课件里的带编号代码。先找出题目要估计的对象，再看代码实际用了哪些行。

#### Paper A · Members Sorted by Registration Date

> A gym chain holds 10,000 member records, sorted by sign-up date (the oldest first). About 5% of members cancel within a year (churn = 1). An analyst wants a 2,000-member random sample to estimate how well a model can predict cancellation for future members. The script below contains four mistakes in sampling or validation. For each, give the line number, explain why it is wrong, and give a correction. Each mistake is worth 5 marks. [p. 24](../ADS305/W12/ADS305-Lecture12-booklet-COMPLETE.pdf#page=24)

| Lines  | Effect                                                                    | Correction                                                                                               |
| -------- | --------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| 6      | Taking the first 2,000 overrepresents early registrations.                | For the requested random sample use `df.sample(n=2000, random_state=0)`.                                 |
| 8      | Fitting a scaler before the split uses the held-out means and spreads.    | Put `StandardScaler()` and `LogisticRegression()` in a pipeline fitted after the split.                  |
| 9      | With about 5% churn, random folds can have unstable positive proportions. | Use `stratify=y` for a random holdout. For a genuinely future cohort, reserve later registrations first. |
| 11–12 | The reported score uses the rows that fitted the model.                   | Predict on `X_test` and compare with `y_test`. Report recall or $F_1$ for churn.                         |

#### Paper B · Rare Defaults and Feature Selection

> A bank has 600 loan applications with 20 numeric columns; about 10% defaulted (label = 1). The file is sorted by label. The analyst wants to choose how many columns to keep (5, 10 or 15) and to report an honest estimate of performance on future applications, where catching defaulters matters most. Find four mistakes; for each give the line, the reason and a correction (5 marks each). [p. 28](../ADS305/W12/ADS305-Lecture12-booklet-COMPLETE.pdf#page=28)

| Lines  | Effect                                                                           | Correction                                                                                       |
| -------- | ---------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| 5      | Label-sorted folds can contain no defaulters.                                    | `StratifiedKFold(n_splits=5, shuffle=True, random_state=0)`                                      |
| 8      | Selecting the best columns before CV lets validation labels choose the features. | Put `SelectKBest(f_classif, k=k)` and the classifier in the same pipeline for every fold.        |
| 9      | Always predicting no default gives 90% accuracy while finding no defaulters.     | Use `scoring="f1"` or a recall criterion justified by the cost.                                  |
| 10–11 | Reporting the largest tuning score overstates expected performance.              | Select on development folds and report an untouched test result, or use nested cross-validation. |

#### Paper C · Future Weeks and Unseen Users

> A streaming service has 900 weekly records over the last year, several per user, with columns date, user_id, spend, visits (some missing) and churn. It wants to know how well a model trained on past weeks will predict churn for new users in future weeks. Find four mistakes; for each give the line, the reason and a correction (5 marks each). [p. 31](../ADS305/W12/ADS305-Lecture12-booklet-COMPLETE.pdf#page=31)

| Line | Effect                                                        | Correction                                                                                          |
| ------ | --------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| 4    | The target survives in $X$ and gives away the answer.         | `X = df.drop(columns=["churn", "date", "user_id"])`. Retain dates and IDs separately for splitting. |
| 5    | Full-table mean imputation leaks held-out observations.       | Fit `SimpleImputer()` in each training fold as part of the pipeline.                                |
| 6    | Shuffled rows let weeks from one person appear on both sides. | Use grouped folds and supply `groups=df["user_id"]` for an unseen-user claim.                       |
| 7    | Random splitting can train on future weeks.                   | Use a chronological cutoff or forward validation.                                                   |

**Combining both requirements 补充推导.** If the claim is specifically about *new users in future weeks*, impose both conditions. For a cutoff $t$, use rows dated before $t$ for training and evaluate later rows only for people who had no earlier records.

```python
def split_future_new_users(df, cutoff):
    train = df.loc[df["date"] < cutoff].copy()
    future = df["date"] >= cutoff
    unseen = ~df["user_id"].isin(train["user_id"])
    test = df.loc[future & unseen].copy()
    return train, test
```

This assumes valid comparable dates and stable user identifiers. Confirm the test set has sufficient rows and positive cases. The excluded later rows from existing users answer a different question.

### Section 4 · Recommender Computation 推荐计算

> - Write the means, centred vectors or TF-IDF vectors first: they carry **method marks**.
> - Show each dot product and each norm before the cosine.
> - Keep only the neighbours the question allows (for example, the two most positive) and use the ratings it names (raw or centred).
> - Give **three decimal places**, and keep unrounded values until the end.
> - An earlier arithmetic slip is carried forward: later correct steps still earn marks. [p. 19](../ADS305/W12/ADS305-Lecture12-booklet-COMPLETE.pdf#page=19)

#### Paper A · Content-Based Recommendation with TF-IDF 内容推荐

> An online-course platform describes each course by three terms, in the order (python, statistics, design). Its reference collection has N = 16 course descriptions; python appears in 2 of them, statistics in 4 and design in 8. The term counts of three courses are: [p. 25](../ADS305/W12/ADS305-Lecture12-booklet-COMPLETE.pdf#page=25)

> A learner completed only C1, so the learner’s profile is C1’s TF-IDF vector. [p. 25](../ADS305/W12/ADS305-Lecture12-booklet-COMPLETE.pdf#page=25)

**1. IDF.** Apply the base and the denominator specified in the question.

$$
idf=\left(\log_2\frac{16}2,\log_2\frac{16}4,\log_2\frac{16}8\right)=(3,2,1).
$$

**2. Within-document TF.** Divide by the maximum count in that course. Multiply component by component by the IDF.

| Course | Counts    | Maximum | TF          | TF-IDF      |
| -------- | ----------- | --------: | ------------- | ------------- |
| C1     | $(2,1,2)$ |       2 | $(1,1/2,1)$ | $(3,1,1)$   |
| C2     | $(4,4,2)$ |       4 | $(1,1,1/2)$ | $(3,2,1/2)$ |
| C3     | $(0,3,3)$ |       3 | $(0,1,1)$   | $(0,2,1)$   |

**3. Dot products and lengths.**

$$
\begin{aligned}
\lVert C1\rVert&=\sqrt{9+1+1}=\sqrt{11},\\
\lVert C2\rVert&=\sqrt{9+4+1/4}=\sqrt{13.25},\quad
\lVert C3\rVert=\sqrt5,\\
C1^\top C2&=9+2+0.5=11.5,\qquad C1^\top C3=0+2+1=3.
\end{aligned}
$$

**4. Rank.**

$$
s_{12}=\frac{11.5}{\sqrt{11}\sqrt{13.25}}=\boxed{0.953},
\qquad
s_{13}=\frac{3}{\sqrt{11}\sqrt5}=\boxed{0.405}
\quad\text{(rounded)}.
$$

Recommend **C2 first**. The student has already completed C1, so a self-similarity of 1 is irrelevant.

#### Paper B · User–User Collaborative Filtering 播客节目

> A podcast app has 1–5 star ratings. Predict listener X’s rating of episode E4. [p. 28](../ADS305/W12/ADS305-Lecture12-booklet-COMPLETE.pdf#page=28)

> Compute each listener’s mean over **E1–E3 only**, centre their E1–E3 ratings, and compute the cosine similarity of the centred vectors. Choose the two listeners with the **highest positive similarity**, and predict $\hat r_{X4}=\sum s_{Xy}r_{y4}/\sum s_{Xy}$ using their **raw E4 ratings**. [p. 28](../ADS305/W12/ADS305-Lecture12-booklet-COMPLETE.pdf#page=28)

| Listener | E1, E2, E3 | Mean | Centred vector | E4 |
| ---------- | ------------ | -----: | ---------------- | ---: |
| X        | 5, 2, 2    |    3 | $(2,-1,-1)$    |  ? |
| P        | 4, 2, 3    |    3 | $(1,-1,0)$     |  5 |
| Q        | 4, 4, 1    |    3 | $(1,1,-2)$     |  3 |
| S        | 1, 4, 4    |    3 | $(-2,1,1)$     |  1 |

$$
\begin{aligned}
s_{XP}&=\frac{2(1)+(-1)(-1)+(-1)(0)}{\sqrt6\sqrt2}
=\frac{\sqrt3}2,\\
s_{XQ}&=\frac{2(1)+(-1)(1)+(-1)(-2)}{\sqrt6\sqrt6}
=\frac12,\\
s_{XS}&=\frac{-4-1-1}{\sqrt6\sqrt6}=-1.
\end{aligned}
$$

Keep P and Q because both similarities are positive. Weight the **raw** E4 ratings and divide by the sum of the weights.

$$
\hat r_{X4}
=\frac{5(\sqrt3/2)+3(1/2)}{\sqrt3/2+1/2}
=\frac{5\sqrt3+3}{\sqrt3+1}
=6-\sqrt3\approx\boxed{4.268}.
$$

结果应落在 3 和 5 之间，而且更接近权重较大的 P 给出的 5。S 虽然相似度的绝对值最大，但方向相反，不满足正相似度条件。

#### Paper C · Item–Item Collaborative Filtering with a Missing Rating 缺失评分

> Rows are films, columns are users; predict user X’s rating of film T. [p. 31](../ADS305/W12/ADS305-Lecture12-booklet-COMPLETE.pdf#page=31)

> Compute each film’s mean from its **observed ratings only**; subtract it from observed entries and set unknown entries to 0 **after centring**; compute cosine similarity over the **full four-value rows**. Choose the two films most positively similar to T that X has rated, and predict $\hat r_{XT}=\sum s_{Tj}r_{Xj}/\sum s_{Tj}$ from X’s raw ratings. [p. 31](../ADS305/W12/ADS305-Lecture12-booklet-COMPLETE.pdf#page=31)

| Film | Raw ratings |   Mean | Centred row     |  Squared norm |
| ------ | ------------- | -------: | ----------------- | --------------: |
| T    | 2, 4, 3, ?  |      3 | $(-1,1,0,0)$    |             2 |
| J    | 1, 5, 3, 4  | $13/4$ | $(-9,7,-1,3)/4$ | $140/16=8.75$ |
| K    | 2, 4, 4, 3  | $13/4$ | $(-5,3,3,-1)/4$ |  $44/16=2.75$ |
| L    | 5, 1, –, 2 |  $8/3$ | $(7,-5,0,-2)/3$ |   $78/9=26/3$ |

The final two entries of centred T are zero for different reasons. U3 gave exactly the mean. X has no rating. The first two coordinates therefore determine every dot product.

$$
\begin{aligned}
s_{TJ}&=\frac{9/4+7/4}{\sqrt2\sqrt{8.75}}=\frac4{\sqrt{17.5}}\approx0.956,\\
s_{TK}&=\frac{5/4+3/4}{\sqrt2\sqrt{2.75}}=\frac2{\sqrt{5.5}}\approx0.853,\\
s_{TL}&=\frac{-7/3-5/3}{\sqrt2\sqrt{26/3}}=\frac{-4}{\sqrt{52/3}}\approx-0.961.
\end{aligned}
$$

Keep J and K. Use X's ratings 4 and 3. Store the exact similarities until the final calculation.

$$
\hat r_{XT}=\frac{4(4/\sqrt{17.5})+3(2/\sqrt{5.5})}
{4/\sqrt{17.5}+2/\sqrt{5.5}}
=3.528574\ldots\approx\boxed{3.529}.
$$

B 卷选人，C 卷选物。B 卷的 E4 不参与三项均值，C 卷其他影片中 X 已经给出的评分却要参与各自的行均值和范数。先读清相似度在哪些坐标上计算。

### Section 5 · Learning Analysis 九道分析题

> 1. **Diagnose**: name the problem (overfitting, scale, leakage, a rare class, a poor k).
> 2. **Explain with the numbers given**: point to the training–validation gap, the distance that dominates, or the metric that hides the failure.
> 3. **Fix**: give a concrete remedy and how its setting is chosen (on validation data, never the test set). [p. 20](../ADS305/W12/ADS305-Lecture12-booklet-COMPLETE.pdf#page=20)

#### Paper A · Distance, Depth and Variance

**Q5 · k-NN and feature scale**

> A gym predicts whether a member renews, with 5-NN on three columns: age (18–70 years), annual spend (¥0–20,000; standard deviation ¥4,000) and visits per week (0–7; standard deviation 1.5). Validation accuracy is 0.62 on the raw columns and 0.78 after standardising each column with training-set statistics. [p. 25](../ADS305/W12/ADS305-Lecture12-booklet-COMPLETE.pdf#page=25)

> Two members of the same age differ by ¥3,000 in spend and by 4 visits a week. [p. 25](../ADS305/W12/ADS305-Lecture12-booklet-COMPLETE.pdf#page=25)

$$
d_{\rm raw}=\sqrt{3000^2+4^2}\approx3000.003,\quad
d_z=\sqrt{(3000/4000)^2+(4/1.5)^2}\approx2.770.
$$

> (b) On raw columns spend dominates every distance (visits change the distance by 0.003), so the neighbours are chosen almost by spend alone [2]. Standardising puts the columns on comparable scales, so visits, which relate to renewal, can influence the neighbours [1]. [p. 34](../ADS305/W12/ADS305-Lecture12-booklet-COMPLETE.pdf#page=34)

训练集以外的记录不能用来估计均值和标准差，否则验证数据会影响模型。

**Q6 · Tree depth**

> - (a) Depth 4: it has the highest validation accuracy, 0.84 [2]. Choosing by training accuracy would pick 16.
> - (b) Overfitting: the tree keeps splitting until it fits every training row (1.00), including noise, so leaves hold very few rows and the rules do not generalise; validation accuracy falls to 0.72 [3].
> - (c) Any two, with a reason [1.5 each]: a minimum number of rows per leaf; pruning; a random forest or bagging, whose vote over bootstrap trees reduces variance (Lecture 8). [p. 35](../ADS305/W12/ADS305-Lecture12-booklet-COMPLETE.pdf#page=35)

**Q7 · PCA before classification**

> Logistic regression on all 50 columns reaches validation accuracy 0.91; on the 6 components it reaches 0.74. [p. 26](../ADS305/W12/ADS305-Lecture12-booklet-COMPLETE.pdf#page=26)

> - (a) PCA keeps the directions of largest variance; it never sees the label. Variance is not the same as usefulness for predicting faults, so 95% of the variance need not hold 95% of the predictive information [3].
> - (b) The fault signal is probably in low-variance directions that were dropped, e.g. a small but consistent shift in a few sensors [2]. [p. 35](../ADS305/W12/ADS305-Lecture12-booklet-COMPLETE.pdf#page=35)

> Treat the number of components as a setting chosen by validation score (with PCA fitted inside the training folds), not by a variance threshold alone; or compare with the model on all columns [p. 35](../ADS305/W12/ADS305-Lecture12-booklet-COMPLETE.pdf#page=35)

#### Paper B · Rare Events, Leakage and Clustering

**Q5 · A rare class**

> A card company checks 10,000 transactions, of which 100 are fraudulent. Model A labels every transaction “not fraud”. Model B, at threshold 0.5, flags 200 transactions, 60 of them fraudulent. [p. 28](../ADS305/W12/ADS305-Lecture12-booklet-COMPLETE.pdf#page=28)

| Model | TP |  FP |  FN |    TN | Accuracy | Precision | Recall | $F_1$ |
| ------- | ---: | ----: | ----: | ------: | ---------: | ----------: | -------: | ------: |
| A     |  0 |   0 | 100 | 9,900 |      99% | Undefined |      0 |     0 |
| B     | 60 | 140 |  40 | 9,760 |    98.2% |      0.30 |   0.60 |  0.40 |

> (c) Accuracy prefers the useless Model A, so do not choose by accuracy. Lower the threshold to raise recall, choosing it on validation data by the expected cost of misses and checks (or by a target recall). [2] [p. 38](../ADS305/W12/ADS305-Lecture12-booklet-COMPLETE.pdf#page=38)

**Q6 · A leaked feature**

> A hospital predicts whether a patient will be readmitted within 30 days of discharge. One column is “number of follow-up calls made in the 30 days after discharge”. [p. 29](../ADS305/W12/ADS305-Lecture12-booklet-COMPLETE.pdf#page=29)

> - (a) Feature leakage: the call count is only known after discharge, and patients who are readmitted get more calls, so the column carries the answer [3].
> - (b) The validation rows were built the same way, with the future column filled in, so the leak helped there too; in use the column is not yet known at prediction time [2]. [p. 39](../ADS305/W12/ADS305-Lecture12-booklet-COMPLETE.pdf#page=39)

> Rule: use only information available at the moment of prediction [1.5]. Check: for each column, record when it becomes known, and treat a suspiciously high score as a warning; split by time [1.5]. [p. 39](../ADS305/W12/ADS305-Lecture12-booklet-COMPLETE.pdf#page=39)

**Q7 · k-means** · WCSS 依次为 $1000,520,310,260,235,220$。

> - (a) Income is measured in thousands of yuan and age in tens of years, so income dominates the Euclidean distance [2]. Standardise both columns before clustering [1].
> - (b) Drops: 480, 210, 50, 25, 15 [2]. The large drops stop after k = 3, so choose k = 3 [1].
> - (c) k-means only reaches a local optimum that depends on the starting centroids; keep the run with the lowest within-cluster sum of squares [2]. (Lecture 10.) [p. 39](../ADS305/W12/ADS305-Lecture12-booklet-COMPLETE.pdf#page=39)

#### Paper C · Probabilities, Ensembles and Density

**Q5 · Linear or logistic regression**

> A lender codes default as 1 and repayment as 0. A linear regression on past loans gives two new applicants the scores −0.12 and 1.08. A logistic regression gives log-odds = −2 + 0.8 × (missed payments). [p. 31](../ADS305/W12/ADS305-Lecture12-booklet-COMPLETE.pdf#page=31)

> (a) A straight line is not bounded: it gives values below 0 and above 1, so they are scores, not probabilities [2]. [p. 42](../ADS305/W12/ADS305-Lecture12-booklet-COMPLETE.pdf#page=42)

$$
z=-2+0.8(3)=0.4,\qquad p=\frac1{1+e^{-0.4}}=0.599.
$$

> Each extra missed payment multiplies the odds of default by $e^{0.8}=2.226$ (an association, not a cause) [2]. A threshold, chosen on validation data by the costs of each error, turns the probability into a decision [1]. [p. 42](../ADS305/W12/ADS305-Lecture12-booklet-COMPLETE.pdf#page=42)

**Q6 · Bagging and boosting**

> - (a) A deep tree has low bias but high variance: it changes a lot when the rows change. Averaging the votes of trees fitted on bootstrap samples cancels much of that variance [3].
> - (b) A stump is too simple (high bias); each round reweights the rows the previous stumps missed, lowering bias. After very many rounds the sequence chases individual noisy rows and overfits (training 1.00) [3].
> - (c) Treat it as a setting chosen on validation data, never by training accuracy or on the final test set [2]. [p. 42](../ADS305/W12/ADS305-Lecture12-booklet-COMPLETE.pdf#page=42)

深树训练准确率 1.00，验证准确率 0.74。Bagging 用 100 棵树后验证准确率为 0.83。AdaBoost 在 10、100、1,000 轮分别为 0.80、0.86、0.81，按验证表现选 100 轮。

**Q7 · DBSCAN’s $\varepsilon$** · minPts 取 10，半径为 50 m 时有 $5000\times38\%=1900$ 个点被标为噪声。

> - (a) At 50 m few points have 10 neighbours, so few are core points and many become noise; at 500 m almost every point is a core point and neighbourhoods chain everything into one cluster [3].
> - (b) Plot each point’s distance to its 10th nearest neighbour, sorted, and take ε at the bend of that curve; check that the clusters are stable and make sense on a map [3].
> - (c) k-means assumes compact, roughly round clusters and assigns every point, including outliers; drop-off areas follow streets and have stray points [2]. (Lecture 10.) [p. 42](../ADS305/W12/ADS305-Lecture12-booklet-COMPLETE.pdf#page=42)

### Sections 6 and 7 · A Choice and a Reason for Every Issue 模型设计与 AI 设计

> - Six issues or factors, 2 marks each: 1 for a sound choice, 1 for its reason in this scenario.
> - Pattern-recognition design: formulation and how the output becomes a ranking; features; preprocessing; algorithm; parameters and how they are set; evaluation.
> - Using AI to design: a brief for an AI assistant covering function, data, method, the scenario’s special difficulty (cold start, availability, constraints), checks on the AI’s output, and evaluation.
> - Never stop at a class or a cluster: say how it becomes the list a user sees. [p. 20](../ADS305/W12/ADS305-Lecture12-booklet-COMPLETE.pdf#page=20)

| Practice context         | Output and evidence                                                  | Choice that needs justification                                                                            |
| -------------------------- | ---------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| A8 · Returning diners   | Probability of an order within 24 hours for each eligible restaurant | Rank candidates by that probability, validate on later weeks and check top-5 orders.                       |
| B8 · Workouts           | No likes, just minutes in 12 activities                              | Cluster activity proportions, then rank activities the person has yet to try by the peer group's interest. |
| C8 · New videos         | 300 balanced like/dislike labels with titles and transcripts         | Learn a regularized text classifier. New videos have text but no interaction history.                      |
| A9 · Museum             | Open exhibits near a first-time visitor                              | Start from declared interests and descriptions. Validate exhibit IDs and opening status.                   |
| B9 · Resale marketplace | Six available one-off items                                          | Use item content and session signals. Recheck availability at display time.                                |
| C9 · Recipes            | Suitable recipes within the available time                           | Enforce dietary exclusions before scoring and verify attributes against the supplied records.              |

The [W13 review session](#w13-l12) develops complete English answers for both kinds of design question.

每一项都要给出具体选择和场景理由。聚类结果还要转成用户能看到的排序，AI 给出的方案还要说明如何核查。

<a id="quiz-w12-l12"></a>

### Self-check 补充自测 · The Cost of a Miss · 模拟卷 B 的决策

In the rare-fraud example, model A misses 100 frauds and raises no false alarms. Model B misses 40 and raises 140 false alarms. A false alarm costs one unit. At what cost per missed fraud does B become preferable?

<details><summary>Show answer · 展开答案与中文提示</summary>

Let the cost of one miss be $c$. The two totals are $100c$ and $40c+140$. B is cheaper when $60c>140$, or $c>7/3$. The costs tie at $7/3$. This comparison assumes there is capacity to inspect B’s flagged transactions.

B 多报 140 笔，少漏 60 笔。把两边都换成同一成本单位后再做决策，准确率本身没有包含这些代价。

</details>

<a id="w13-l12"></a>

## W13 Lecture 12 Review · One pipeline, eleven lectures 跨讲联系与考前复习

[Lecture slides](../ADS305/W13/Slides_1_to_56_ADS305_Week13.pptx) · [逐页译文](../ADS305/W13/L12.md) · [Self-check](#quiz-w13-l12) · [Contents](#contents)

### The Module Is One Pipeline 全课的四个阶段

> Collect, prepare, analyse, decide [slide 4](../ADS305/W13/Slides_1_to_56_ADS305_Week13.pptx)

> When an exam question arrives, first place it on the pipeline. [slide 5](../ADS305/W13/Slides_1_to_56_ADS305_Week13.pptx)

> Data types decide features, features feed every model, and every model meets evaluation [slide 6](../ADS305/W13/Slides_1_to_56_ADS305_Week13.pptx)

本讲页码按 PPT 的幻灯片顺序计算。带 **W12** 的引文来自上一周完整版里的模拟题和评分参考。

### Six Threads 跨讲联系

#### 1. Representation 表示

> - The representation decides what a model can see
> - A poor encoding cannot be repaired by a better model. Say what one row is, what each column means, and why that representation suits the method you chose. [slide 38](../ADS305/W13/Slides_1_to_56_ADS305_Week13.pptx)

#### 2. Distance and Similarity 距离与相似性

> - Any method measuring distance needs columns on comparable scales
> - Scaling, centring and normalising to unit length are three answers to one problem: stopping an irrelevant difference from dominating the distance. [slide 39](../ADS305/W13/Slides_1_to_56_ADS305_Week13.pptx)

| Transformation                            | Operation                                           | Invariance sought                                                                 |
| ------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------------------------------------- |
| Standardize each **column**               | $(x_{ij}-\mu_j)/\sigma_j$ using training statistics | A change of feature units should not determine the nearest neighbours.            |
| Centre each user's **observed ratings**   | $r_{ui}-\bar r_u$                                   | A user who consistently gives higher scores can still share a preference pattern. |
| Normalize a **row vector** to unit length | $x_i/\lVert x_i\rVert$ for a nonzero row            | Repeating the same document twice should preserve its direction.                  |

The dot product of two unit vectors is their cosine. Applying all three transformations automatically would change the meaning of the question. A total activity level can itself be useful, in which case retain it as a separate feature.

按列缩放处理单位差异，按人中心化处理评分习惯，整行归一化处理长度差异。答题时说清哪一种差异与目标无关。

#### 3. Honest Evaluation 评估

> - The model may use only what it will know at prediction time
> - That one rule covers fitting, tuning and the reported score.
> - Every logic bug in the mock papers is an instance of this thread. [slide 40](../ADS305/W13/Slides_1_to_56_ADS305_Week13.pptx)

从 L7 的预处理、L8 的 stacking、L9 的测试集，一直检查到 L11 的评分时间顺序。每一步用了哪些行，哪些列在预测时已经能看见？

#### 4. Too Much Data 数据规模

> - Process it across machines, use less of it wisely, or represent it compactly
> - Sampling is right when a well-chosen subset answers the question; distributed processing is right when you need every record, as when every user needs a recommendation. [slide 41](../ADS305/W13/Slides_1_to_56_ADS305_Week13.pptx)

#### 5. Predicting What Is Missing 预测缺失项

> - The module starts and ends with the same task
> - The difference by Lecture 11 is method: we now know how to measure similarity, use only honest information and check the prediction. [slide 42](../ADS305/W13/Slides_1_to_56_ADS305_Week13.pptx)

> Lecture 1's missing-entry example is the recommender problem of Lecture 11. [slide 6](../ADS305/W13/Slides_1_to_56_ADS305_Week13.pptx)

L1 中 C 对 Sports.com 的点击次数和 L11 中 Mei 给 D1 的评分都是待预测的交互。缺失项不能先当成真实的 0。

#### 6. The Question Chooses 由问题决定方法

> - At every stage the right choice depends on the purpose, not the most sophisticated tool
> - In a design answer, make the purpose explicit first, then let it justify the method, the metric and the validation.
> - This is why every design mark has a second half: the reason. [slide 43](../ADS305/W13/Slides_1_to_56_ADS305_Week13.pptx)

### The Final Paper 各部分如何作答

> - The final paper: two hours, seven sections, 100 marks
> - The paper is closed book; a calculator is allowed.
> - At about 1.2 minutes per mark, a 12-mark question deserves about 14 minutes. [slide 45](../ADS305/W13/Slides_1_to_56_ADS305_Week13.pptx)

> - Ten blanks, 1 mark each, from any lecture.
> - Each answer is one term or a short phrase.
> - Use the module's exact term: stratified, not balanced; bootstrap, not random.
> - Do not write sentences. [slide 46](../ADS305/W13/Slides_1_to_56_ADS305_Week13.pptx)

> Section 2, Python blanks: trace the HTML before you fill the code [slide 47](../ADS305/W13/Slides_1_to_56_ADS305_Week13.pptx)

> Section 3, logic bugs: compare every line with the claim [slide 48](../ADS305/W13/Slides_1_to_56_ADS305_Week13.pptx)

> - Section 4, recommender computation: follow the stated rules exactly
> - Write the means, centred vectors or TF-IDF vectors first: they carry method marks.
> - Show each dot product and each norm before the cosine.
> - An earlier arithmetic slip is carried forward: later correct steps still earn marks. [slide 49](../ADS305/W13/Slides_1_to_56_ADS305_Week13.pptx)

> - Section 5, learning analysis: diagnose, explain, then fix
> - Use the numbers in the table; an answer written without them earns less. [slide 50](../ADS305/W13/Slides_1_to_56_ADS305_Week13.pptx)

> - Six issues or factors, 2 marks each: 1 for a sound choice, 1 for its reason
> - Never stop at a class or a cluster: say how it becomes the list a user sees. [slide 51](../ADS305/W13/Slides_1_to_56_ADS305_Week13.pptx)

三套模拟题的填空、代码、计算和分析见 [W12 · Review](#w12-l12)。以下设计题按 W13 最后两个部分归类，保留 W12 模拟题评分参考里的六点原话。每道题的答案都可以逐项检查选择和理由。

### Section 6 · Pattern Recognition for Recommendation 模式识别设计

> Pattern-recognition design: formulation and how the output becomes a ranking; features; preprocessing; algorithm; parameters and how they are set; evaluation. [slide 51](../ADS305/W13/Slides_1_to_56_ADS305_Week13.pptx)

#### A8 · Returning Diners 回访用户与餐馆排序

> A food-delivery app wants to rank restaurants on each returning customer’s home screen. Its log records which restaurants were shown and whether the customer ordered from them within 24 hours; orders are far rarer than non-orders. [W12 p. 26](../ADS305/W12/ADS305-Lecture12-booklet-COMPLETE.pdf#page=26)

> Marking: for each issue, 1 mark for a sound choice and 1 for its justification in context. Accept any coherent alternative. [W12 p. 35](../ADS305/W12/ADS305-Lecture12-booklet-COMPLETE.pdf#page=35)

> 1. Binary classification of a shown customer–restaurant pair: order within 24 hours or not. Rank eligible restaurants by the predicted order probability, rather than outputting a hard label.
> 2. One row per shown pair: cuisine, price band, delivery time, time of day, and the customer’s past share of orders by cuisine and price band, all known at prediction time, so the model learns which restaurants suit which customers.
> 3. One-hot encode cuisine and time-of-day bins; scale numeric columns for a regularised or distance-based model; compute customer histories only from orders before each shown time, so no future information leaks.
> 4. Logistic regression (or a depth-limited tree): its probability ranks the restaurants for each customer; interactions such as cuisine × past cuisine share capture personal taste.
> 5. Coefficients are fitted on training rows; the regularisation strength (or tree depth) is chosen on validation data; class weights only if they improve the ranking measure.
> 6. Train on earlier weeks and test on later weeks; report precision@k of the displayed list (e.g. precision@5), since accuracy looks high when orders are rare; logged results describe the old display policy, so confirm with an online test. [W12 p. 35](../ADS305/W12/ADS305-Lecture12-booklet-COMPLETE.pdf#page=35)

只把展示过的用户与餐厅组合当成有观察结果的样本。训练截止时还要确认每次展示都有完整的 24 小时观察窗口。概率负责排序，Precision@5 对应真正显示的五家餐厅。

#### B8 · Workouts without Labels 无标签的运动偏好

> A fitness app has no ratings or likes. For each user it holds last month’s minutes in each of 12 workout types (running, yoga, cycling and so on). [W12 p. 29](../ADS305/W12/ADS305-Lecture12-booklet-COMPLETE.pdf#page=29)

> 1. Clustering, since there are no labels; within a user’s cluster, rank untried workout types by how much the cluster uses them. Cluster membership alone is not a recommendation list.
> 2. One row per user: a 12-value vector of minutes by workout type; keep total minutes separately as an activity or confidence measure.
> 3. Convert minutes to proportions (or unit-length vectors), so heavy users do not dominate the distances; handle users with zero minutes separately, since their vector cannot be normalised.
> 4. k-means on the normalised vectors (or hierarchical clustering); nearby preference vectors form groups whose shared habits supply suggestions.
> 5. Choose k by the elbow of the within-cluster sum of squares (or silhouette), and use several starting centroids to avoid a poor local optimum.
> 6. Check cohesion, stability across runs and interpretability; then test whether suggested workouts are taken up in the following month, built without using that month’s data. [W12 p. 39](../ADS305/W12/ADS305-Lecture12-booklet-COMPLETE.pdf#page=39)

**Worked extension 补充例题.** A member spent $(90,30,0,0)$ minutes on four activities. Their profile is $(0.75,0.25,0,0)$. A cluster centre is $(0.45,0.25,0.20,0.10)$. Exclude the two activities already tried. The third activity ranks above the fourth because its peer share is 0.20 versus 0.10.

#### C8 · New Videos with Labelled History 新视频与已有偏好

> A company’s training portal wants to recommend newly added short videos to one employee. The employee has rated 300 earlier videos thumbs-up or thumbs-down, in roughly equal numbers. Each video has a title and a full transcript; transcripts vary greatly in length and the vocabulary is large. [W12 p. 32](../ADS305/W12/ADS305-Lecture12-booklet-COMPLETE.pdf#page=32)

> 1. Binary classification of thumbs-up for this employee; rank new videos by the predicted probability. Clustering alone would not use the employee’s labels.
> 2. Each video as a TF-IDF vector of its transcript and title, paired with the employee’s rating; text features exist for a new video before anyone rates it. [W12 p. 42](../ADS305/W12/ADS305-Lecture12-booklet-COMPLETE.pdf#page=42)

> 3. Consistent tokenisation, stop-word handling and TF-IDF with length normalisation, so long transcripts and common words do not dominate; fit the vocabulary and IDF on training videos only.
> 4. Regularised logistic regression on TF-IDF (or k-NN with cosine distance), which learns which terms signal this employee’s interests.
> 5. Regularisation strength (or k, or vocabulary size) chosen by cross-validation, important with only 300 labels and a large vocabulary; coefficients are fitted on the training videos.
> 6. Hold out labelled videos and report precision@k for the shortlist (or F1); keep the held-out labels out of preprocessing and tuning. [W12 p. 43](../ADS305/W12/ADS305-Lecture12-booklet-COMPLETE.pdf#page=43)

B8 没有标签，先找偏好相近的人，再从同组偏好生成未尝试项目的排序。C8 已有 300 个标签，可以直接学喜欢的概率。新视频在收到评分之前就有文本。

### Section 7 · Using AI to Design a Recommender 给 AI 的设计说明

> Marking: for each factor, 1 mark for a sound requirement and 1 for explaining its purpose. Accept justified alternatives. [W12 p. 35](../ADS305/W12/ADS305-Lecture12-booklet-COMPLETE.pdf#page=35)

#### A9 · Museum 新访客和临时展品

> Most visitors come once and have no history, and new temporary exhibits open every month. [W12 p. 26](../ADS305/W12/ADS305-Lecture12-booklet-COMPLETE.pdf#page=26)

> 1. A ranked list of nearby, currently open exhibits for one visitor’s current visit, supporting discovery rather than repeating the floor plan. [W12 p. 35](../ADS305/W12/ADS305-Lecture12-booklet-COMPLETE.pdf#page=35)

> 2. Exhibit profiles from themes and description text (e.g. TF-IDF); visitor profiles from ticked interests and pages read during the visit.
> 3. Content-based scoring (cosine of visitor and exhibit profiles), because most visitors have no history; optionally blend in item–item co-reading once logs build up (a hybrid).
> 4. New visitors: start from ticked interests, or a diverse set of highlights if none are ticked; new exhibits: their descriptions give them a profile at once, so they can be recommended before anyone has read them.
> 5. Check that every exhibit the AI suggests exists and is open (no invented exhibits or attributes); keep reading logs anonymous and session-based, because visitors expect privacy.
> 6. Offline: precision@k of suggestions against pages later read in the same visit; online: an A/B test of time spent or exhibits visited. Clicks alone may reflect curiosity, not satisfaction. [W12 p. 36](../ADS305/W12/ADS305-Lecture12-booklet-COMPLETE.pdf#page=36)

#### B9 · Second-Hand Marketplace 售出即下架

> A second-hand marketplace wants to show six listings on each buyer’s home page. It records views, saved items and purchases, and listings have titles, photos’ captions, categories and prices. Each listing is unique and disappears once sold; purchases are sparse, and many buyers are new. [W12 p. 29](../ADS305/W12/ADS305-Lecture12-booklet-COMPLETE.pdf#page=29)

> 1. For one buyer, a ranked list of six available listings likely to interest them; sold listings must never appear.
> 2. A purchase is stronger evidence than a save, and a save stronger than a view; an unviewed listing is unknown, not disliked.
> 3. Content-based or item–item similarity on category, price band and title text, because each listing is unique and sells once, so it never builds up its own ratings.
> 4. Use the current session’s views, optional stated interests, or a diverse set of recent listings, and personalise as interactions accumulate. [W12 p. 39](../ADS305/W12/ADS305-Lecture12-booklet-COMPLETE.pdf#page=39)

> 5. Filter out sold listings at display time; limit repeats of the same seller or category; check that the AI’s ranking rules use only fields that exist and are known at display time.
> 6. Precision@6 against later saves or purchases offline, then an A/B test of purchases; clicks alone can reflect curiosity rather than satisfaction. [W12 p. 40](../ADS305/W12/ADS305-Lecture12-booklet-COMPLETE.pdf#page=40)

#### C9 · Recipes 饮食约束

> An AI assistant proposes: “Recommend the highest-rated recipes in each user’s favourite cuisine.” [W12 p. 32](../ADS305/W12/ADS305-Lecture12-booklet-COMPLETE.pdf#page=32)

> 1. A ranked list of safe dinner recipes suited to one user’s taste and time, not simply the platform’s top-rated recipes.
> 2. Recipe profiles from ingredients, cuisine and cooking time; user profiles from rated recipes and recorded dietary rules.
> 3. Content-based matching of user and recipe profiles, optionally blended with item–item similarity from ratings (a hybrid) to add variety.
> 4. Allergies and dietary rules are hard filters applied before ranking, never just a lower score; the AI’s proposal ignores them entirely.
> 5. Check that ingredient lists, and any AI-inferred labels such as “nut-free”, are verified against the source data; protect health-related information; let users correct their profile. The proposal also risks repeating one cuisine and favouring popular recipes.
> 6. Precision@k against recipes later cooked or saved, plus a check that zero unsafe recipes are shown; ratings alone do not measure safety. [W12 p. 43](../ADS305/W12/ADS305-Lecture12-booklet-COMPLETE.pdf#page=43)

AI 设计题要写明怎样发现生成方案中的错误。例如库存已经售完、引用了表里不存在的字段、对没有记录的新用户仍调用协同过滤。这些都可以用明确的测试输入来核查。

### Five Mistakes That Cost the Most Marks 五个失分点

> - Fitting a scaler, imputer, PCA or selector on all rows before splitting.
> - Reporting training accuracy, or accuracy on a rare class, as the expected performance.
> - Treating a missing rating as 0 before centring.
> - Naming a method without saying how its output becomes a recommendation.
> - Choosing a setting on the test set. [slide 53 · notes](../ADS305/W13/Slides_1_to_56_ADS305_Week13.pptx)

### Closed-Book Checks 补充自测

| Prompt                                                                                         | Check your answer                                                                                                                       |
| ------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------- |
| A scaler was fitted before a five-fold split. Which rows leaked?                               | For each fold, its validation observations influenced the mean and standard deviation used in training. Fit the scaler inside the fold. |
| The model shows exactly five items. Two are relevant and the user likes eight available items. | $P@5=2/5=0.40$ and $R@5=2/8=0.25$.                                                                                                      |
| A dish has ratings 2, 4 and 5 with nine missing cells.                                         | The mean is $11/3$. Known centred deviations are $-5/3,1/3,4/3$ and sum to zero.                                                        |
| Two neighbours have weights 0.2 and 0.6 and stars 5 and 3.                                     | The prediction is $(0.2(5)+0.6(3))/0.8=3.5$. A strictly-above-3.5 rule rejects it.                                                      |
| A rare class has recall zero despite 99.9% accuracy.                                           | Compare with an always-negative baseline and inspect the missed-positive count. Select the threshold on development data.               |
| You selected the model with the best test performance. How should that score be interpreted?   | It is a selection score. Use an independent outer evaluation for an estimate of future performance.                                     |

### A Revision Plan for Two Weeks 复习安排

> - Re-read each lecture's summary slide.
> - Learn the formulas.
> - Sit mock papers A, B and C, each in two hours. [slide 54](../ADS305/W13/Slides_1_to_56_ADS305_Week13.pptx)

> - Judge a model on data it never saw, with the measure the decision needs
> - Sample, clean, normalise and encode into honest features, fitted on training rows only.
> - Choose a model by the question.
> - Show every step and give a reason for every choice. [slide 55](../ADS305/W13/Slides_1_to_56_ADS305_Week13.pptx)

<a id="quiz-w13-l12"></a>

### Self-check 补充自测 · Auditing a Recommendation · 复习课综合题

A team trains a recommender using the whole term, reports low rating RMSE on randomly hidden cells and proposes a top-five list for students arriving next term. Give three checks before accepting the proposal.

<details><summary>Show answer · 展开答案与中文提示</summary>

**Time.** Train on information available before each simulated recommendation and test on later outcomes. **Population.** Hold out complete students to measure new-user performance and specify a fallback when there are no ratings. **Objective.** Rank eligible, unseen items and evaluate the first five against later relevant choices, using precision or recall at five. RMSE measures a different outcome.

检查训练截止时间、实际服务对象和展示目标。随机遮住一格通常仍留下同一学生的其他记录，无法直接检验新用户冷启动。

</details>
