1.  首次使用时发现无法通过 http://find.synology.com/ 或者synology assistant 找到设备。

解决办法：群晖管理界面，控制面板——安全性——自动封锁，启用取消。（但通过http还是不行）
后来查到[官方文档](https://www.synology.com/zh-cn/knowledgebase/DSM/help)，应该是通过ez-internet向导就行了。但我的路由器不在兼容范围内，暂时无法验证。


2.存储池和存储空间的创建顺序区别。
https://post.smzdm.com/p/670972/

3.安装gitlab,mac下必须要命名id_rsa
https://www.jianshu.com/p/e19c989442d4

4.gitlab在群晖下的各种坑

https://www.v2ex.com/t/471285

https://www.046569.com/

5.一个不怕死的
https://blog.csdn.net/timhuang1893/article/details/82432519

6.台湾gitea大佬

http://ahbbz.minister.fun/shxiz_bos3I/_10_Gitea_Gitlab_Jenkins_/


7.如果确定自己是否是公网ip

https://www.chiphell.com/thread-821248-1-3.html


8.gitlab.rb的生成
https://blog.csdn.net/u011241606/article/details/51471367

***

## PuTTY 笔记

1，下载https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html

2，安装后运行PuTTY,进行Host Name的ip设置（我的nas）

3，点击Open,会提示你如果信任此主机，点击是，如果只想进行一次行连接，选择否。（也就是将密钥添加不添加到缓存），如果不信任还可以选择取消。

4，执行后会提示Server unexpectedly closed network connection，然后我们去Connection里的SSH/Auth/GSSAPI取消里面的Attemp GSSAPI authentication(SSH-2 only)在次连接即可。

5，注意登陆的用户是我nas的登陆用户而不是gitlab的。

6登陆完成后，可以输入ssh-keygen -t rsa -C 来生成你的key,后面要输入密码。[可参考此链接](https://www.jianshu.com/p/94b39f278214)


7.生成完成后，可使用cat id_rsa.pub来查看你的key,我们把他复制到gitlab的SSH keys 里结束。
 

如果遇到ssh git@192.168.1.2 提示输入密码始终不正确的情况，需要检查sshd_config的设置。因为默认设置是允许root登陆，但禁止用密码方式。

[可参考此链接](https://www.cnblogs.com/miaodi/p/6718950.html)

