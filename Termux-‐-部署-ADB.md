
# 安装 Termux 的 android-tools

✅ 官方维护相对安全  
❌ 无法使用 adb 对应的 usb 功能  

#### 安装

```shell
pkg update && pkg install -y android-tools
```

#### 把入口穿透到 ubuntu 中使用（大多数时候不需要）
找到 adb 路径 (通常在 /data/data/com.termux/files/usr/bin/adb)
不确定可以执行 `echo $(dirname $(type -p adb))` 查看
```shell
TERMUX_ADB="/data/data/com.termux/files/usr/bin/adb"
ln -sf "$TERMUX_ADB" /usr/local/bin/adb
```

### 验证
```shell
# ubuntu 环境中
adb
```




USB 版 ADB
https://github.com/nohajc/termux-adb