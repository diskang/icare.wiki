# Web Application 与 Rest Web Service 权限控制实现

## 实现所需基础类

BaseEntity.java -entity支持类实现

BaseMapper.java -Mapper支持类实现

CrudMapper.java -CrudMapper支持类实现

DataEntity.java -数据Entity类

Privilege.java

PrivilegeMapper.java

Role.java

RoleMapper.java

User.java

UserMapper.java

BaseService.java

## Shiro 配置

    <!-- 定义 Shiro 主要业务对象  ，可以设置自定义的多Realms应用-->
    <bean id="securityManager" class="org.apache.shiro.web.mgt.DefaultWebSecurityManager">
        <!-- <property name="sessionManager" ref="sessionManager" /> -->
        <property name = "realms">
            <list>
                <!-- Web Application Realm -->
                <ref bean = "systemAuthorizingRealm"/>
                <!-- Web Service Realm -->
                <ref bean = "statelessRealm"/>
            </list>
        </property>  
        <property name="subjectFactory" ref="subjectFactory"/>
        <property name="cacheManager" ref="shiroCacheManager" />
        <!-- 一种token只使用一个realm -->
        <property name="authenticator.authenticationStrategy" ref="firstExceptionStrategy"/>
    </bean>

    <!-- stateless Realm实现 -->  
        <bean id="statelessRealm"   
            class="com.sjtu.icare.modules.sys.utils.security.StatelessRealm">  
        <property name="cachingEnabled" value="false"/>  
    </bean>  
    
    <!-- Subject工厂 -->  
    <bean id="subjectFactory"   
        class="com.sjtu.icare.modules.sys.utils.security.StatelessDefaultSubjectFactory"/> 
    
    <!-- stateless Filter --> 
    <bean id="statelessAuthcFilter"   
        class="com.sjtu.icare.modules.sys.utils.security.StatelessAuthcFilter"/>
    
    <!-- 一种token只使用一个realm策略bean --> 
    <bean id="firstExceptionStrategy"   
        class="com.sjtu.icare.modules.sys.utils.security.FirstExceptionStrategy"/>
