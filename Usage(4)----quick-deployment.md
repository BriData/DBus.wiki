<h3>DBA配置说明</h3>

<li><h4>Canal</h4></li>
<p>1、在源库中创建Canal用户，授权并启动，具体操作见此脚本<a href="https://github.com/BriData/DBus/blob/master/initScript/canal.sql/">canal.sql</a></p>
<pre>-- canal密码可由dba指定
CREATE USER canal IDENTIFIED BY '你的密码:Canal';  
GRANT SELECT, REPLICATION SLAVE, REPLICATION CLIENT ON *.* TO 'canal'@'%';
FLUSH PRIVILEGES; </pre>
详细信息参考canal wiki说明：<a href="https://github.com/alibaba/canal/wiki/QuickStart">canal官方文档</a></p>
<p>2、在canal安装目录下，修改配置文件</p>
<pre>
cd /app/dbus-0.3.0/canal

vim conf/canal.properties
canal.port=port                                          # canal端口号，同一台服务器上不能相同
canal.zkServers=ip:port/DBus/canal/otter-testdb          # 配置zk中canal节点，testdb是新加线的名称，此路径必须和zk上/DBUS/Extractor/testdb-mysql-extractor/config.properties中的canal.zk.path相同
canal.instance.filter.query.dcl = true                   # 抽取dcl语句
canal.instance.filter.query.dml = true                   # 抽取dml语句</pre>

<pre>
mkdir conf/testdb
vim conf/testdb/instance.properties

canal.instance.mysql.slaveId = 1234

# position info
canal.instance.master.address = ip:port                  # mysql主机ip与端口
canal.instance.master.journal.name =
canal.instance.master.position =
canal.instance.master.timestamp =

# username/password
canal.instance.dbUsername = canal                        # canal账号
canal.instance.dbPassword = canal                        # canal密码
canal.instance.defaultDatabaseName =
canal.instance.connectionCharset = UTF-8

# table regex
canal.instance.filter.regex = .&lowast;\\..&lowast;                   # 默认抽取所有表

</pre>
<p>3、zk上的相关配置</p>
<pre>
在zk中创建节点/DBus/canal/otter-testdb
</pre>
<p>4、启动</p>
<pre>bin/startup.sh</pre>
<p>查看canal进程</p>
<pre>jps -l</pre>
<p>应当存在com.alibaba.otter.canal.deployer.CanalLauncher进程</p>
<li><h4>dbus配置</h4></li>
<ul>
<p>1、创建dbus库，用户，授权并启动；</p>
<p>2、创建dbus schema的心跳表和拉全量表；</p>
<p>3、赋予dbus用户对源端数据库待抽取表的select权限；</p>
<p>具体操作见此脚本<a href="https://github.com/BriData/DBus/blob/master/initScript/dbus.sql/">dbus.sql</a></p>
</ul>
<h2>一键上线步骤（如有问题具体参考FAQ<a href="https://github.com/BriData/DBus/wiki/FAQ#faq_deployment_err">一键上线为何失败</a>）</h2>
<p>1、进入dbus web页面，点击New DataLine</p>
<p><img width="649" src="https://github.com/BriData/DBus/blob/master/img/quick%20deployment_01.png" alt="" height="300"></p>
<p>2、填写数据源基本信息</p>
<p><img width="649" src="https://github.com/BriData/DBus/blob/master/img/quick%20deployment_02.PNG" alt="" height="300"></p>
<p>3、下拉选择要添加的schema，勾选要添加的表，点击next；</p>
<p><img width="649" src="https://github.com/BriData/DBus/blob/master/img/quick%20deployment_03.PNG" alt="" height="300"></p>
<p>4、修改ZK配置</p>
<P>首先展开ZK节点，显示提示信息节点Not Existed，点击Clone ZkConf From Templates，修改ZK配置</P>
<p><img width="649" src="https://github.com/BriData/DBus/blob/master/img/quick%20deployment_04.PNG" alt="" height="300"></p>
<P>刷新后如下图，不再显示Not Existed，ZK配置完成</P>
<p><img width="649" src="https://github.com/BriData/DBus/blob/master/img/quick%20deployment_05.png" alt="" height="300"></p>
<p>5、启动Topology</p>
<p><img width="649" src="https://github.com/BriData/DBus/blob/master/img/quick%20deployment_06.png" alt="" height="300"></p>
<P> 　　分别点击dispatcher-appender、splitter-puller、extractor的启动按钮，系统则根据path路径自动执行相应 topology的shell脚本，启动成功后Status状态变为running</P>
<p><img width="649" src="https://github.com/BriData/DBus/blob/master/img/quick%20deployment_07.png" alt="" height="300"></p>
<p>新线部署完成</p>
<p>6、确认新线部署成功</p>
<p>　　新线部署完成后可以打开grafana确认新添加表的数据是否被dbus stream系统抽取并处理，如下图，两组则线图分别表示：计数和延时，正常情况下计数图中"分发技计数器"和"增量计数器"两条线是重合的，如果出现问题请参考FAQ：<a href="https://github.com/BriData/DBus/wiki/FAQ#faq_grafana_err">grafana中无法显示统计数据的常见解决方案</a></p>
<p><img width="649" src="https://github.com/BriData/DBus/blob/master/img/add_schema_table_5.png" height="300"/> 
</p>