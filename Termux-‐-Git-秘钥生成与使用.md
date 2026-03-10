# Ubuntu 环境

## 注意事项
因为目前的环境并不是真正的 Ubuntu，所以 Git 默认找的是一个 /root/.ssh 的路径，但这个路径并不存在

路径 /root/.ssh 默认不存在，但生成新秘钥会默认生成

路径 /etc/ssh/ssh_config 优先级最高，所以该路径 ssh_config 的优先级高于 /root/.ssh/ssh_config


## 使用秘钥
比较简单的办法就是直接修改 ssh_config 让 ssh 直接去用指定的秘钥

```shell
mkdir -p /root/.ssh
nano /etc/ssh/ssh_config
```
```txt
Host github.com
    HostName github.com
    User git
    IdentityFile /etc/ssh/ssh_host_ed25519_key  # 可换需要的秘钥（非pub文件）
    IdentitiesOnly yes
    StrictHostKeyChecking accept-new
```


StrictHostKeyChecking | 行为模式 | 安全等级 | 适用场景
-- | -- | -- | --
yes | 绝对信任。如果指纹不在 known_hosts 中，或者指纹对不上，直接报错退出，拒绝连接。 | 最高 | 正式环境、涉及核心代码同步。
no | 自动信任。如果指纹不在，会自动将其加入 known_hosts 并继续连接；如果指纹对不上，会发出警告。 | 较低 | 自动化脚本、频繁重装的开发容器（如 Proot/Docker）。
ask (默认) | 询问用户。弹出提示问你 yes/no，得到允许后才写入并连接。 | 中等 | 手动操作终端。

StrictHostKeyChecking accept-new 的妙处：如果是第一次连接（不在 known_hosts 里），它会自动信任并写入，不会报错；但如果以后 GitHub 的指纹变了（可能遭遇中间人攻击），它依然会拦截报错。这在你这种经常变动的容器开发环境下是“黄金平衡点”。


## ssh 的位置
```shell
ls /etc/ssh
```

## 查看秘钥
```shell
cat ssh_host_ed25519_key.pub
```

## 生成秘钥
后面的邮箱实际可以换成任何标记
```shell
ssh-keygen -t ed25519 -C "your_email@example.com"
```
https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent#generating-a-new-ssh-key

## Github 中使用
使用对应的 .pub 内容进行黏贴即可

测试
```shell
ssh -T git@github.com
```

如果提交出现报错要求 user.email, user.name
```shell
git config --global user.email "p20pro@l00.com"
git config --global user.name "p20pro"
```

如果直接内容拷贝的秘钥，还会遇到权限问题，不允许任何人都能读的权限秘钥
```shell
chmod 600 /etc/ssh/ssh_host_ed25519_key
```

遇到 `No ED25519 host key is known for github.com and you have requested strict checking. Host key verification failed.`
```
ssh-keygen -R github.com
```