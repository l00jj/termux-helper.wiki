# Ubuntu 环境中最快捷使用 Git SSH

直接修改 ssh_config 让 ssh 直接去用指定的秘钥

```shell
nano /etc/ssh/ssh_config
```
```txt
Host github.com
    HostName github.com
    User git
    IdentityFile /etc/ssh/ssh_host_ed25519_key
    IdentitiesOnly yes
    StrictHostKeyChecking ask
```

> IdentityFile:  
> 可换需要的秘钥地址（非pub文件地址）  
>   
> StrictHostKeyChecking:  
> yes 如果 known_hosts 中指纹对不上，直接报错退出，需要原始手动写入；  
> no 自动信任，就算指纹不在也将其加入 known_hosts 并继续连接，当指纹对不上会发出警告，但也会通过；  
> ask (默认) 弹出提示问你 yes/no，允许后才写入并连接；  




# Ubuntu 环境注意事项

因为目前的环境并不是真正的 Ubuntu，所以 Git 默认找的是一个 /root/.ssh 的路径，但这个路径并不存在

路径 /root/.ssh 默认不存在，但生成新秘钥会默认生成

路径 /etc/ssh/ssh_config 优先级最高，所以该路径 ssh_config 的优先级高于 /root/.ssh/ssh_config


# Ubuntu 环境指南

## 生成秘钥

直接填写
```shell
nano /etc/ssh/ssh_host_ed25519_key
```

可以直接内容拷贝秘钥和公钥，但使用会有权限问题，需要秘钥只读，故需要修改权限
```shell
chmod 600 /etc/ssh/ssh_host_ed25519_key
```

直接生成（邮箱可换成任何标记），位置会在生成后提示，默认 /root/.ssh
```shell
ssh-keygen -t ed25519 -C "your_email@example.com"
```


## Git 使用秘钥
比较简单的办法就是直接修改 ssh_config 让 ssh 直接去用指定的秘钥

```shell
nano /etc/ssh/ssh_config
```
```txt
Host github.com
    HostName github.com
    User git
    IdentityFile /etc/ssh/ssh_host_ed25519_key
    IdentitiesOnly yes
    StrictHostKeyChecking ask
```

如果提交出现报错要求 user.email, user.name
```shell
git config --global user.email "@l00.com"
git config --global user.name ""
```


## ssh 的位置
```shell
ls /etc/ssh
```

## 查看秘钥
```shell
cat /etc/ssh/ssh_host_ed25519_key.pub
```

## 其他功能

测试
```shell
ssh -T git@github.com
```

遇到 `No ED25519 host key is known for github.com and you have requested strict checking. Host key verification failed.`
```
ssh-keygen -R github.com
```

创建 ~/.ssh
```shell
mkdir -p /root/.ssh
```