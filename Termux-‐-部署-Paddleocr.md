# RapidOCR

[RapidOCR](https://github.com/RapidAI/RapidOCR)

一个基于 paddleocr 的 ONNX 量化推理方案

当前流程参考版本为 [RapidOCR v3.7.0](https://rapidai.github.io/RapidOCRDocs/latest/changelog/v3.7.0/)

RapidOCR 可能存在某些问题，长时间部署容易卡cpu线程调度，需要重启 termux

## 安装开发基础库

```
export MAKE_OPTS="-j$(nproc)"
apt update && apt install -y make build-essential libssl-dev zlib1g-dev libbz2-dev libreadline-dev libsqlite3-dev wget curl llvm
```

## 安装 pyenv
```shell
curl https://pyenv.run | bash
```

修改启动项， ctrl+x 执行退出再摁 y 与 enter 保存
```shell
nano ~/.bashrc
```
```shell
export PYENV_ROOT="$HOME/.pyenv"
[[ -d $PYENV_ROOT/bin ]] && export PATH="$PYENV_ROOT/bin:$PATH"
eval "$(pyenv init - bash)"
eval "$(pyenv virtualenv-init -)"
```

立刻重置环境
```shell
source ~/.bashrc
```

## 安装指定版本 Python 并指定该版本全局使用
```
PYTHON_VERSION="3.13.12"
pyenv install $PYTHON_VERSION
pyenv global $PYTHON_VERSION
```
> 查询版本可以使用 pyenv install --list | grep "3."


## 安装 OpenCV

必要图形库
```shell
apt install -y libgl1 libx11-6 libglib2.0-0 libsm6 libxrender1 libxext6 libgomp1 ccache
```

安装 opencv-python-headless
```shell
pip install opencv-python-headless -i https://pypi.tuna.tsinghua.edu.cn/simple
```

## 安装 RapidOCR

```shell
pip install rapidocr onnxruntime
```

















# 原装飞桨 paddlepaddle3.0.0 + paddleocr2.10 环境

经过测试，在 Termux [v0.119.0-beta.3](https://github.com/termux/termux-app/releases/tag/v0.119.0-beta.3)[v0.119.0-beta.3](https://github.com/termux/termux-app/releases/tag/v0.119.0-beta.3) 的环境下，原装飞桨+多线程手搓优化，其性能是比不上直装[RapidOCR](https://github.com/RapidAI/RapidOCR)[RapidOCR](https://github.com/RapidAI/RapidOCR)的性能，只能作为后备方案，而且代码量还更大

P20Pro上大概的性能为：

RapidOCR 执行全3项推理结果：elapse_list=[0.9131390629918315, 0.12306510400958359, 2.868756769981701], elapse=3.904960936983116

PaddleOCR 执行2项推理结果：测试 assets/test/miui-farm-list.png ocr，函数 ocr_rects 耗时: 4.4679 秒

但 P30Pro 上原装飞桨有优势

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
> 如果不切换需要根据提示使用官方源

建立环境
```shell
# 创建环境，官方 docker 同款
conda create -y -n venv python=3.10
# 激活环境
conda activate venv
```

## 非启动自动进入
```shell
conda config --set auto_activate_base false
```

* 如果需要自动进入 *
修改 nano ~/.bashrc
```shell
conda activate venv
```

## 安装飞桨
```shell
conda activate venv

# 换源
pip config set global.index-url https://mirrors.aliyun.com/pypi/simple/

# 参考官网安装 https://www.paddlepaddle.org.cn/
python -m pip install paddlepaddle==3.0.0 -i https://www.paddlepaddle.org.cn/packages/stable/cpu/

# 参考官网安装 https://github.com/PaddlePaddle/PaddleOCR
python -m pip install paddleocr==2.10.0
```
> paddleocr 安装后内置了 opencv
