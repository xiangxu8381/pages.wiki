# 一、windows，jdk8、maven、git
# 二、RocketMQ部署
## 1、下载
###  1.1地址：http://rocketmq.apache.org/release_notes/release-notes-4.6.0/
###  1.2选择‘Binary’进行下载
###  1.3解压工程
   我本地是解压在E:\excalibur\rocketmq-all-4.6.0-bin-release
## 2、配置
2.1系统环境变量
   变量名：ROCKETMQ_HOME
   变量值：E:\excalibur\rocketmq-all-4.6.0-bin-release
## 3、启动
### 3.1启动NAMESERVER
cmd进到E:\excalibur\rocketmq-all-4.6.0-bin-release\bin 
执行start .\mqnamesrv.cmd 启动nameserver 成功后弹出内容如下

`Java HotSpot(TM) 64-Bit Server VM warning: Using the DefNew young collector with the CMS collector is deprecated and will likely be removed in a future release`
`Java HotSpot(TM) 64-Bit Server VM warning: UseCMSCompactAtFullCollection is deprecated and will likely be removed in a future release.`
`The Name Server boot success. serializeType=JSON`
此框勿关闭
### 3.2启动BROKER
然后执行‘start mqbroker.cmd’，启动BROKER。成功后会弹出提示框，此框勿关闭。
如果：
` start .\mqbroker.cmd -n 127.0.0.1:9876 autoCreateTopicEnable=true`

`PS E:\excalibur\rocketmq-all-4.6.0-bin-release\bin> 错误: 找不到或无法加载主类 Files\Java\jdk1.8.0_131\lib\dt.jar;C:\Program`
解决：将runbroker.cmd中的
set "JAVA_OPT=%JAVA_OPT% -cp %CLASSPATH%"
改为：
set "JAVA_OPT=%JAVA_OPT% -cp "%CLASSPATH%""




