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