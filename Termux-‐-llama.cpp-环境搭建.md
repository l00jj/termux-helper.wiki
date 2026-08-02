## 第一步：创建环境

由于变动较大，参考正常创建 ubuntu 流程

## 第二步：安装必要环境

### Nodejs

由于前端是采用 vite 故需要 node 进行编译且版本需要较新

不然会去进行 huggingface 下载，需要修改网络代理

### 安装 Python 并指定虚拟环境

```shell
apt update && apt install -y nano python3 python3-pip python3-venv
```

```shell
# 建立一个专门存放环境的目录
mkdir -p ~/venv

# 在那里创建你的 llama 环境
python3 -m venv ~/venv/llm-env

# 激活时直接指定路径
source ~/venv/llm-env/bin/activate
```

## 第三步：必要工序

**关键点是屏蔽 Termux 宿主环境的工具干扰**

Termux 中如果安装了 cmake 或相关工具，在 proot 环境编译时会优先去找宿主的工具链，由于宿主 Termux 是安卓环境不是 linux，会编译失败，所以需要屏蔽宿主工具链

使用 GCC 进行编译和运行，相比 Clang 会慢些，但保证成功率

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
cat << 'EOF' | update_block_stdin "LLM Config"
# 优先使用 proot 工具链，尽量避免使用宿主工具
export PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# 清除旧的 CMake 缓存干扰
unset CPATH
unset LIBRARY_PATH
# 使用 Python 虚拟环境
source ~/venv/llm-env/bin/activate
# 添加 llama.cpp 的执行路径
export PATH="$PATH:$HOME/llama.cpp/build/bin"
EOF

# 4. 刷新
source ~/.bashrc
```

## 第四步：编译 llama.cpp

```shell
# 必要依赖
apt update && apt install -y build-essential cmake git libssl-dev libopenblas-dev libhwloc-dev
```

```
git clone https://github.com/ggerganov/llama.cpp
# cd ~/llama.cpp && git pull 
```

```shell
# 进入目录并彻底清空环境
rm -rf ~/llama.cpp/build
mkdir ~/llama.cpp/build
cd ~/llama.cpp/build

# 强制环境隔离的 CMake 配置
cmake .. \
  -DCMAKE_BUILD_TYPE=Release \
  -DLLAMA_SERVER=ON \
  -DCMAKE_FIND_ROOT_PATH=/usr \
  -DCMAKE_FIND_ROOT_PATH_MODE_PROGRAM=ONLY \
  -DCMAKE_FIND_ROOT_PATH_MODE_INCLUDE=ONLY \
  -DCMAKE_FIND_ROOT_PATH_MODE_LIBRARY=ONLY

# 编译 (使用 GCC)
make -j$(nproc)
```

> **如果编译有问题**
> 查询 `grep "com.termux" CMakeCache.txt` 是否为空，如不为空可能就是工具链调度问题

## 第五步：安装魔塔

```shell
pip install modelscope --break-system-packages -i https://pypi.tuna.tsinghua.edu.cn/simple
```

> **如出现意外中断需要修复**
> pip install --upgrade --force-reinstall modelscope --break-system-packages -i https://pypi.tuna.tsinghua.edu.cn/simple


