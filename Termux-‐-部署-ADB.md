
# 安装 Termux 的 android-tools

✅ 官方维护相对安全  
❌ 无法使用 adb 对应的 usb 功能  

#### 安装

```shell
pkg update && pkg install -y android-tools
```

#### 把入口穿透到 ubuntu 中使用

```shell
# 1. 找到 adb 路径 (通常在 /data/data/com.termux/files/usr/bin/adb)
TMP_ADB_PATH=$(dirname $(type -p adb))

# 2. 检查 adb 是否安装
if [ -z "$TMP_ADB_PATH" ]; then
    echo "Termux 未安装 android-tools，请先执行 pkg install android-tools"
    exit 1
fi

# 3. 清理旧的 adb 块
sed -i '/# ADB Init >>>>>/,/# ADB Init <<<<</d' "$UBUNTU_BASHRC"

# 4. 写入配置
# 注意：这里多加了一个环境变量，确保 Ubuntu 里的 adb 能找到 Termux 的临时目录
cat <<EOF >> "$UBUNTU_BASHRC"
# ADB Init >>>>>
export ADB_SERVER_SOCKET=tcp:127.0.0.1:5037
alias adb='$TMP_ADB_PATH/adb'
alias fastboot='$TMP_ADB_PATH/fastboot'
# ADB Init <<<<<
EOF
```





USB 版 ADB
https://github.com/nohajc/termux-adb