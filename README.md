<p align="center">
  <img src="assets/readme-banner.svg" width="680" alt="月牙照着群山和山间小路">
</p>

<h1 align="center">Starmoon-Learning-Journey</h1>

<p align="center"><em>天地是万物众生的客舍，光阴是古往今来的过客。</em></p>

<p align="center"><a href="https://starmoonever.github.io/"><strong>Starmoon 个人主页</strong></a></p>

## 从一枚公平的硬币说起

不断抛掷一枚公平的硬币，**正正反（HHT）和反正正（THH），哪个序列更可能先出现？**

两个序列看似机会相同，实际先出现的概率却分别是 **1/4** 和 **3/4**。

从条件概率到马尔可夫链，从状态构造到动态规划，再到计算机模拟，一道简单的概率题可以有许多不同的解法。当我们开始在不确定性中作出决策，又会走向随机过程与动态优化。

我喜欢探索这些知识之间的联系，也希望通过这个仓库记录自己的探索过程。

## 项目框架

[我的学习过程](JOURNEY.md)这是我的自传，记录我的人生经历与感悟。

[课程与书架](library/README.md)是我学习过的、我认为有意义的书籍与课程。

[笔记与课件](notes/README.md)是我学习过的课程课件、我的笔记等内容。

[学习项目](#学习项目)收录了我做的编程练习和实验。

[实习项目](#实习项目)介绍我在两段实习中参与的链上数据分析和网约公交调度项目。

后续我会陆续补充学习路线和新的项目，也会记录实习中遇到的问题与收获。

### 课程与书架

<p align="center">
  <a href="library/README.md#数学分析"><img src="assets/covers/mathematical-analysis-1.jpg" height="145" alt="数学分析上册"></a>
  <a href="library/README.md#概率论"><img src="assets/covers/probability-ross-zh.jpg" height="145" alt="概率论基础教程（原书第 9 版）"></a>
  <a href="library/README.md#计量经济学"><img src="assets/covers/econometrics-wooldridge.jpg" height="145" alt="计量经济学导论"></a>
  <a href="library/README.md#随机过程"><img src="assets/covers/stochastic-processes-ross.jpg" height="145" alt="随机过程（原书第 2 版）"></a>
  <a href="library/README.md#数据结构与算法"><img src="assets/covers/hello-algo.jpg" height="145" alt="Hello 算法"></a>
</p>

| 方向 | 课程 |
| --- | --- |
| [数学基础](library/README.md#数学基础) | 数学分析、高等代数、实变函数、测度论、常微分方程、复变函数 |
| [概率与统计](library/README.md#概率与统计) | 概率论、数理统计、随机过程、随机分析、时间序列分析 |
| [经济学](library/README.md#经济学) | 中级微观经济学、国际经济学、计量经济学 |
| [优化与决策](library/README.md#优化与决策) | 数理经济学、运筹优化 |
| [计算机与人工智能](library/README.md#计算机与人工智能) | 数据结构与算法、数据挖掘与机器学习、深度学习 |

[浏览全部教材、讲义和笔记 →](library/README.md)

### 学习项目

| GitHub 仓库 | 项目简介 |
| --- | --- |
| [数据结构与算法学习笔记](https://github.com/Starmoonever/data-structures-and-algorithms-notes) | 结合《Hello 算法》整理常用数据结构与复杂度分析笔记，用 Python 练习排序、回溯和动态规划。 |
| [DL_STUDY](https://github.com/Starmoonever/DL_STUDY) | 跟着《动手学深度学习》用 PyTorch 实现线性回归、卷积神经网络和 Transformer，记录在 Windows 下如何配置数据路径和多进程加载。 |

### 实习项目

#### 数据分析实习 · 北京韦伯思睿科技有限公司

- [**EtherVision**](https://github.com/Starmoonever/EtherVision) 采集 Aave、Compound 等借贷协议的链上数据，回放用户的历史仓位，分析资产价格波动对清算风险的影响。
- [**Uniswap V3 价格与 Tick 计算**](https://github.com/Starmoonever/uniswap_tickcalculate_myself) 结合交易量和流动性变化，沿 Tick 边界分段计算交易后的价格，并与链上记录对照。

#### 算法实习 · 天津联才科技发展有限公司

- [**RideWeave**](https://github.com/Starmoonever/RideWeave) 为网约公交选择接单后路线成本增加最少的车辆，优化乘客接送顺序，并通过仿真回放分析候车时间和车辆行驶里程。
