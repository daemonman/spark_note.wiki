# 编译Spark
* 编译整个Spark2x：

`mvn clean -DskipTests -Pspark-2.1 install -s /D/apache-maven-3.3.9-bin/settings_for_V1R2C50_RC2_saprk2_Carbon_inter.xml`
* 编译单个模块：

`mvn clean -DskipTests  install -s /D/apache-maven-3.3.9-bin/settings_for_V1R2C50_RC2_saprk2_Carbon_inter.xml`