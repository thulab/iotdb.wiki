# 0.7.0到0.8.0-snapshot说有如下变动：

1. 客户端cli工具单独变成一个子项目，相应的启动脚本也迁移到该子项目下
2. 【重要】 JDBC增加了一个非用户的新功能。因此，当前版本的IOTDB只能用当前版本的JDBC进行操作，以前版本的IOTDB不能用现在的JDBC操作，现在版本的JDBC也不能操作以前版本的IOTDB。
3. 现在打包前会做环境清理，以前需要动手rm -rf lib/，现在不需要了。
4. 以前打包时有些jar包会重复打两次，现在不会了。

iotdb打包的命令变成:
> mvn clean package -pl iotdb -am -Dmaven.test.skip=true

cli打包命令变成
> mvn clean package -pl iotdb-cli -am -Dmaven.test.skip=true

jdbc安装到本地maven仓库命令：
> mvn clean install -pl jdbc -am -Dmaven.test.skip=true

如果使用之前的IoTDB可以升级，而且不需要重新导数据
jdbc升级方法：
> mvn clean install -pl jdbc -am -Dmaven.test.skip=true

iotdb升级方法：
先关掉iotdb，然后执行
> mvn clean package -pl iotdb -am -Dmaven.test.skip=true

以后再使用的过程中尽量保证JDBC和IOTDB版本对应！
望大家周知!