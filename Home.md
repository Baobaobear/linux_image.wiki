这是一个linux镜像的小repo，用于方便初学者跳过复杂的安装过程直接用U盘体验linux环境

在Release找到你需要的镜像（7zip的分卷），下载下来解压缩后，得到一个zip文件，然后请使用belenaEtcher刷入U盘或SD卡等，就可以用于系统启动了，支持UEFI或BIOS启动，另外需要关闭Secure Boot和Fast Boot。

默认的密码是`baobao`，进入系统后可自行修改。进入后，默认分区只有7G，不要更新系统，先用分区工具对主分区扩容（最好保留个4G到8G的空间分配一个swap分区并启用），再进行更新。


