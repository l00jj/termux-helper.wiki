Termux 中 Ubuntu 环境内使用 Nodejs

# 方案一：Ubuntu 安装 Nodejs

## 直接通过压缩包安装

Nodejs 国内通道
淘宝 npm 镜像：https://npmmirror.com/mirrors/node/  
腾讯云镜像：https://mirrors.cloud.tencent.com/nodejs-release/  
华为云镜像：https://mirrors.huaweicloud.com/nodejs/  
中科大镜像：https://mirrors.ustc.edu.cn/node/  
清华源镜像：https://mirrors.tuna.tsinghua.edu.cn/nodejs-release/  

```shell
# 使用 wget 从腾讯云镜像下载
wget https://mirrors.cloud.tencent.com/nodejs-release/v24.19.0/node-v24.19.0-linux-arm64.tar.xz

# 解压文件到 /usr/local/lib 目录与默认的 apt 安装值 /usr/bin 区分
# -x: 解压 -J: 支持 .xz 格式 -f: 指定文件名[reference:2]
tar -xJf node-v24.19.0-linux-arm64.tar.xz -C /usr/local/lib/

# 创建软链接
ln -s /usr/local/lib/node-v24.19.0-linux-arm64/bin/node /usr/local/bin/node
ln -s /usr/local/lib/node-v24.19.0-linux-arm64/bin/npm /usr/local/bin/npm
ln -s /usr/local/lib/node-v24.19.0-linux-arm64/bin/npx /usr/local/bin/npx
ln -s /usr/local/lib/node-v24.19.0-linux-arm64/bin/corepack /usr/local/bin/corepack
```



## 使用 Nodejs 版本管理器安装

✅ 在 Ubuntu 环境中直接装，最简单  
❌ 整个环境是标记是 aarch64 环境，一般可以正常使用但如果有功能涉及底层，如需要 mDNS 或底层操作等，那么是走不通的，会遇到很多问题，不能简单解决  

https://nodejs.org/en/download

```shell
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.6/install.sh | bash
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

✅ ndk 编译的 nodejs 基本得到功能更完善  
✅ 全局的 nodejs 都是一版本不需要反复各个安装  
❌ 特殊功能存在路径问题需要单独处理  
❌ 容易导致 termux 的路径传入到 ubuntu 中  
❌ 安装不方便且版本重装麻烦  



### 安装

安装固定版本，到 [清华源](https://mirrors.tuna.tsinghua.edu.cn/termux/termux-packages-24/pool/main/n/nodejs-lts/) 或者搜索社区版本  
```shell
# 下载
curl -Lo ~/nodejs.deb https://github.com/l00jj/termux-helper/releases/download/mirrors/nodejs-lts_24.13.0-1_aarch64.deb
# 安装
pkg install -y ~/nodejs.deb
```

删除安装包
```shell
rm -rf ~/nodejs.deb
```

Termux 中修改 Ubuntu 环境的启动变量
```shell
# 1. 找到 node 路径存入临时变量
TMP_NODEJS_PATH=$(dirname $(type -p node))
UBUNTU_BASHRC="/data/data/com.termux/files/usr/var/lib/proot-distro/installed-rootfs/ubuntu/root/.bashrc"

# 2. 检查文件是否存在
if [ ! -f "$UBUNTU_BASHRC" ]; then
    echo "找不到 Ubuntu 配置文件，请核实路径！"
    exit 1
fi

# 3. 先清理旧块
sed -i '/# Nodejs Init >>>>>/,/# Nodejs Init <<<<</d' "$UBUNTU_BASHRC"

# 4. 去掉 EOF 的单引号，允许变量在这里被解析
cat <<EOF >> "$UBUNTU_BASHRC"
# Nodejs Init >>>>>
alias node='$TMP_NODEJS_PATH/node'
alias npm='$TMP_NODEJS_PATH/npm'
alias npx='$TMP_NODEJS_PATH/npx'
alias pnpm='$TMP_NODEJS_PATH/pnpm'
# Nodejs Init <<<<<
EOF
```



### 审核 Termux 中的 Nodejs

Termux 中 Nodejs 的两处仓库

[nodejs-lts](https://github.com/termux/termux-packages/tree/master/packages/nodejs-lts)  
[nodejs](https://github.com/termux/termux-packages/tree/master/packages/nodejs)  

原理是在官方包被编译解包前后，修改指定未知的信息打通底层，里面的 .patch 文件就是修改的 diff 记录  
不放心可以找 AI 进行安全审计  

termux 官方只维护 lts(nodejs-lts) 与 latest(nodejs) 各一个版本
```shell
pkg install -y nodejs-lts
```




### better-sqlite3

参考: https://github.com/WiseLibs/better-sqlite3/issues/857#event-7228677883

总体的思路是把 better-sqlite3 装到 Termux 的环境下，然后路径穿透到 Ubuntu 里面用

Termux 安装
```
pkg install nodejs python make clang binutils
# 把 NDK 路径隐藏
export GYP_DEFINES="android_ndk_path=''"
# 全局安装
npm install -g better-sqlite3
```

进入 Ubuntu 内的项目内
```
export NODE_PATH=$(npm root -g)
export GYP_DEFINES="android_ndk_path=''"
npm link better-sqlite3
```

重启测试
```
// node 命令行内
const Database = require('better-sqlite3');
const db = new Database(':memory:');
console.log(db.prepare("SELECT 'Success' AS message").get());
```


