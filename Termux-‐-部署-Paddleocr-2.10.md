# 飞桨环境

本流程适用于老系统部署，当前 paddleX3.3 已不支持 Linux-aarch64 的部署，故只能选择旧版安装

## 安装基础环境
```shell
# Python、pip、依赖与图形库
apt update
apt install -y libgl1 libx11-6 libglib2.0-0 libsm6 libxrender1 libxext6 libgomp1 ccache
```
## 安装 Miniconda

下载安装脚本

当前流程的参考版本 https://repo.anaconda.com/miniconda/Miniconda3-py313_26.1.1-1-Linux-aarch64.sh

其他版本可以去找仓库 https://repo.anaconda.com/miniconda/
```shell
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-aarch64.sh
```

安装 - 执行默认初始化
```shell
bash Miniconda3-latest-Linux-aarch64.sh
```
> 注意中间确认初始化环节是 yes，不然手动添加很麻烦

切换清华源
```shell
# 1. 清除所有现有通道配置（包括那些触发报错的官方通道）
conda config --remove-key channels

# 2. 重新添加清华源，并设置为严格模式（只使用配置的源，不混用默认源）
conda config --add channels https://mirrors.tuna.tsinghua.edu.cn/anaconda/pkgs/main/
conda config --add channels https://mirrors.tuna.tsinghua.edu.cn/anaconda/pkgs/free/
conda config --set show_channel_urls yes
conda config --set channel_priority strict
```

建立环境
```shell
# 创建环境，官方 docker 同款
conda create -y -n venv python=3.10
# 激活环境
conda activate venv
```

## 启动自动进入
```shell
nano ~/.bashrc
```
```shell
conda activate venv
```

## 安装飞桨
```shell
# 换源
pip config set global.index-url https://mirrors.aliyun.com/pypi/simple/

# 参考官网安装 https://www.paddlepaddle.org.cn/
python -m pip install paddlepaddle==3.0.0 -i https://www.paddlepaddle.org.cn/packages/stable/cpu/

# 参考官网安装 https://github.com/PaddlePaddle/PaddleOCR
python -m pip install paddleocr==2.10.0
```
