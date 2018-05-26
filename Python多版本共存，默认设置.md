# Python默认版本设置方法
[教程链接](https://blog.csdn.net/weixin_40327641/article/details/79156587)

在`/usr/bin`目录下修改软链接指向即可 <br>
`/usr/bin$ sudo ln -s /usr/bin/python3.5 /usr/bin/python ` <br>
此时，Python默认版本即修改为3.5

# Python2，Python3版本直接使用
使用Python时，不适用`python`指令，而是加上版本号，例如：
* Python2.7：`python2`或`python2.7`
* Python3 ：`python3`或`python3.*`