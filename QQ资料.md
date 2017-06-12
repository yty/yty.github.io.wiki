【CTO】北京|无情公子<hyzboy@gmail.com> 16:48:59 

AlphaTest快就主要是因为有pixel discard后，PreZ会全部改为PostZ

而在ps4上，你如果确认你的fragment shader不会引起depth变化，你可以强制要求PreZ

ps3主要是因为cell架构特别,要加速的手段需要独立学，而且学了之后其它地方用不到。。

当你画大面积的草地时，或是动物皮毛，人物头发时。。。。。ps4相比xb1就立马就显现出来性能优势了。

***

幽玄 2017/5/25 20:29:15

unity3d的一个双标准

 var p = camera.projectionMatrix 在C#脚本里面,p.GetRow(2).w是shader里面UNITY_MATRIX_P[2].w的两倍。这说明，C#脚本提供的投影矩阵projectionMatrix 用z范围是opengl的(-1,1)的cvv来推导出的，在shader里面提供的投影矩阵UNITY_MATRIX_P用的z范围是(0,1)的cvv来推导出的。
我之前以为他喵的在光栅化的时候对z值做的映射，看来是错了。

打了个apk，测试结果是shader中UNITY_MATRIX_P[2].w还是用的z值为(0,1)的cvv（dx流）推出的，而不是opengl的(-1,1)
unity版本：5.4
测试方法：取camera的n=1,f=100，如果dx的cvv盒来推，应该有P[2].w≈-1.0101，如果是opengl的，P[2].w≈-2.0202，把P[2].w传到frag以float4(0,-P[2].w/2,0,1)输出，如果是暗绿色(0,0.5,0)，说明是dx的；如果是绿色(0,1,0,1)，说明是opengl的。手机上输出是暗绿色，说明用的还是dx那种cvv盒。

我觉得只有inverse z会影响一些自定义效果，其实具体矩阵里存啥一般没人在意

reversed-z主要是要跟浮点数深度值搭配才能起到效果，因为浮点数的精度分布和1/z的精度分布刚好达成了一种互补。传统的无符号整型z-buff用上reversed-z也没有任何帮助

就要看显卡支持不支持ARB_depth_buffer_float
***
[北京]Zhoy

struct和class的区别
不用释放。struct 是值类型。栈内结束就自己释放了。跟new 一个 int一样。即便是用new 的。
而class  new的是堆里面的。会放到垃圾回收堆里收集 他自己决定时机释放

c#里有传值和传引用两种说法，类似c++。
我没记错的话，struct做参数时是值传递，class做参数时是引用传递
类似于c++里class做参数时不带&和带&的情况

struct不好用的一点，比方说一个class里用了一个 struct 对象。还不能单独 改他的里面的值。
而要先弄一个临时的结构体。把原先的那个完全赋值给他。然后再改这个临时的里面的域。然后再 把临时的整体赋值回去
