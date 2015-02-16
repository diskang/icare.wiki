参考[Spring MVC 教程,快速入门,深入分析](http://elf8848.iteye.com/blog/875830)
简要介绍一下：

####web.xml中的配置
    
    <!-- 加载Spring配置文件 -->
    <context-param>
        <param-name>contextConfigLocation</param-name>
        <param-value>  classpath*:/spring-context*.xml</param-value>
    </context-param>
    <context-param>
        <param-name>spring.profiles.default</param-name>
        <param-value>production</param-value>
    </context-param>
    <listener>
        <listener-class>org.springframework.web.context.ContextLoaderListener</listener-class>
    </listener>
指明了配置文件的文件名，不使用默认配置文件名，而使用spring-context前缀的xml配置文件。

    <!-- Spring MVC -->
    <servlet>
        <servlet-name>springServlet</servlet-name>
        <servlet-class>org.springframework.web.servlet.DispatcherServlet</servlet-class>
        <init-param>
            <param-name>contextConfigLocation</param-name>
            <param-value>classpath*:/spring-mvc*.xml</param-value>
        </init-param>
        <load-on-startup>1</load-on-startup>
    </servlet>
    <servlet-mapping>
        <servlet-name>springServlet</servlet-name>
        <url-pattern>/</url-pattern>
    </servlet-mapping>
  
`<load-on-startup>1</load-on-startup>`是启动顺序，让这个Servlet随Servlet容器一起启动。

 
####Servlet拦截匹配规则可以自已定义，拦截哪种URL合适？

当映射为`@RequestMapping("/user/add")`时，为例：

1. 拦截*.do、*.htm， 例如：/user/add.do
这是最传统的方式，最简单也最实用。不会导致静态文件（jpg,js,css）被拦截。
 
2. 拦截/，例如：/user/add,配置文件里用了这种方法
可以实现现在很流行的REST风格。很多互联网类型的应用很喜欢这种风格的URL。
弊端：会导致静态文件（jpg,js,css）被拦截后不能正常显示。想实现REST风格，要激活Tomcat的defaultServlet来处理静态文件，在最开始web.xml加入`<servlet-name>default</servlet-name>`
	`<url-pattern>*.jpg</url-pattern>`,每种文件都要加一个
3. 拦截/*，这是一个错误的方式，请求可以走到Action中，但转到jsp时再次被拦截，不能访问到jsp。

####配置spring-context.xml（有注释）

####配置spring-mvc.xml（有注释）
<mvc:annotation-driven /> 是一种简写形式，使得可以通过注解的形式来注入bean，简化了开发

spring-mvc.xml的<context:component-scan>只扫描Controller，而 spring-context.xml里的不包含Controller。否则你定义在spring-context.xml里的事务就要失效了。
