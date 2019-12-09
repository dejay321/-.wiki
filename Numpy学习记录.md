# numpy

#官方帮助
https://www.numpy.org.cn/article/basics/python_numpy_tutorial.html#python

#索引和切片
https://www.cnblogs.com/sunshinewang/p/6882031.html

#体会
numpy基本数据按照ndarray操作，形式为[[1,2],[3,4]]
常用np.arange() reshape linspae函数生成

切片
a[:,1:3]将a中的对应部分切出，后续赋值将改变原a中元素值
布尔索引a[a>0],其中a>0返回索引
a[[0, 1, 2], [0, 1, 0]]和np.array([a[0, 0], a[1, 1], a[2, 0]])等价
