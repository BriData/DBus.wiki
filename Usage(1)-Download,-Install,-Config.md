dbus依赖一些组件，以下是依赖组件的配置和安装说明。

# 1 ZooKeeper

下载地址：http://zookeeper.apache.org/releases.html

配置

    vim zoo.cfg
    maxClientCnxns=0                    # 单个客户端最大连接数，0为不限制
    autopurge.snapRetainCount=3         # 日志和快照文件保留3个
    autopurge.purgeInterval=1           # 日志和快照文件清理周期为1小时


推荐zk集群节点个数为奇数

# 2 Kafka

下载地址：http://kafka.apache.org/downloads

配置：

    vim config/server.properties:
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

    vim conf/storm.yaml
    nimbus.seeds: ["ip1","ip2",...]     # 高可用
    worker.childopts="-Xmx3072m"        # 推荐配置worker内存大小为3G

# 5 Canal

下载地址：https://github.com/alibaba/canal/releases

配置：

    vim conf/canal.properties
    canal.zkServers=ip:port/DBus/canal          # 配置zk中canal节点
    canal.instance.filter.query.dcl = true      # 抽取dcl语句
    canal.instance.filter.query.dml = true      # 抽取dml语句

在源库导入[Canal配置脚本](https://github.com/BriData/DBus/blob/master/initScript/canal.sql)

详细配置请参考：https://github.com/alibaba/canal/wiki

# 6 Grafana

下载地址：https://grafana.com/grafana/download

# 7 Influxdb

下载地址：https://github.com/influxdata/influxdb

请参考：https://github.com/BriData/DBus/wiki/QuickStart#2-influxdb%E9%85%8D%E7%BD%AE

# 8 DBus MySql脚本

在管理库导入[DBus管理库脚本](https://github.com/BriData/DBus/blob/master/initScript/dbusmgr.sql)

    source dbusmgr.sql

在源库导入[DBus源库脚本](https://github.com/BriData/DBus/blob/master/initScript/dbus.sql)

    source dbus.sql

# 9 DBus Web

配置

    cd /app/dbus-0.3.0/dbus-mgr-0.3.0/conf

    vim application.properties
    zk.servers=ip1:port,ip2:port,...                        # zk集群地址与端口

    vim consumer.properties
    bootstrap.servers=ip:port,ip:port,...                   # kafka集群地址与端口

    vim mybatis.properties
    driver=com.mysql.jdbc.Driver                            # 驱动
    url=jdbc:mysql://ip:port/dbus?characterEncoding=utf-8   # jdbc连接
    username=dbus                                           # 用户名
    password=dbus                                           # 密码
