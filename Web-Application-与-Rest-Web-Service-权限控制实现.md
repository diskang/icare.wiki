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
                <ref bean = "systemAuthorizingRealm"/>
                <ref bean = "statelessRealm"/>
            </list>
        </property>
        <property name="subjectDAO.sessionStorageEvaluator.sessionStorageEnabled" value="false"/>  
        <property name="subjectFactory" ref="subjectFactory"/>
        <property name="cacheManager" ref="shiroCacheManager" />
        <property name="authenticator.authenticationStrategy" ref="firstExceptionStrategy"/>
    </bean>

