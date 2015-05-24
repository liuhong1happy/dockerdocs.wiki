## 生成ssh key

1、检查是否有已经生成的ssh key

    cd ~/.ssh

    ls

2、如果含有ssh key路径下面将会有如下文件

    config  id_rsa  id_rsa.pub  known_hosts

这个时候，我们需要备份原有的ssh key

    mkdir key_backup

    cp id_rsa* key_backup

如果不需要原来的ssh key仍然保留在文件夹下，则我们先删除好了

    rm id_rsa*

3、生成一个新的ssh key

    ssh-keygen -t rsa -C "your_email@example.com"

加入三个回车，密码为空。

4、复制ssh key

    cat ~/.ssh/id_rsa.pub



## 添加你的ssh key到github

1、登录github

2、登录后的右上角，点击setting

![login-github](https://github.com/liuhong1happy/dockerdocs/blob/master/Images/login-github.png)

3、再次点击左边的SSH keys

4、接着点击按钮 Add SSH key

![add-ssh-public-key](https://github.com/liuhong1happy/dockerdocs/tree/master/Images/add-ssh-public-key.png)


5、title就随便输入一个名称，把刚才复制好的ssh key粘贴到key里边去，点击Add ky后便顺利添加SSH key成功了。

## 验证SSH public key是否真的有效

1、键入命令查看

    ssh -T git@github.com

如果成功，则会输出

    Hi username! You've successfully authenticated, but GitHub does not# provide shell access.

2、如果你还是担心，那么我们clone一个项目下来试试

    git clone git@github.com:liuhong1happy/dockerdocs.git dockerdocs

    cd dockerdocs

    ls

如果文件夹下边真的含有内容，那么说明SSH public key添加成功了。