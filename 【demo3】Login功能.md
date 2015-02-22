使用了apache-shiro来验证login

####配置spring-context-shiro.xml
安全认证过滤器

    <bean id="shiroFilter" class="org.apache.shiro.spring.web.ShiroFilterFactoryBean">
        ...
        <!-- 要求登录时的链接，默认会自动寻找Web工程根目录下的"/login.jsp"页面 -->
        <property name="loginUrl" value="${adminPath}/login" />
        ...
    </bean>

Shiro连接约束配置,即过滤链的定义

    <property name="filterChainDefinitions">
        <value>
            /static/** = anon
            /userfiles/** = anon
            ${adminPath}/login = authc
            ${adminPath}/logout = logout
            ${adminPath}/** = user
         </value>
    </property>
 
- anon：它对应的过滤器里面是空的,什么都没做,
- authc：该过滤器下的页面必须验证后才能访问,它是Shiro内置的一个拦截器org.apache.shiro.web.filter.authc.FormAuthenticationFilter
这里我们自定义了一个包含验证码的拦截器，见 /common/security/shiro/FormAuthenticationFilter.java

####数据库：建立user表

    CREATE TABLE T_USER
    (

	id int NOT NULL AUTO_INCREMENT COMMENT '编号',
	username varchar(30) NOT NULL COMMENT '登录名',
	password varchar(80) NOT NULL COMMENT '密码',
	user_id int NOT NULL COMMENT '用户id',	
	user_type int NOT NULL COMMENT '用户类型',
	register_date Date COMMENT '注册时间',
	cancel_date	Date COMMENT '注销时间',
    PRIMARY KEY (id)
    ) COMMENT = '用户表';

####entity层、persistence层（略）
如果不明白的话，见[demo2](https://github.com/diskang/icare/wiki/%E3%80%90%E9%85%8D%E7%BD%AE%E3%80%91%E3%80%90%E4%BD%BF%E7%94%A8%E3%80%91%E3%80%90demo2%E3%80%91Mybatis)

文件位置
- java/**/sys/entity/User.java
- java/**/sys/persistence/UserMapper.java
- resources/**/UserMapper.xml

####服务层
java/**/sys/service/SystemService.java

*TODO*

####web层（LoginController）
java/**/sys/web/LoginController.java

LoginController负责打开登录页面(GET请求)和登录出错页面(POST请求)

    @Controller
    public class LoginController extends BaseController{
        /**
         * 管理登录
         */
        @RequestMapping(value = "${adminPath}/login", method = RequestMethod.GET)
        public String login(HttpServletRequest request, HttpServletResponse response, Model model) {
            User user = UserUtils.getUser();
            // 如果已经登录，则跳转到管理首页
            if(user.getUsername() != null){
                return "redirect:"+Global.getAdminPath();
            }
            return "module/sys/sysLogin";
        }

        /**
         * 登录失败，真正登录成功的POST请求由shiro 的Filter完成了
         * 这个controller是捡酱油的
         */
        @RequestMapping(value = "${adminPath}/login", method = RequestMethod.POST)
        public String login(@RequestParam(FormAuthenticationFilter.DEFAULT_USERNAME_PARAM) String username, HttpServletRequest request, HttpServletResponse response, Model model) {
            User user = UserUtils.getUser();
            // 如果已经登录，则跳转到管理首页
            if(user.getUsername() != null){
                return "redirect:"+Global.getAdminPath();
            }
            model.addAttribute(FormAuthenticationFilter.DEFAULT_USERNAME_PARAM, username);
            model.addAttribute("isValidateCodeLogin", isValidateCodeLogin(username, true, false));
            return "module/sys/sysLogin";
        }