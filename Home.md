# Termux - 标准开发环境

注意事项

1. macOS 环境下，终端需要设置 option 为 mate 键才能在 nano 中使用set mark 功能


# APP 安装

下载地址 https://github.com/termux/termux-app/releases/

本流程参考版本 [v0.119.0-beta.3](https://github.com/termux/termux-app/releases/tag/v0.119.0-beta.3)

# 本体安装 SSH

本体环境与 proot 环境是两个独立的环境，对应的 ssh 实际也是分开的，所以实际需要本题装一次 ssh 在 proot 环境再装一次

1. 安装 OpenSSH
	1. 安装：输入 `pkg install openssh -y`
	2. 设置密码：输入 `passwd` ，设置如 `12345`
	3. 查询账户：输入 `whoami` ，显示如 `u0_a232`
	4. 查询 IP： 输入 `ifconfig | grep inet` ，找到 IP（注意不是网关）
	5. 启动 SSH：输入 `sshd -p 10088` 

2. 电脑接入 Termux 的 SSH 
	1. 终端输入`ssh u0_a232@192.168.31.109 -p 10088`
	2. 输入密码

如出现指纹问题，下面指令可以重置
```shell
ssh-keygen -R [192.168.31.109]:10088
```

*使用 top 查看会发现单端接入也会有两个 session，属于正常情况

# 本体环境配置

## 换源（按界面提示，空格选择-回车确认）

```shell
termux-change-repo
```

## 安装必要工具

```shell
pkg update && pkg install -y proot-distro expect
```

## 登录自启 SSH 与开屏信息

下载 SSH 自启动脚本
```shell
curl -fL https://raw.githubusercontent.com/l00jj/termux-helper/refs/heads/main/shell/termux-init.sh | bash
```
> nano ~/.bashrc  
> nano ~/.termux/termux.properties  
> 核对配置文件，修改和填入，修改后 ctrl + x 退出与保存，y + 回车  


# 安装 Ubuntu （proot-distro）

> 确认已安装  proot-distro 再进行后面步骤

安装 Ubuntu
```shell
proot-distro install ubuntu
proot-distro login ubuntu
```
> 如果速度过慢或需要指定版本安装，本流程参考版本为 25.10，参考 [[Termux ‐ 指定版本安装 Ubuntu Debian]]  
> 检查当前版本：lsb_release -a  


# 基础环境部署

### 换源
https://mirrors.tuna.tsinghua.edu.cn/help/ubuntu/
> 较为复杂，如果不是很慢可以不换

### 安装必要应用
```shell
apt update && apt install -y openssh-server psmisc git curl
```

### 一键初始化
```shell
curl -fL https://raw.githubusercontent.com/l00jj/termux-helper/refs/heads/main/remote-ssh/remote-ssh-init.sh | bash
```

### 日常启动
```shell
bash ~/boot-ssh.sh
```

### 远程开发
主要针对远程直接控制 ubuntu 环境，使用 vscode 的 Remote-ssh 插件，在左下角 >< 符号。使用 vscode 的远程 ssh 进入 ubuntu 并不能通过 termux 环境，只能直接在 ubuntu 中建立 ssh 进入。

电脑或其他接入端配置 Remote-SSH
```
# p20 termux 远程
Host MyTermuxPhone
	HostName 192.168.31.183
	User root
	Port 10066
```
