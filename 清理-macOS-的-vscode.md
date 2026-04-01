在 macOS 上，VS Code 的**插件本体、缓存、用户配置**分属三个不同目录，我给你一次性列全（官方稳定版路径，2026最新）：

---

## 一、插件（Extensions）本体
**所有你手动安装的插件都在这里：**
```bash
~/.vscode/extensions/
```


- 每个插件一个文件夹（如 `ms-python.python-2024.8.0`）
- 可直接删除对应文件夹卸载插件
- **不是** `~/Library/...` 下面（很多人搞错）

**内置插件（VSCode自带）：**
```bash
/Applications/Visual Studio Code.app/Contents/Resources/app/extensions/
```

- 只读，不要删

---

## 二、缓存（Cache）
### 1. 主缓存（VSCode运行缓存）
```bash
~/Library/Caches/com.microsoft.VSCode/
```


### 2. 插件缓存（CachedExtensions）
```bash
~/Library/Caches/com.microsoft.VSCode/CachedExtensions/
```


### 3. 更新缓存（ShipIt 更新程序）
```bash
~/Library/Caches/com.microsoft.VSCode.ShipIt/
```


### 4. 插件自身的运行缓存/数据
```bash
~/Library/Application Support/Code/User/globalStorage/
```

- 存放插件的配置、状态、数据库、日志等

---

## 三、用户配置（Settings/快捷键/片段）
```bash
~/Library/Application Support/Code/User/
```

- `settings.json`
- `keybindings.json`
- `snippets/`

---

## 四、快速打开（命令面板）
- 打开插件目录：
  - `Cmd+Shift+P` → `Developer: Open Extensions Folder`
- 打开用户设置目录：
  - `Cmd+Shift+P` → `Preferences: Open User Settings (JSON)`

---

## 五、清理缓存（常用）
想彻底清缓存、解决卡顿/插件异常：
```bash
# 关闭 VSCode 后执行
rm -rf ~/Library/Caches/com.microsoft.VSCode
rm -rf ~/Library/Caches/com.microsoft.VSCode.ShipIt
rm -rf ~/.vscode/extensions/*-cache  # 各插件自己的缓存
```

重启 VSCode 即可。

---



**`~/Library/Application Support/Code/` 是 VS Code 在 macOS 上的专属私有目录，完全归 VS Code 专用，其他软件不会使用。**

### 一、为什么是专属的？
- **macOS 规范**：每个应用在 `Application Support` 下都有**自己命名的独立文件夹**（如 `Code/`、`Google/`、`Adobe/`），互不干扰。
- **VS Code 专有**：`Code` 是微软为 VS Code 指定的唯一目录名，**没有其他主流软件会占用**。
- **Electron 应用**：VS Code 基于 Electron 开发，`Code/` 是其标准数据路径，存放**用户配置、缓存、状态、全局插件数据**。

### 二、目录用途（再明确一次）
- **用户配置**：`Code/User/`（`settings.json`、`keybindings.json`）
- **全局缓存/状态**：`Code/CachedData/`、`Code/GPUCache/`、`Code/Service Worker/` 等
- **插件全局存储**：`Code/User/globalStorage/`（插件自身的数据库、状态）

### 三、与其他目录的区别
- **`~/.vscode/extensions/`**：**插件本体**（所有已装插件）
- **`~/Library/Caches/com.microsoft.VSCode/`**：**临时缓存**（可安全删除）
- **`~/Library/Application Support/Code/`**：**配置 + 持久化数据 + 状态**（核心目录）

### 四、安全操作
- **删除 `Code/`** = 重置 VS Code（恢复出厂设置）
- **删除 `~/.vscode/extensions/`** = 卸载所有插件

