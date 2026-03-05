# Ubuntu 环境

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

