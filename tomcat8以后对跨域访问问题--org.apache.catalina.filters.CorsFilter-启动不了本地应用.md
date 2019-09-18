原文：https://blog.csdn.net/qq_40910788/article/details/87917502

把如下这段，添加在 conf > web.xml中，（我是添加在 589行左右), 然后，再重启Tomcat就OK了。

<filter>
  <filter-name>CorsFilter</filter-name>
  <filter-class>org.apache.catalina.filters.CorsFilter</filter-class>
  <init-param>
    <param-name>cors.allowed.origins</param-name>
    <param-value>*</param-value>
  </init-param>
</filter>
<filter-mapping>
  <filter-name>CorsFilter</filter-name>
  <url-pattern>/*</url-pattern>
</filter-mapping>
————————————————
版权声明：本文为CSDN博主「程序帝国」的原创文章，遵循 CC 4.0 BY-SA 版权协议，转载请附上原文出处链接及本声明。
原文链接：https://blog.csdn.net/qq_40910788/article/details/87917502