主要根据这个帖子的步骤安装的。

1.需要注意的是EPS分区大于300m
2.然后使用CloverConfigurator 显示Eps分区，然后把EFI 复制到Eps里。


之前的求助帖：
变色龙换成clover引导后确实快了不少，但是关于本机里的显存显示变成0了（显卡是GTX760），显卡关闭注入后系统第一次启动会失败（显卡关闭后显存正常），第二次才能进入，但是也不稳定，会死机或自动重启

自己爬帖解决，给同样困扰的做参考
在config.plist中
加<string>slide=0 dart=0 darkwake=1 nvda_drv=1 kext-dev-mode=1</string>clover 
关闭显卡注入
<key>NVidia</key>
<false/>

改过后显存正常了，也不需要重启2次进系统了
GTX 750 是Nvidia Quadro K4000.开普勒构架的，取消显卡注入即可，Clover回自动修复并识别