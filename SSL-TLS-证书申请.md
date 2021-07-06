# 准备工作
>域名注册（[点击这里](www.freenom.com)）
>
>托管域名到 Cloudflare，提前做好解析（[点击这里](dash.cloudflare.com)）
>
>后面 ACME 脚本申请证书，需要安装以后才可以进行使用，禁止直接使用 ACME 目录下面的证书文件

# Acme 脚本申请证书
Acme 脚本申请证书，是我们用到的最常见的一种证书的申请方式，它有很多的申请方法，大家只需要找到一种适合自己的也就好了。

不管用下面的何种方式申请，都需要安装 Acme，有一部分的申请场景需要用到相关的插件，所以我们需要提前安装。

下面环境的安装方式，大家根据自己的系统选择命令安装就好了。
>apt update -y          #Debian/Ubuntu 命令
>
>apt install -y curl    #Debian/Ubuntu 命令
>
>apt install -y socat    #Debian/Ubuntu 命令