# Ubuntu 内核

[内核下载地址](http://kernel.ubuntu.com/~kernel-ppa/mainline/)　 <br>
内核有不同版本，如　generic和lowlatency(低延时)，可能用于不同作用。　<br>
## 内核安装
下载后`sudo dpkg -i *.deb`安装即可。<br>
## 内核卸载
`sudo apt-get remove linux-` tab 出要卸载的remove即可。<br>
一般分为headers和image。  <br>
**同时内核网站给出一些补丁可以安装**_(?不确定如何使用)_
## 注意
**内核不要只留一个版本**：否则这一个内核崩溃后很难进入系统，相反，可以通过其他低版本备用内核进入系统进行内核重装等修复。

