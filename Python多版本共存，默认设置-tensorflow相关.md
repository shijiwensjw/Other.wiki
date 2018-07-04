# Python默认版本设置方法
[教程链接](https://blog.csdn.net/weixin_40327641/article/details/79156587)

在`/usr/bin`目录下修改软链接指向即可 <br>
`/usr/bin$ sudo ln -s /usr/bin/python3.5 /usr/bin/python ` <br>
此时，Python默认版本即修改为3.5

# Python2，Python3版本直接使用
使用Python时，不适用`python`指令，而是加上版本号，例如：
* Python2.7：`python2`或`python2.7`
* Python3 ：`python3`或`python3.*`

# tensorflow匹配Python版本,默认安装在相对应的Python的目录下
如:
* tensorflow 0.11 对应Python2, 其安装在 `usr/local/lib/Python2.7/` 目录下
* tensorflow r1.6 对应Python3, 根据选择后的Python版本,其安装在 `usr/local/lib/Python3.5/` 目录下

## 和Python相关的基本都是如上类似tensorflow,比如还有 ipython, jupter

# tensorflow