#更改默认下载网址\n
pip config set global.index-url https://pypi.tuna.tsinghua.edu.cn/simple
#创建tensorflow环境
conda create -n mlcc 
#激活环境
conda activate mlcc
安装tensorflow
pip install tensorflow==1.15.0（或者其他版本）
pip install -i https://pypi.tuna.tsinghua.edu.cn/simple --ignore-installed --upgrade tensorflow matplotlib pandas sklearn scipy seaborn（默认安装最新版本）
#本地安装
从pypi清华上下载安装包，放在.\anaconda\pkgs\中
pip install ./Anaconda3/pkgs/安装包