# 导入库
* import tensorflow as tf
* import pandas as pd
* import numpy as np
* import math``
* from __future__ import print_function
* from matplotlib import cm ==import matplotlib.cm
* import matplotlib.pyplot as plt
* import matplotlib.gridspec
* import sklearn.metrics
* from tensorflow.python.data import Dataset
* from IPython import display

# pandas
* pandas 是一种列存数据分析 API。它是用于处理和分析输入数据的强大工具，很多机器学习框架都支持将 pandas 数据结构作为输入。 
* pandas官方帮助文档https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html
* pandas 中的主要数据结构被实现为以下两类：
* DataFrame，您可以将它想象成一个关系型数据表格，其中包含多个行和已命名的列。
* Series，它是单一列。DataFrame 中包含一个或多个 Series，每个 Series 均有一个名称。

# numpy
官网https://www.numpy.org.cn/

# scipy
官网https://docs.scipy.org/doc/scipy/reference/index.html


# numpy pandas scipy的区别
Numpy是以矩阵为基础的数学计算模块，纯数学。
Scipy基于Numpy，科学计算库，有一些高阶抽象和物理模型。比方说做个傅立叶变换，这是纯数学的，用Numpy；做个滤波器，这属于信号处理模型了，在Scipy里找。
Pandas提供了一套名为DataFrame的数据结构，比较契合统计分析中的表结构，并且提供了计算接口，可用Numpy或其它方式进行计算。




