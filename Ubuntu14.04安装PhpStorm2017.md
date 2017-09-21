Ubuntu14.04安装PhpStorm步骤：
===========================
## Ubuntu安装Oracle java8
由于PhpStorm是用Java语言写的，所以我们首先要在Ubuntu系统上安装Oracle Java，最新版本是Oracle Java 8，可以使用PPA安装．
>1.先卸载默认的openjdk

    sudo apt-get purge openjdk*
>2.使用PPA安装最新的jdk

    sudo add-apt-repository ppa:webupd8team/java
    sudo apt-get update
    sudo apt-get install oracle-java8-installer
>3.安装好Oracle Java 8后，运行下面的两条命令来设置Java的环境变量．

    sudo apt-get install oracle-java8-set-default
    source /etc/profile
## Ubuntu安装PhpStorm
>1.首先在[Jetbrains官网](http://www.jetbrains.com/phpstorm/download/index.html/)下载phpstorm的tar包.
也可以使用wget来下载tar包．

    wget https://d1opms6zj7jotq.cloudfront.net/webide/PhpStorm-2017.2.2.tar.gz
>2.下载完成后，打开一个终端窗口．将工作目录切换到下载目录，然后解压下载好的tar.gz文件．

    tar xvf PhpStorm-2017.2.2.tar.gz
>3.在当前的工作目录下会生成一个新的目录，PhpStorm-172.3968.35．为了保持系统整洁有序，把这个目录移到/opt/目录下．

    sudo mv PhpStorm-172.3968.35/ /opt/phpstorm/
>4.创建一个软链接．

    sudo ln -s /opt/phpstorm/bin/phpstorm.sh /usr/local/bin/phpstorm

>5.在终端里输入phpstorm命令来启动PhpStorm程序．

    phpstorm
## phpstorm 激活服务器
http://idea.imsxm.com (2017-04-24 可用)


