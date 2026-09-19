# 官方指南

最好先查看最新的使用方法
https://github.com/termux/proot-distro

# 备份镜像

主要在 linux 或者 proot 环境下使用 skopeo 进行镜像下载

```shell
# Ubuntu 26.04 镜像查询
skopeo inspect docker://docker.1ms.run/library/ubuntu:26.04
```

```shell
# Ubuntu 26.04
skopeo copy \
  --override-arch arm64 \
  --override-os linux \
  docker://docker.1ms.run/library/ubuntu:26.04 \
  oci-archive:ubuntu-26.04-arm64.oci.tar
```

```shell
# Termux 镜像查询
skopeo inspect docker://docker.1ms.run/termux/termux-docker:aarch64
```

```shell
# Termux 镜像下载
skopeo copy \
  --override-arch arm64 \
  --override-os linux \
  docker://docker.1ms.run/termux/termux-docker:aarch64 \
  oci-archive:termux.oci.tar
```



# Proot-distro 5 方案

正常可以直接使用镜像仓库地址进行下载并安装 
`proot-distro install docker.1ms.run/library/ubuntu:26.04 --name ubuntu` 
但加速未必永远可靠，故一般使用备份地址


```shell
# Ubuntu 26.04 镜像
wget https://github.com/l00jj/termux-helper/releases/download/mirrors-ubuntu/ubuntu-26.04-arm64.oci.tar
# Termux 镜像
wget https://github.com/l00jj/termux-helper/releases/download/mirrors-termux/termux-20260913.oci.tar
```

### 安装 Ubuntu 环境

```shell
proot-distro install ~/ubuntu-26.04-arm64.oci.tar --name termux
```

### 安装 Termux 环境


```shell
proot-distro install ~/termux-20260913.oci.tar --name termux
```



# 旧版本使用

## 自动安装新版

如果只希望创建多环境，可以直接用替身名实现多环境
```shell
proot-distro install --override-alias ubuntu-venv ubuntu
```
> --override-alias 后面跟的是名字，用于启动
> 安装后会提示启动指令

## 指定镜像安装

### 下载镜像

首先下载文件到 `~/`
```shell
wget https://github.com/termux/proot-distro/releases/download/v4.11.0/ubuntu-jammy-aarch64-pd-v4.11.0.tar.xz
```
或者电脑下载后传到手机
```shell
scp -P 3399 /Volumes/Room/app/dev/aitouch/install/ubuntu-noble-aarch64-pd-v4.18.0.tar.xz root@192.168.31.109:/data/data/com.termux/files/home
```

计算得出 SHA256
```shell
sha256sum ubuntu-jammy-aarch64-pd-v4.11.0.tar.xz
```

进入目录并新建文件 `<alias>.sh`，安装后会以文件名作为代称
```shell
cd $PREFIX/etc/proot-distro
```

```shell
#!/bin/bash

DISTRO_NAME="Ubuntu 24.04 LTS"

# 这里填写网址或者本地地址
TARBALL_URL['aarch64']="~/ubuntu-jammy-aarch64-pd-v4.11.0.tar.xz"

# 使用计算出来sha值
TARBALL_SHA256['aarch64']="caddd5b6d4dc48fd028e369a9ecb101f96e01ad3957b46e77f637252612ec628"
```

### 安装
```shell
proot-distro install <alias> # 例如 ubuntu24.sh 就就填写 ubuntu24
```

### 启动

```shell
proot-distro login ubuntu # debian or ubuntu
```



