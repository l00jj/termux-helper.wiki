Termux 中 Ubuntu 环境内使用 Nodejs

# 方案一：Ubuntu 安装 Nodejs

✅ 在 Ubuntu 环境中直接装，最简单  
❌ 整个环境是标记是 aarch64 环境，一般可以正常使用但如果有功能涉及底层，如需要 mDNS 或底层操作等，那么是走不通的，会遇到很多问题，不能简单解决  

https://nodejs.org/en/download

```shell
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash
```

```shell
\. "$HOME/.nvm/nvm.sh"
```

```shell
nvm install 24
```

```shell
node -v && npm -v && node -e "console.log(process.platform, process.platform === 'linux' ? '正常' : '错误')"
```




# 方案二：桥接 Termux 中的 Nodejs

✅ 基本得到功能更完善的 nodejs  
❌ 特殊功能存在路径问题需要单独处理  
❌ 安装不方便且版本重装麻烦  



### 正常用的 node
```shell
# termux 提供的 node 是使用 ndk 编译，底层直接使用安卓的库
pkg install -y nodejs-lts
```


> 由于 ubuntu 不完整，无法解压 xz，所以需要在 termux 中解压，然后软链接到 ubuntu 中使用，也可以通过 termux 的环境穿透到 ubuntu
> 兜底方案可以使用预制包 pkg install -y nodejs-lts 

```shell
# https://nodejs.cn/en/download
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash

\. "$HOME/.nvm/nvm.sh"

nvm install 22.16.0
# 最后会安装失败，但只需要其解压即可，在 ubuntu 中直接使用
```

**Ubuntu 环境接入**
```shell
sed -i '/# Nodejs start/,/# Nodejs end/d' ~/.bashrc
cat <<'EOF' | tee -a ~/.bashrc
# Nodejs start
export NODE_HOME=/data/data/com.termux/files/home/node-v22.16.0-linux-arm64/bin/
# Nodejs end
EOF
```























# 安装 Python

# 基础开发环境

```shell
apt update && apt install -y make build-essential clang cmake ninja-build
```


如果不需要指定版本可以直接安装
```shell
apt install -y python3 python3-pip python-is-python3
```

*验证*
```shell
python -V
```






# 部署 OpenCV

必要图形库
```shell
apt install -y libgl1 libx11-6 libglib2.0-0 libsm6 libxrender1 libxext6 libgomp1 ccache
```

安装 opencv-python-headless ，一般会自动找到轮子安装比较快速
```shell
pip install opencv-python-headless --break-system-packages -i https://pypi.tuna.tsinghua.edu.cn/simple
```


