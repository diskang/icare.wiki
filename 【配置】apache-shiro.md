此文档需要完善
####在pom.xml中配置相关的jar包：

- shiro-core
- shiro-spring
- shiro-web
- shiro-ehcache
- ehcache-core
- ehcache-web
因为shiro要用到ehcache，所以把ehcache也装下

###在web.xml中配置

    <filter>
        <filter-name>shiroFilter</filter-name>
        <filter-class>org.springframework.web.filter.DelegatingFilterProxy</filter-class>
        <init-param>
        <!-- 该值缺省为false,表示生命周期由SpringApplicationContext管理,设置为true则表示由ServletContainer管理 -->
          <param-name>targetFilterLifecycle</param-name>
          <param-value>true</param-value>
        </init-param>
    </filter>
    <filter-mapping>
        <filter-name>shiroFilter</filter-name>
        <url-pattern>/*</url-pattern>
    </filter-mapping>

####spring-context-shiro.xml
  ...
配置过滤连：（需要结合实际情况修改）

    /static/** = anon
    /userfiles/** = anon
    ${adminPath}/login = authc
    ${adminPath}/logout = logout
    ${adminPath}/** = user

####ehcache缓存配置——spring-context.xml

    <bean id="cacheManager" class="org.springframework.cache.ehcache.EhCacheManagerFactoryBean">
        <property name="configLocation" value="classpath:${ehcache.configFile}" />
    </bean>

config文件在/resources/cache/*


