1，如果NetworkIdentity的Server Only 和 Local Player Authority都不勾选，那么这个Go是否同时属于Server和Client.也就是2者都有权限可以控制。

2，如果在Server上Spawn出若干GameObject。这些GO上都有一个脚本，而脚本中有一个[ClientCallback]的函数来调用[Command]的函数来同步当前Go的位置。那么是否每个客户端每帧都会执行一次？如果是的话要如何来优化这个现象？ 

注意：这些Go是允许被任意一个客户段来改变位置的，但可以限制同一时刻只能有一个客户端改变位置。

