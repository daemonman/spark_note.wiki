
# 使用linux编译
远程机器：10.90.46.61

用户密码：root Huawei12#$

在linux机器上下载项目：

repositry路径：/opt/bill_folder/mvn_repositry
code路径：/opt/bill_folder/code/fic70

修改setting文件中本地路径：

编译spark2x：mvn -Phive-thriftserver -Phive -Pyarn -Phadoop-2.7 -Dhadoop.version=2.7.2 -Dhbase.version=1.0.2 -Dzookeeper.version=3.5.1 -DskipTests -Dmanifest.version=1.3.0 clean install -Dcheckstyle.skip=true -Dscalastyle.skip=true -s /opt/bill_folder/soft/apache-maven-3.3.9/fic70_v1r2c70_public_kernel_settings.xml

编译spark1.5:mvn -Pbigtop-dist  -Phive-thriftserver -Phive -Pyarn  -Psparkr -Pdatasight-hadoop-2.7 -Phbase -Pexample -Dmaven.compile.fork=true  -Dhadoop.version=2.7.2 -Dhbase.version=1.0.2 -Dzookeeper.version=3.5.1 -DskipTests -Dmanifest.version=1.5.1-V100R002C50RC2SPC200 clean install -s /opt/bill_folder/soft/apache-maven-3.3.9/fic70_v1r2c70_public_1.5_settings.xml

hive 1.5:
mvn clean package -Phadoop-2 -DskipTests -Dhadoop-23.version=2.7.2 -Dhbase.hadoop2.version=1.0.2 -Dzookeeper.version=3.5.1 -Dom.version=1.5.1 -s /opt/bill_folder/soft/apache-maven-3.3.9/fic70_v1r2c70_public_1.5_settings_hive.xml
