这是一个linux镜像的小repo，用于方便初学者跳过复杂的安装过程直接用U盘体验linux环境

在以下目录找到你需要的镜像，点击进去，就找到若干个7zip的分卷，下载下来解压缩后，得到一个zip文件，然后请使用balenaEtcher刷入U盘或SD卡等，就可以用于系统启动了，支持UEFI或BIOS启动，另外需要关闭Secure Boot和Fast Boot。

默认的密码是`baobao`，登陆密码和root密码都一样，进入系统后可自行修改。

UEFI版本已带有2G的swap分区，主分区有10G，刷入后可以直接更新使用，同时支持BIOS启动，不够用（剩余空间不足1G）时再做扩容操作即可。
BIOS版本已带有512M的swap分区，主分区有6G，刷入后可以直接更新使用，不够用（剩余空间不足1G）时再做扩容操作即可。

## UEFI版本

- [ubuntu 20.04.1](https://github.com/Baobaobear/linux_image/releases/tag/kubuntu20.04full)
- [xubuntu 20.04.1](https://github.com/Baobaobear/linux_image/releases/tag/xubuntu20.04full)
- [kubuntu 20.04.1](https://github.com/Baobaobear/linux_image/releases/tag/ubuntu20.04full)

## BIOS版本

- [Bunsenlabs20200802](https://github.com/Baobaobear/linux_image/releases/tag/Bunsenlabs20200802)