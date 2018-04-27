# 同意系统提示的更新后，再次关机开机系统无法进入可视化桌面

出现很多问题，查看启动问题或启动过程中的错误，可以通过启动内核的**recovery**模式来启动，会显示相关信息。

## The system is running in low-graphic mode
可能是系统更新内核导致NVIDIA显卡驱动挂掉，但是log记录似乎并没显示内核有更新，且重装过NVIDIA显卡驱动后依然不行。
### 可能原因：
1. NVIDIA驱动掉了
2. 显示相关的软件受损或有问题，有lightdm、xorg等
3. 相关配置有问题，如xorg配合的文件xorg.conf

**查看进程**：进程树：`pstree`
![pic](file:///home/steven/Desktop/111.png)