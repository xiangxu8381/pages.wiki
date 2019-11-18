## 1、配置用户名密码的时候用的明码直接解析的时候就报错
解决方案：
com.alibaba.druid.filter.config.ConfigTools 这个静态类里面encrypt方法加密账号密码
简单地写个main函数调用就好
不报解密失败了
## 2、d
Caused by: java.sql.SQLException: Unable to load authentication plugin 'caching_sha2_password'.
  5.7版本是：default_authentication_plugin=mysql_native_password
 8.x版本就是：default_authentication_plugin=caching_sha2_password
 有网友说是 将my.ini 中的配置改成5.7 就可以了，但是my.ini在哪儿呢。。。。
 安装目录：C:\Program Files\MySQL\MySQL Server 8.0 没有发现ini文件；
 又继续查找。 结果是在隐藏的 programdata文件夹下面。。在win+r 出现运行里面输入 %programdata% ,文件夹就出来了；
 终于找到，感激涕零啊。马上修改ini中的配置，重新服务器，发现还是不行。。。
。项目中mysql驱动已经更新适配了caching_sha2_password 的密码规则，升级到最新版本就可以了。
在数据库里面 select version();显示8.0.12,然后吧项目中的mysql的驱动改到对应版本

## 3、驱动没问题了后，连接还是报错
报解析地址的时候后面几个参数错了，因为后面几个参数拷的之前项目里面的5.7版本的，所以这里要改成对应8.0.12的参数方式
jdbc:mysql://localhost:3306/dev_yida_master?characterEncoding=utf8&useSSL=false&serverTimezone=UTC&allowPublicKeyRetrieval=true
这样子，项目就连上了本地数据库