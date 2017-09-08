# 添加mysql client 依赖
如果编译代码需要在dbus-commons的pom.xml文件中添加，mysql依赖。

例如：
        # 你需要添加 mysql 依赖在这里 mysql-connector-java
        <dependency>
            <groupId>mysql</groupId>
            <artifactId>mysql-connector-java</artifactId>
            <version>5.1.35</version>
        </dependency>