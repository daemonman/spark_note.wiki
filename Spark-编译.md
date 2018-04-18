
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

hive spark2x:
mvn clean package  -Phadoop-2 -DskipTests -Dhadoop-23.version=2.7.2 -Dhbase.hadoop2.version=1.0.2 -Dzookeeper.version=3.5.1 -Dom.version=1.5.1 -s /opt/bill_folder/soft/apache-maven-3.3.9/fic70_v1r2c70_public_kernel_settings.xml
访问DBService：
su - omm
source 变量 /opt/huawei/Bigdata/FusionInsight_BASE_V100R002C70/install/FusionInsight-dbservice-2.7.0> source .dbservice_profile
登陆DB server /opt/huawei/Bigdata/FusionInsight_BASE_V100R002C70/install/FusionInsight-dbservice-2.7.0> gsql -p 20051 -U hive -d hivemeta -W HiveUser@
输入 \d 显示表名
输入 q 退出显示
找到表名后可以运行语句 
select * from xxx where xx=xx;
select * from TBLS where tbl_name='test_ml_raw'
select * from TABLE_PARAMS tblp where TBL_ID ='37'
select * from TABLE_PARAMS tblp where tblp.TBL_ID in (select TBL_ID from TBLS where tbl_name='hisg01')

