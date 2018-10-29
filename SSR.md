ssr 相比于ss 更加稳定，推荐安装ssr
之前在网上找很久没找到如何在Linux环境下运行ssr，后来通过这个脚本安装ssr，亲测可用
安装以后可通过　ssr start或者　ssr config　命令运行ssr
使用root用户登录，运行以下命令：

`wget http://www.djangoz.com/ssr ` <br>
`sudo mv ssr /usr/local/bin ` <br>
`sudo chmod 766 /usr/local/bin/ssr` <br>
`ssr install` <br>
`ssr config ` <br>


[SSR出处](https://www.djangoz.com/2017/08/16/linux_setup_ssr/)