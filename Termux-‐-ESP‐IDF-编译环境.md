# IDF 离线安装

重要参考:
https://docs.espressif.com/projects/esp-idf/zh_CN/v5.5.4/esp32s3/get-started/linux-macos-setup.html

#### 实装 Ubuntu
```
proot-distro install --override-alias esp32 ubuntu
```
#### 基础配置 - 参考正常流程
【看正常流程植入必要环节】
#### 通过 PPA 安装 Python3.13
安装
```shell
# 安装与更新 PPA
apt-get update
apt-get install -y software-properties-common
add-apt-repository -y ppa:deadsnakes/ppa
apt-get update

# 安装 python3.13
apt-get install -y python3.13 python3.13-venv python3.13-dev python3-pip

# 退出 PPA
add-apt-repository --remove -y ppa:deadsnakes/ppa
apt-get update
```
开机自载入环境
```shell
# 1. 定义路径
TARGET_CONFIG="$HOME/.bashrc"

# 2. 定义通用注入函数（接受 stdin）
update_block_stdin() {
    local block_id=$1
    local start_marker="# >>> $block_id Start >>>"
    local end_marker="# <<< $block_id End <<<"

    # 先删除旧块
    sed -i "/$start_marker/,/$end_marker/d" "$TARGET_CONFIG"

    # 直接从标准输入读取并追加
    {
        echo "$start_marker"
        cat  # 这里的 cat 会读取管道传过来的内容
        echo "$end_marker"
    } >> "$TARGET_CONFIG"
}

# 3. 注入代码块
cat << 'EOF' | update_block_stdin "ESP32 Python Config"
# 核心别名设置
alias python3='/usr/bin/python3.13'
alias python='/usr/bin/python3.13'
alias pip='/usr/bin/python3.13 -m pip'
alias pip3='/usr/bin/python3.13 -m pip'

echo "------------------------------------------------"
echo "🚀 已切换到 Python 3.13 默认模式 (当前窗口有效)"
echo "命令检查:"
echo "  - python: \$(python --version)"
echo "  - pip:    \$(pip --version | awk '{print \$1,\$2}')"
echo "------------------------------------------------"
EOF

# 4. 刷新
source ~/.bashrc
```
#### 安装必要组件
```shell
apt-get update && apt-get install -y git wget flex bison gperf cmake ninja-build ccache libffi-dev libssl-dev dfu-util libusb-1.0-0
```
#### 安装 EIM-CLI
```shell
curl -L -o ~/eim-cli.zip https://dl.espressif.com/github_assets/espressif/idf-im-ui/releases/download/v0.11.0/eim-cli-linux-aarch64.zip
unzip ~/eim-cli.zip
chmod +x ~/eim
~/eim --version
```
#### 下载 IDF 离线包 v5.5.4
```shell
curl -L -o ~/idf.zst https://dl.espressif.com/dl/eim/archive_vv5.5.4_linux-aarch64.zst
```
#### 安装 IDF
执行前把不用的程序关掉，至少给到3G空余内存
```
~/eim install --use-local-archive ~/idf.zst 
```
#### 激活 IDF - 自动开启
安装完成后会有提示，如有差异按提示进行
```shell
# 1. 定义路径
TARGET_CONFIG="$HOME/.bashrc"

# 2. 定义通用注入函数（接受 stdin）
update_block_stdin() {
    local block_id=$1
    local start_marker="# >>> $block_id Start >>>"
    local end_marker="# <<< $block_id End <<<"

    # 先删除旧块
    sed -i "/$start_marker/,/$end_marker/d" "$TARGET_CONFIG"

    # 直接从标准输入读取并追加
    {
        echo "$start_marker"
        cat  # 这里的 cat 会读取管道传过来的内容
        echo "$end_marker"
    } >> "$TARGET_CONFIG"
}

# 3. 注入代码块
cat << 'EOF' | update_block_stdin "Activate IDF"
# 激活 IDF
source "/root/.espressif/tools/activate_idf_v5.5.4.sh"
# 尽量多核编译
export CMAKE_BUILD_PARALLEL_LEVEL=8
# 开启缓存
export IDF_CCACHE_ENABLE=1
EOF

# 4. 刷新
source ~/.bashrc
```

#### 构建基本的位置
```shell
mkdir -p ~/esp
cd ~/esp
```

#### 环境构建成功
```
idf.py --version
xtensa-esp32-elf-gcc --version
```
不报错则成功



# Hello world

#### Hello world
```shell
cp -r $IDF_PATH/examples/get-started/hello_world ~/esp/
cd ~/esp/hello_world
```
#### 根据实际设置
```
idf.py set-target esp32s3
idf.py menuconfig
```

##### 激活高级设置
找到在 `menuconfig` 一级菜单找到  
`[ ] Make experimental features visible`  
`enter` 进行激活，然后 `s` 保存空格或回车关闭保存提示面板，`q` 退出后重新 `idf.py menuconfig` 进入
##### 修改 usb 串口形式
找到 `Top → Component config → ESP System Settings → Channel for console output`  
把 `Channel for console output (Default: UART0)` 改成  
`Channel for console output (USB Serial/JTAG Controller)`
##### 修改 Flash 大小
找到 `Top → Serial flasher config → Channel for console output`  
- 设置 `Flash size (4 MB)`  
- 【可选，建议关闭，开启后合并需要指定大小，因为没有接入硬件系统不知道】开启 `Detect flash size when flashing bootloader`  
##### 其他

省电  
`Top → Component config → Power Management`  
设置 `[*] Place Power Management module functions in IRAM` 把调节函数放内存
设置 `[*] Support for power management` 开启电源管理  
设置 `[*] Enable dynamic frequency scaling (DFS) at startup` 允许动态调节CPU频率   

禁用蓝牙与WIFI
正常不需要设置，因为可以通过最小系统构建按需加载，没有引用就没有开启，只需要在 `CMakeLists.txt` 中设置，即可开启
```
idf_build_set_property(MINIMAL_BUILD ON)
```



#### 常用指令

```
idf.py build

(cd build && exec esptool.py --chip esp32s3 merge_bin -o ../build-merge-bin/flash_all.bin @flash_args)
```
