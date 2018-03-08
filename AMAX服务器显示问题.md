# 低分辨率无法显示
## 原因
可能是内核升级

# 远程vnc常用指令
* 启动：`vncserver`　每开启一个server对应vnc-viewer一个viewer
* 设置分辨率：`vncserver -geometry 1366x768`
* 关闭一个vncserver：`vncserver -kill :1` 冒号后对应序号
* vnc-viewer为10.13.23.95:1