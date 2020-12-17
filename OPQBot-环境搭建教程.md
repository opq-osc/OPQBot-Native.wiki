`OPQBot`是个优秀的跨平台机器人框架，本体支持以lua脚本为编程语言的插件，扩展支持`SocketIO`，便于使用其他编程语言进行插件编写，为Mac协议。以`Amd64`版本为例，演示`OPQBot`环境搭建过程
环境：Win10 20H2 + WSL（ Ubuntu 20.04.1 LTS ）
因其 Windows 版本限制过多，所以使用`Amd64`版本作为折中办法
    
一、WSL环境搭建<br>
    不多谈，按照百度来的教程搭建即可[Win+Linux单系统解决方案——WSL（入门篇）](https://www.jianshu.com/p/6b02948b3d37)<br>
二、拥有一个GitHub账号<br>
    必须步骤，自行解决<br>
三、下载OPQBot本体<br>
    [聊天室地址](https://gitter.im/OPQBOT/OPQ)     若未发现下载地址则向上翻消息记录，下载其中的`Amd64`版本<br>
    ![](https://hellobaka-1301240544.cos.ap-beijing.myqcloud.com/60.png)<br>
    需要能够解压tar与gz格式的解压程序，如`7-ZIP`等<br>
    解压获得框架本体<br>
    ![](https://hellobaka-1301240544.cos.ap-beijing.myqcloud.com/OIYGU0@5NL0R4%7DJ3PJALK.png)<br>
四、获取Gitter TOKEN<br>
   通过第二步获得的GitHub账号可以登录[Gitter](https://developer.gitter.im/apps)，复制下此处的`TOKEN`<br>
   ![](https://hellobaka-1301240544.cos.ap-beijing.myqcloud.com/4I%7DFTFUFRM0ZM@4LV%5B2V@5O.png)<br>
   使用文本编辑器打开框架本体下的 `CoreConf.conf` 配置文件，在Token处填写复制到的文本   <br>
   ![](https://hellobaka-1301240544.cos.ap-beijing.myqcloud.com/%40KG%7D5%7DJ%5B%5DGJ8%7B5%7DA%7BPUAVL.png)<br>
五、启动框架<br>
    此处你的默认WSL环境已经搭建完成，并可以正常启动<br>
    控制台建议使用`Windows Terminal`可以在微软应用商店下载。也可以使用`cmd`或者`Powershell`<br>
    将配置好的框架复制进`C:\Users\你的windows用户名`下，便于启动<br>
    ![](https://hellobaka-1301240544.cos.ap-beijing.myqcloud.com/RWU2MVHPWP40K3ZDN.png)<br>
    输入`bash`启动Linux子系统，使用`./OPQBot/OPQBot`的形式启动应用（按照上面截图的路径，就是启动OPQBot目录下的OPQBot文件，大小写不敏感）<br>
    ![](https://hellobaka-1301240544.cos.ap-beijing.myqcloud.com/1CIWDMRV$OZ56)B5I%7DB8U%5BJ.png)<br>
    等待约半分钟，等红框内的`Everything is OK！`出现之后就可以登录了<br>
    默认本地打开端口为8888。<br>
    打开浏览器，输入`127.0.0.1:8888/v1/Login/GetQRcode`获取登录二维码，使用手机扫码<br>
    ![](https://hellobaka-1301240544.cos.ap-beijing.myqcloud.com/1CIWDMRVOZ56B5IB8UJ.png)<br>
    初次登录可能会断开几次，耐心等待，表现为界面显示"UnRegister In Conn ……"等字样，刷新网页，重新扫码即可。<br>
    刷新出Cookie等信息表示成功上线，就可以进行插件等操作<br>
六、插件相关<br>
    推荐项目[参考](https://github.com/OPQBOT/OPQ/wiki/%E7%9B%B8%E5%85%B3%E9%A1%B9%E7%9B%AE)<br>
    将自己喜欢的插件复制进`Plugins`文件夹即可<br>
七、推荐进行的操作<br>
    默认插件中有默认同意进群、加好友等敏感操作，建议修改插件内容，按以下步骤操作<br>
    1. 打开Plugins\Events.lua<br>
    2. 在第`61`行代码前添加注释符号`--[[` 在`63`行末尾添加注释结束符号 `]]--`<br>
    3. 在第`137`行代码前添加注释符号`--[[` 在`154`行末尾添加注释结束符号 `]]--`<br>
    4. 在第`178`行代码前添加注释符号`--[[` 在`184`行末尾添加注释结束符号 `]]--`<br>