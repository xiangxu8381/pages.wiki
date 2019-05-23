在项目中使用redis做缓存，当运行一段时间后就会出现如下错误：Could not get a resource from the pool，然后在看具体的异常信息就是JedisPool中获取不到jedis对象，也就是说连接池中没有可用的jedis。

自己的第一反应就是把最大链接数（setMaxTotal）调大一些，刚开始设置了100、后来200、在后来2000都不行

然后上网一搜发现大家的回答也都是修改最大连接数，如下demo就是网上一篇博客的解释：

1、产生原因：客户端去redis服务器拿连接（代码描述的是租用对象borrowObject）的时候，池中无可用连接，即池中所有连接被占用，且在等待时候设定的超时时间后还没拿到时，报出此异常。

2、解决办法：调整JedisPoolConfig中maxActive为适合自己系统的阀值。

--------------------- 
作者：QH_JAVA 
来源：CSDN 
原文：https://blog.csdn.net/qh_java/article/details/54669973 
