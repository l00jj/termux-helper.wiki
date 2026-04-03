#### 查看内存
```shell
free -h
```

#### 检查物理核心总数（如 0~7 代表 8 核）
```shell
cat /sys/devices/system/cpu/present
```

#### 检查当前在线核心（如 0~7 代表 8 核）
```shell
cat /sys/devices/system/cpu/online
```

#### 创建项目目录
```shell
mkdir -p ~/aitouch
```

#### 递归删除全部
```shell
rm -rf /path/to/directory
```

#### 开通 adb 无线
```shell
(cd /.../android-tools && npm run adb_over_tcp)
```

#### 充电亮屏
```shell
adb -s 127.0.0.1:5555 shell svc power stayon true
```