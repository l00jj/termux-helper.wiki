
### 远程开发
主要针对远程直接控制 ubuntu 环境，使用 vscode 的 Remote-ssh 插件，在左下角 >< 符号。使用 vscode 的远程 ssh 进入 ubuntu 并不能通过 termux 环境，只能直接在 ubuntu 中建立 ssh 进入。

电脑或其他接入端配置 Remote-SSH
```
# p20 termux 远程
Host MyTermuxPhone
	HostName 192.168.31.183
	User root
	Port 10088
```


### Git 远程仓库同步修改问题

如果远程手机上仓库只是拉取没有提交功能那么比较麻烦一些，需要处理分支问题，下面是比较简单的两个方法

方法一：先隐藏拉取再还原
```shell
git stash        # 把本地未 commit 的变动暂时藏起来
git pull         # 放心拉取远程代码
git stash pop    # 把藏起来的修改拿出来合并
```

方法二：直接覆盖
```shell
git checkout .   # 撤销所有本地修改
git pull         # 拉取远程
```

### 展示仓库中的路径
```shell
git ls-tree -r origin/main --name-only | grep ./ # 展示远端路径
git ls-files ./ # 展示本地路径
```


### 删除 .gitignore 中忽略的文件
```shell
git ls-files -i --exclude-standard -z | xargs -0 git rm --cached
```