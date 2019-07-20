## 主要根据这个帖子的步骤安装的。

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

## iphone查数据到pc没有反应的问题：
之前电脑一直可以顺利连接,itunes,windows的资源管理,windows的设备管理器都显示正常.但是这次设备管理器,资源管理器都不行,更别说itunes了.
1.坚信数据线是产自加利福利亚的原装进口.(特么的就一根数据线,进口个鬼哦!!)
2.更换了电脑上的USB接口依旧不行.
3.上面步骤完成之后依旧不行的,需要继续坚信数据线是原装进口,超级牛逼数据线.--->你可以向下看了.
4.services.msc打开"服务"检查以下四个服务是否正常开启,如果没开启,请右键服务点"启动".
(1).Apple Mobil Device Service正常开启
(2).Bonjour正常开启
(3)Device Install Service正常开启
(4)Device Setup Manager正常开启.
搞定之后,重新插拔iphone,应该会有一个安装过程,当然,也许没有安装过程.稍微等等,搞定!