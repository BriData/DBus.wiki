# 1 ZooKeeper

启动

    cd /app/dbus-0.3.0/zookeeper-3.4.6/bin
    ./zkServer.sh start

初始化

    vim /app/dbus-0.3.0/dbus-tools-0.3.0/conf/zk.properties

    dbus.zookeeper.servers=ip:port                                # zk集群地址端口
    dbus.kafka.BootstrapServers=ip:port                           # kafka集群地址端口

    vim /app/dbus-0.3.0/dbus-tools-0.3.0/conf/InitZooKeeper/mysql.properties

    url=jdbc:mysql://ip:port/dbusmgr?characterEncoding=utf-8      # jdbc连接串
    username=dbusmgr                                              # mysql管理库账号
    password=j0<C6cqcqr:DbusMgr                                   # mysql管理库密码

    cd /app/dbus-0.3.0/dbus-tools-0.3.0/bin
    ./initZK.sh

# 2 Kafka

启动

    nohup /app/dbus-0.3.0/kafka_2.11-0.10.0.0/bin/kafka-server-start.sh config/server.properties &

使用如下命令查看

    jps -l

如果存在kafka.Kafka进程，则表明kafka正在运行

查看kafka日志文件

    tail -f /app/dbus-0.3.0/kafka_2.11-0.10.0.0/logs/server.log

如果出现 `INFO [Kafka Server 1], started (kafka.server.KafkaServer)` 则表明kafka启动成功

# 3 Kafka Manager

启动方法请参考：https://github.com/yahoo/kafka-manager#starting-the-service

# 4 <a name="storm">Storm</a>

启动

    cd /app/dbus-0.3.0/apache-storm-1.0.1
    bin/storm nimbus &
    bin/storm supervisor &
    bin/storm ui &

查看storm进程

    jps -l

应当存在org.apache.storm.daemon.nimbus、org.apache.storm.ui.core、org.apache.storm.daemon.supervisor进程

全量、增量、抽取进程jar包

   DBus程序jar包应放置在指定文件夹下，供DBus web一键部署使用（也可手动启动jar包）：

创建splitter_puller、stream、extractor三个文件夹，分别用于存放全量、增量、抽取进程三个程序的jar包，<a href="https://pan.baidu.com/s/1o8wVR5o">获取jar包</a>，如图所示。
<p><img width="590" src="https://github.com/BriData/DBus/blob/master/img/3storm_jars_dir.png" alt="" height="273"></p>

配置web启动全量、增量、抽取进程启动脚本

   将启动脚本放在storm目录下，当web一键部署时，会调用该脚本启动全量、增量、抽取进程，<a href="https://github.com/BriData/DBus/blob/master/initScript/startTopology.sh">获取脚本</a>，如图所示。
<p><img width="590" src="https://github.com/BriData/DBus/blob/master/img/3storm_startTopology_dir.png" alt="" height="273"></p>



# 5 Grafana

rpm启动方式

    service grafana-server start

tar.gz启动方式

    /app/dbus-0.3.0/grafana-4.2.0/bin/grafana-server

查看是否可以访问grafana的地址：

    http://[ip]:3000

# 6 DBus Web

启动

    cd /app/dbus-0.3.0/dbus-mgr-0.3.0
    ./service.sh start                     # web service
    ./manager.sh start                     # manager
    ./httpserver.sh start                  # web
    ./proxy.sh start                       # proxy

用户名和密码默认都是`admin`
修改方法参见[Usage(1)#9-dbus-web](https://github.com/BriData/DBus/wiki/Usage(1)-Download,-Install,-Config#9-dbus-web)

DBus Web 访问地址为 http://ip:65533/dbus/

# 7 心跳

启动

    /app/dbus-0.3.0/dbus-heartbeat-0.3.0/heartbeat.sh

检查是否启动成功

    jps -l

应当存在 `com.creditease.dbus.heartbeat.start.Start` 进程