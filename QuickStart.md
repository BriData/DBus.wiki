<B>环境说明</B>
<ul>
    <li>Java 8及以上版本；</li>
    <li>MysqlDB用于保存测试数据和dbus管理数据；</li>
    <li>Influxdb用于保存实时统计数据；</li>
    <li>Granfana用于展示实时状态；</li>
</ul>

<h2>1 Mysql配置</h2>
<p>1.下载Mysql, 以v5.7.19为例&nbsp;&nbsp;&nbsp;&nbsp;访问：<a href="https://dev.mysql.com/downloads/mysql/" target="_blank">https://dev.mysql.com/downloads/mysql/</a></p>
<p>2.安装Mysql</p>
<p>3.配置Mysql
<pre class="java" name="code">vim /etc/my.cnf
[mysqld]
log-bin=mysql-bin
binlog-format=ROW
server_id=1</pre>
</p>
<p>4.启动Mysql
<pre class="java" name="code">service mysqld start</pre>
</p>


<h2>2 influxDB配置</h2>
<p>1.下载influxDB， 以v1.1.0为例&nbsp;&nbsp;&nbsp;&nbsp;访问：<a href="https://portal.influxdata.com/downloads" target="_blank">https://portal.influxdata.com/downloads</a></p>
<p>2.安装influxDB</p>
<p>3.启动influxDB
<pre class="java" name="code">service influxdb start</pre>
</p>
<p>4.初始化influxDB</p>

<pre class="java" name="code">#登录influx
influx

#执行初始化脚本
create database dbus_stat_db
use dbus_stat_db
CREATE USER "dbus" WITH PASSWORD 'dbus!@#123'
ALTER RETENTION POLICY autogen ON dbus_stat_db DURATION 15d</pre>

<h2>3 DBus-0.3.0下载、安装、启动</h2>
<p>1.下载dbus-0.3.0&nbsp;&nbsp;&nbsp;&nbsp;访问：<a href="https://pan.baidu.com/s/1misWlug" target="_blank">https://pan.baidu.com/s/1misWlug</a></p>
<p>2.安装dbus-0.3.0&nbsp;&nbsp;<font color="red">必须在app目录下</font>
<pre class="java" name="code">
mkdir /app
cd /app
tar -zxvf dbus-0.3.0.tar.gz</pre>
</p>
<p>3.初始化mysql数据库</p>
<pre class="java" name="code">#以root身份登录mysql客户端，执行初始化脚本
source /app/dbus-0.3.0/DBus-0.3.0.sql</pre>

<p>4.启动dbus-0.3.0  （启动项比较多，请耐心等待，如果失败请查看<a href="https://github.com/BriData/DBus/wiki/FAQ#q4%E4%B8%80%E9%94%AE%E4%B8%8A%E7%BA%BF%E4%B8%BA%E4%BD%95%E5%A4%B1%E8%B4%A5" target="_blank">Q4:一键上线为何失败？</a>）
<pre class="java" name="code">cd /app/dbus-0.3.0
./start.sh</pre>
</p>

<h2>4 Grafana配置</h2>
<p>1.登录到http://ip:3000/login</p>
<p><img width="590" src="https://github.com/BriData/DBus/blob/master/img/quick_start_4_1.png" alt="" height="273"></p>
<p>2.修改grafana数据源</p>
<p><img width="590" src="https://github.com/BriData/DBus/blob/master/img/quick_start_4_2.png" alt="" height="273"></p>
<p><img width="590" src="https://github.com/BriData/DBus/blob/master/img/quick_start_4_3.png" alt="" height="273"></p>
<p><img width="590" src="https://github.com/BriData/DBus/blob/master/img/quick_start_4_4.png" alt="" height="273"></p>

<h2>5 验证是否安装成功</h2>
<p>1.插入数据验证
<pre class="java" name="code">
#登录测试用户
mysql -u testschema -p     #testschema账户密码参考/app/dbus-0.3.0/readme.txt

#执行测试脚本
use testschema;
INSERT INTO test_table (NAME, BIRTHDAY) VALUES ('ASFASFASF', '2017-09-04 11:32:20');
INSERT INTO test_table (NAME, BIRTHDAY) VALUES ('QWEQWEQWE', '2017-09-05 11:32:20');
</pre>
</p>

<p>2.查看DBus是否实时获取到数据</p>
<p><img width="300" src="https://github.com/BriData/DBus/blob/master/img/quick_start_5_1.png" alt="" height="273"></p>
<p><img width="590" src="https://github.com/BriData/DBus/blob/master/img/quick_start_5_2.png" alt="" height="273"></p>
<p><img width="590" src="https://github.com/BriData/DBus/blob/master/img/quick_start_5_4.png" alt="" height="273"></p>
<p><img width="590" src="https://github.com/BriData/DBus/blob/master/img/quick_start_5_5.png" alt="" height="273"></p>