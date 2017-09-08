## 全量拉取

1. 进入web Data Table模块，点击FullPuller按钮，发送全量请求消息，如下图所示。
<p><img width="590" src="https://github.com/BriData/DBus/blob/master/img/6initial_load_1.png" alt="" height="273"></p>

点击拉全量按钮后，会向增量程序发送一个全量请求消息，增量程序接收到此消息后，会暂时停止运行，等待全量操作完成。全量操作完成后，会向增量程序发送一个拉取结束消息，增量程序接收到此消息后，会继续开始运行。若全量拉取过程中出现异常，也会通知增量程序继续运行，同时会将错误消息写入zookeeper。

2. 查看拉取进度

发送全量拉取请求后，可以在zk上查看拉取进度信息，有两种方式可以查看拉取进度：

1）进入web ZK Manager模块，找到/DBus/FullPuller节点，该节点下存放全量拉取结果信息，找到mydb/cbm/t22/11，该节点即为上一步要拉取的table进度信息。
<p><img width="590" src="https://github.com/BriData/DBus/blob/master/img/6initial_load_2.png" alt="" height="273"></p>

2）通过ReadZK功能读取进度信息。

点击FullPuller按钮后，点击more下面的ReadZK按钮，如下图所示。
<p><img width="590" src="https://github.com/BriData/DBus/blob/master/img/6initial_load_3.png" alt="" height="273"></p>

点击ReadZK按钮后，显示table拉取状态信息，如下图所示。
<p><img width="590" src="https://github.com/BriData/DBus/blob/master/img/6initial_load_4.png" alt="" height="273"></p>







