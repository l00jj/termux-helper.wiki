#### 查看内存
`free -h`

#### 检查物理核心总数（如 0~7 代表 8 核）
`cat /sys/devices/system/cpu/present`

#### 检查当前在线核心（如 0~7 代表 8 核）
`cat /sys/devices/system/cpu/online`

#### 创建项目目录
`mkdir -p ~/aitouch`

#### 递归删除全部
`rm -rf /path/to/directory`
