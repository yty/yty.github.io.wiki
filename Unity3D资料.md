###UNet###
Unity5网络模块UNet介绍(与作者交流过一些问题，)
http://www.cnblogs.com/zhouxin/p/5820161.html

u3d5.1 unet同步总结
http://www.cnblogs.com/xianunity/p/5646138.html

Unity Study
http://tonytang1990.github.io/2015/07/15/Unity-Study/#Multiplayer_Networking

Create a container and then AssignClientAuthority
https://forum.unity3d.com/threads/create-a-container-and-then-assignclientauthority.386022/

Animator.SetTrigger/NetworkAnimator.SetTrigger Bug?
https://forum.unity3d.com/threads/animator-settrigger-networkanimator-settrigger-bug.370984/#post-2796480

Syncing scene object rotation over Unet?
https://www.reddit.com/r/Unity3D/comments/3s8yt8/syncing_scene_object_rotation_over_unet/

###Water###
Water wakes in Unity with C#
http://www.habrador.com/tutorials/water-wakes/2-water-wakes/


###android###
unity开发android游戏（一）搭建Unity安卓开发环境
http://blog.csdn.net/chenggong2dm/article/details/20654075

Unity开发Android游戏（二）Hello world！
http://blog.csdn.net/chenggong2dm/article/details/21875185

非常详细的测试unity与android之间的通讯操作
http://stephen830.iteye.com/blog/2088504

Unity3D：[3]Unity3D与Android交互的问题
http://jingyan.baidu.com/article/63acb44ad9774b61fcc17ed8.html

unity3d Android客户端与PC服务器实现Socket通信(wifi)
http://www.cnblogs.com/dwayne/archive/2012/05/22/Android_pc_wifi_socket.html

###Render###
修改rtt后的结果，未尝试成功
http://answers.unity3d.com/questions/17788/can-i-use-a-render-target-as-a-shader-property-whe.html

###VR###
https://github.com/eseedo/VRCourse/tree/master/Unity%205.3-VR

https://developer.oculus.com/documentation/game-engines/latest/concepts/unity-ovrplugin-132/

https://developer.oculus.com/documentation/mobilesdk/latest/concepts/mobile-troublesh-device-run-app-outside/

https://unity3d.com/cn/learn/tutorials/topics/virtual-reality/vr-overview

https://unity3d.com/cn/learn/tutorials/topics/virtual-reality/deploying-your-vr-project

http://blog.sina.com.cn/s/articlelist_1263924870_0_1.html

http://blog.csdn.net/hermanncain/article/category/6147994

http://blog.csdn.net/zscjob/article/month/2016/04

###shader###

shader使用顶点颜色(官方文档)
http://docs.unity3d.com/Manual/SL-VertexProgramInputs.html

surfaceShader中使用顶点颜色
http://answers.unity3d.com/questions/923726/unity-5-standard-shader-support-for-vertex-colors.html

StandardShader中使用顶点颜色
http://forum.unity3d.com/threads/standard-shader-with-vertex-colors.316529/

###video###

DirectShow 制作在Unity3D中可以设置进度的视频播放插件
http://www.cnblogs.com/easyfrog/p/3415151.html

###editor###
Unity中HideInInspector和SerializeField以及Serializable
http://www.cnblogs.com/nsky/p/4476279.html
http://blogs.unity3d.com/cn/2014/06/24/serialization-in-unity/

###c####
深拷贝与浅拷贝
http://www.cnblogs.com/lidabo/archive/2012/03/12/2392301.html

terry:通用的深拷贝的方法有局限，unity3d自己的类型无法支持。
http://forum.unity3d.com/threads/vector3-not-serializable.7766/

###post与request###
php上传图片分享
http://blog.csdn.net/he_wen_jian/article/details/41687033

Unity3d 资源断点下载(带流程图)
http://blog.csdn.net/pdw_jsp/article/details/50143757

unity3d 关于断点下载和整个下载(用于更新)
http://blog.csdn.net/yutyliu/article/details/24346459

###UI###
在Unity中使用UGUI修改Mesh绘制几何图形(VertexHelper )
http://www.cnblogs.com/jeason1997/p/5130413.html

鼠标穿透UI问题（Unity官方的解决方法）
http://www.cnblogs.com/fly-100/p/4570366.html

UGUI射线检测
http://blog.csdn.net/lyh916/article/details/50947026

### Blog###
秦元培
http://qinyuanpei.com/

国内不错的unity3d blog 
http://blog.csdn.net/langresser/article/category/1748961


### MISC###

u3d 平滑lookat 脚本
http://blog.csdn.net/nnsword/article/details/13060079

shader遮挡显示
http://blog.sina.com.cn/s/blog_89d90b7c0102vvd9.html

无意间看的Genesis黑历史
http://forum.unity3d.com/threads/new-genesis-3d-engine-unitys-rip-off.212477/ 

虚拟键盘
http://www.takohi.com/virtual-keyboard-with-unity/

###shader初始化###
UNITY_INITIALIZE_OUTPUT(Input, o);

###RenderTexture转Texture2D###
```
RenderTexture rendTex = tex as RenderTexture;
Texture2D tex2D = new Texture2D(rendTex.width, rendTex.height);
RenderTexture.active = rendTex;
tex2D.ReadPixels(new Rect(0, 0, rendTex.width, rendTex.height), 0, 0);
tex2D.Apply();
RenderTexture.active = null;

```

###runtime下获取内存大小###
http://posposi.blog.fc2.com/blog-entry-224.html
https://www.ptt.cc/bbs/GameDesign/M.1421152685.A.FAB.html
```
[StructLayout(LayoutKind.Sequential)]
    private struct MemInfo
    {
        public uint cb;
        public uint PageFaultCount;

//! 64bit version ?
//! http://feedback.unity3d.com/suggestions/additional-define-variables
#if (UNITY_64 || UNITY_EDITOR_64)

        public ulong PeakWorkingSetSize;
        public ulong WorkingSetSize;
        public ulong QuotaPeakPagedPoolUsage;
        public ulong QuotaPagedPoolUsage;
        public ulong QuotaPeakNonPagedPoolUsage;
        public ulong QuotaNonPagedPoolUsage;
        public ulong PagefileUsage;
        public ulong PeakPagefileUsage;

#else

        public uint PeakWorkingSetSize;
        public uint WorkingSetSize;
        public uint QuotaPeakPagedPoolUsage;
        public uint QuotaPagedPoolUsage;
        public uint QuotaPeakNonPagedPoolUsage;
        public uint QuotaNonPagedPoolUsage;
        public uint PagefileUsage;
        public uint PeakPagefileUsage;

#endif
    }

    [DllImport("psapi.dll", SetLastError = true)]
    static extern bool GetProcessMemoryInfo(IntPtr hProcess,
        out MemInfo info, uint cb);

    MemInfo _memInfo = new MemInfo();

    IntPtr hWnd = System.Diagnostics.Process.GetCurrentProcess().Handle;
    if (GetProcessMemoryInfo(hWnd, out _memInfo,
        (uint)Marshal.SizeOf(_memInfo)))
    {
        //! Total System Memory Usage
        WorkingSetSize = _memInfo.WorkingSetSize / 1048576f;
    }
```
```
private static float ofMap(float value, float inputMin, float inputMax, float outputMin, float outputMax, bool clamp)
    {
        if (Mathf.Abs(inputMin - inputMax) < Mathf.Epsilon)
        {
            print("ofMap: avoiding possible divide by zero, check inputMin and inputMax\n");
            return outputMin;
        }
        else
        {

            float outVal = ((value - inputMin) / (inputMax - inputMin) * (outputMax - outputMin) + outputMin);

            if (clamp)
            {
                if (outputMax < outputMin)
                {
                    if (outVal < outputMax) outVal = outputMax;
                    else if (outVal > outputMin) outVal = outputMin;
                }
                else
                {
                    if (outVal > outputMax) outVal = outputMax;
                    else if (outVal < outputMin) outVal = outputMin;
                }
            }

            return outVal;
        }
    }
```