# 编译Spark
* 编译整个Spark2x：

`mvn clean -DskipTests -Pspark-2.1 install -s /D/apache-maven-3.3.9-bin/settings_for_V1R2C50_RC2_saprk2_Carbon_inter.xml`
* 编译单个模块：

`mvn clean -DskipTests  install -s /D/apache-maven-3.3.9-bin/settings_for_V1R2C50_RC2_saprk2_Carbon_inter.xml`


# 使用linux编译
远程机器：10.90.46.61

用户密码：root Huawei12#$

在linux机器上下载项目：

repositry路径：/opt/bill_folder/mvn_repositry
code路径：/opt/bill_folder/code/fic70

修改setting文件中本地路径：

编译命令：mvn -Phive-thriftserver -Phive -Pyarn -Phadoop-2.7 -Dhadoop.version=2.7.2 -Dhbase.version=1.0.2 -Dzookeeper.version=3.5.1 -DskipTests -Dmanifest.version=1.3.0 clean install -Dcheckstyle.skip=true -Dscalastyle.skip=true -s /opt/bill_folder/soft/apache-maven-3.3.9/fic70_v1r2c70_public_kernel_settings.xml
