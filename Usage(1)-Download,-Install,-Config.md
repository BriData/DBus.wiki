# DBus依赖一些组件，以下是依赖组件的配置和安装说明

# 1 ZooKeeper

下载地址：http://zookeeper.apache.org/releases.html

配置

    vim /app/dbus-0.3.0/zookeeper-3.4.6/conf/zoo.cfg
    maxClientCnxns=0                    # 单个客户端最大连接数，0为不限制
    autopurge.snapRetainCount=3         # 日志和快照文件保留3个
    autopurge.purgeInterval=1           # 日志和快照文件清理周期为1小时


推荐zk集群节点个数为奇数

# 2 Kafka

下载地址：http://kafka.apache.org/downloads

配置：

    vim /app/dbus-0.3.0/kafka_2.11-0.10.0.0/config/server.properties:
    message.max.bytes=10485760          # 消息最大为10M
    delete.topic.enable=true            # 允许真正删除topic

推荐Kafka集群节点个数为奇数

# 3 Kafka Manager（可选）
推荐使用kafka manger

下载地址：https://github.com/yahoo/kafka-manager/releases

配置：https://github.com/yahoo/kafka-manager#configuration

# 4 Storm

下载地址：http://storm.apache.org/downloads.html

配置：

    vim /app/dbus-0.3.0/apache-storm-1.0.1/conf/storm.yaml
    nimbus.seeds: ["ip1","ip2",...]     # 高可用
    worker.childopts="-Xmx3072m"        # 推荐配置worker内存大小为3G

# 5 Canal

下载地址：https://github.com/alibaba/canal/releases

# 6 Grafana

下载地址：https://grafana.com/grafana/download

导入配置脚本[Schema](https://github.com/BriData/DBus/blob/master/initScript/grafana-schema.cfg)和[Table](https://github.com/BriData/DBus/blob/master/initScript/grafana-table.cfg)

# 7 Influxdb

下载地址：https://github.com/influxdata/influxdb

请参考：https://github.com/BriData/DBus/wiki/QuickStart#2-influxdb%E9%85%8D%E7%BD%AE

# 8 DBus 管理库脚本

在管理库导入[DBus管理库脚本](https://github.com/BriData/DBus/blob/master/initScript/dbusmgr.sql)

    source dbusmgr.sql

# 9 DBus Web

配置

    cd /app/dbus-0.3.0/dbus-mgr-0.3.0/conf

    vim application.properties

    administrator = admin                                   # 登陆用户名
    password = admin                                        # 登陆密码

    zk.servers=ip1:port,ip2:port,...                        # zk集群地址与端口


    vim mybatis.properties
    url=jdbc:mysql://ip:port/dbus?characterEncoding=utf-8   # DBus管理库JDBC连接串
    username=dbus                                           # DBus管理库账号
    password=dbus                                           # DBus管理库密码

# 10 心跳

配置

    vim /app/dbus-0.3.0/dbus-heartbeat-0.3.0/conf/zk.properties
    zk.str=ip:port                                                     # zk地址和端口

    vim /app/dbus-0.3.0/dbus-heartbeat-0.3.0/conf/jdbc.properties
    DB_URL=jdbc:mysql://localhost:3306/dbusmgr?characterEncoding=utf-8 # DBus管理库JDBC连接串
    DB_USER=dbusmgr                                                    # DBus管理库账号
    DB_PWD=j0<C6cqcqr:DbusMgr                                          # DBus管理库密码