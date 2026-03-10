# Ubuntu 环境

## 使用秘钥
因为目前的环境并不是真正的 Ubuntu，所以 Git 默认找的是一个 /root/.ssh 的路径，这个路径默认是不存在的（生成了秘钥会自动生成一个 /root/.ssh），所以需要把秘钥转移到这个路径才有效，但这样后期添加秘钥也是非常麻烦。比较简单的办法就是直接修改 ssh_config 让 ssh 直接去用指定的秘钥

```shell
nano /etc/ssh/ssh_config
```
```txt
Host github.com
    HostName github.com
    User git
    IdentityFile /etc/ssh/ssh_host_ed25519_key  # 可换需要的秘钥（非pub文件）
    IdentitiesOnly yes
    StrictHostKeyChecking yes  # no 可以避免首次连接询问 yes/no (测试环境用)
```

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
