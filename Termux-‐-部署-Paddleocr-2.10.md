# 飞桨环境

本流程适用于老系统部署，当前 paddleX3.3 已不支持 Linux-aarch64 的部署，故只能选择旧版安装
因为使用到 anaconda 建议使用 Termux [v0.119.0-beta.2](https://github.com/termux/termux-app/releases/tag/v0.119.0-beta.2)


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
URL="https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-aarch64.sh"
INSTALL_DIR="/root/miniconda3"
SCRIPT_NAME="miniconda_install.sh"

# 1. 下载脚本到本地
wget -O "$SCRIPT_NAME" "$URL"

# 2. 运行安装、初始化并加载环境
bash "$SCRIPT_NAME" -b -p "$INSTALL_DIR" && \
"$INSTALL_DIR/bin/conda" init bash && \
rm "$SCRIPT_NAME" && \
source ~/.bashrc
```
> URL 是版本
> INSTALL_DIR 安装地址
> -b 是批量安装，全部选择 Enter 通过
> -O- 是通道的意思，如果 -qO- 是静默的意思
> 如果手动安装注意中间确认初始化环节是 yes

切换清华源
```shell
conda tos accept --override-channels --channel https://repo.anaconda.com/pkgs/main
conda tos accept --override-channels --channel https://repo.anaconda.com/pkgs/r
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
> paddleocr 安装后内置了 opencv
