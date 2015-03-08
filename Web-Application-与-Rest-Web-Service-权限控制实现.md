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

为Shiro配置多Realms以分别WebApplication与WebService的区别

并且为他们分别配置拦截器拦截不同地址

设置一种token只使用一个realm策略，避免在多Realm中依次匹配Realm的问题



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

    <!-- 安全认证过滤器 -->
    <bean id="shiroFilter" class="org.apache.shiro.spring.web.ShiroFilterFactoryBean">
        <!-- Shiro的核心安全接口,这个属性是必须的 -->
        <property name="securityManager" ref="securityManager" />
        <!-- 要求登录时的链接，默认会自动寻找Web工程根目录下的"/login.jsp"页面 -->
        <property name="loginUrl" value="${adminPath}/login" />
        <!-- 登录成功后要跳转的连接-->
        <property name="successUrl" value="${adminPath}" />
        <property name="filters">
            <map>
                <!-- Web Application 过滤器 -->
                <entry key="authc" value-ref="formAuthenticationFilter"/>
                <!-- Web Service 过滤器 -->
                <entry key="statelessAuthc" value-ref="statelessAuthcFilter"/>
            </map>
        </property>
        <!-- Shiro连接约束配置,即过滤链的定义 -->   
        <!-- 下面value值的第一个'/'代表的路径是相对于HttpServletRequest.getContextPath()的值来的 -->  
    	<!-- anon：它对应的过滤器里面是空的,什么都没做,这里.do和.jsp后面的*表示参数,比方说login.jsp?main这种 -->  
    	<!-- authc：该过滤器下的页面必须验证后才能访问,它是Shiro内置的一个拦截器org.apache.shiro.web.filter.authc.FormAuthenticationFilter -->
        <!-- statelessAuthc:无状态过滤器 -->
        <property name="filterChainDefinitions">
            <value>
                /static/** = anon
                /userfiles/** = anon
                ${adminPath}/login = authc
                ${adminPath}/logout = logout
                ${adminPath}/** = user
                /api/** = statelessAuthc
            </value>
        </property>
    </bean>


## Web Application 权限实现

Web Application 权限主要负责网站页面访问的权限管理

主要由以下几个类进行控制

FormAuthenticationFilter -表单验证（包含验证码）过滤类

UsernamePasswordToken -用户和密码（包含验证码）令牌类

CaptchaException -验证码异常处理类

SystemAuthorizingRealm -系统安全认证实现类

登录授权操作主要由 SystemAuthorizingRealm 控制

登录操作：

    protected AuthenticationInfo doGetAuthenticationInfo(AuthenticationToken authcToken) throws AuthenticationException {
        UsernamePasswordToken token = (UsernamePasswordToken) authcToken;
        if (LoginController.isValidateCodeLogin(token.getUsername(), false, false)){
            // 判断验证码
            Session session = SecurityUtils.getSubject().getSession();
            String code = (String)session.getAttribute(ValidateCodeServlet.VALIDATE_CODE);
            if (token.getCaptcha() == null || !token.getCaptcha().toUpperCase().equals(code)){
                throw new CaptchaException("验证码错误.");
            }
        }
        SystemService systemService = getSystemService();
        User user = systemService.getUserByUsername(token.getUsername());
        if (user != null) {
            byte[] salt = Encodes.decodeHex(user.getPassword().substring(0,16));
            return new SimpleAuthenticationInfo(
                // 此处判断用户密码是否合法
                new UserPrincipal(user), user.getPassword().substring(16), ByteSource.Util.bytes(salt), getName());
        } else {
            return null;
        }
    }

授权操作，进行鉴权操作时会调用此函数进行权限获取

    /**
     * 授权查询回调函数, 进行鉴权但缓存中无用户的授权信息时调用
     */
    @Override
    protected AuthorizationInfo doGetAuthorizationInfo(PrincipalCollection principals) {
        UserPrincipal principal = (UserPrincipal) getAvailablePrincipal(principals);
        //获取当前用户
        User user = getSystemService().getUserByUsername(principal.getUsername());
        if (user != null) {
            UserUtils.putCache("user", user);
            SimpleAuthorizationInfo info = new SimpleAuthorizationInfo();
            //获取用户权限列表
            List<Privilege> list = UserUtils.getPrivilegeList();
            for (Privilege privilege : list){
                if (StringUtils.isNotBlank(privilege.getPermission())){
                    // 添加基于Permission的权限信息
                    for (String permission : StringUtils.split(privilege.getPermission(),",")){
                        info.addStringPermission(permission);
                    }
                }
            }
            return info;
        } else {
            return null;
        }
    }

鉴权操作

有多种鉴权方式

1、Controller内部判断权限

    SecurityUtils.getSubject().isPermitted("admin")

2、注解方式判断权限

    @RequiresRoles("admin")

3、TAG方式（JSP内）

    <shiro:hasRole name="admin">  
    <!— 有权限 —>  
    </shiro:hasRole>

## Rest Web Service 权限实现

Rest Web Service 权限主要负责API的权限管理

主要由以下几个类进行控制

StatelessDefaultSubjectFactory -无状态Subject实现类(没用，已删除)

StatelessToken -无状态token令牌类

StatelessAuthcFilter -无状态验证过滤类

StatelessRealm -无状态认证实现类

HmacSHA256Utils -无状态加密工具类

### StatelessDefaultSubjectFactory ：

主要负责Subject的创建

### StatelessToken ：

无状态令牌内容包含：

username -用户名

params -请求参数

clientDigest -加密后token

### StatelessAuthcFilter ：

无状态验证过滤

    public class StatelessAuthcFilter extends AccessControlFilter {
        private static final Logger logger = Logger.getLogger(StatelessAuthcFilter.class);
        protected boolean isAccessAllowed(ServletRequest request, ServletResponse response, Object mappedValue) throws Exception {  
            return false;  
        }
        protected boolean onAccessDenied(ServletRequest request, ServletResponse response) throws Exception {  
            //1、客户端生成的消息摘要  
            String clientDigest = request.getParameter("digest");  
            //2、客户端传入的用户身份  
            String username = request.getParameter("username");  
            //3、客户端请求的参数列表  
            Map<String, String[]> params = new HashMap<String, String[]>(request.getParameterMap());  
            params.remove("digest");  
            //4、生成无状态Token  
            
            StatelessToken token = new StatelessToken(username, params, clientDigest);  
            logger.debug("before login");
            try {  
                //5、委托给Realm进行登录 
                Subject subject = getSubject(request, response);
                subject.login(token);
                // 下面进行不同错误的处理
            } catch ( UnknownAccountException uae ) { 
                onLoginFail(response,"No Account");
                return false;
            } catch ( IncorrectCredentialsException ice ) { 
            onLoginFail(response,"Key incorrect");
            return false;
            } catch (LockedAccountException lae ) { 
                onLoginFail(response,"Account Locked");
                return false;
            } catch (ExcessiveAttemptsException eae ) { 
                onLoginFail(response,"Excessive Attempts");
                return false;
            }catch (AuthenticationException e) {
                onLoginFail(response,"Authentication Error");
                return false;
            }catch (Exception e) {  
    //                e.printStackTrace();  
                onLoginFail(response,"Login Error"); //6、登录失败  
                return false;  
            }  
            return true;  
        }
        //登录失败时默认返回401状态码 ，返回错误json 
        private void onLoginFail(ServletResponse response,String errorString) throws IOException {  
            HttpServletResponse httpResponse = (HttpServletResponse) response;  
            httpResponse.setStatus(HttpServletResponse.SC_UNAUTHORIZED);  
            JSONObject errorJsonObject = new JSONObject();
            errorJsonObject.put("errno", HttpServletResponse.SC_UNAUTHORIZED+"");
            errorJsonObject.put("error", errorString);
            httpResponse.getWriter().write(errorJsonObject.toJSONString());  
        }
    }

### StatelessRealm ：

Web Service 登录授权操作主要由 StatelessRealm 控制

登录操作：

    /**
     * 认证回调函数, 登录时调用
     */
    @Override
    protected AuthenticationInfo doGetAuthenticationInfo(AuthenticationToken token) throws AuthenticationException {
        StatelessToken statelessToken = (StatelessToken) token;
        String username = statelessToken.getUsername();
        logger.debug(username);
        String key = getKey(username);//根据用户名获取密钥（和客户端的一样）
        //在服务器端生成客户端参数消息摘要
        String serverDigest = HmacSHA256Utils.digest(key, statelessToken.getParams());
        logger.debug(serverDigest);
        //然后进行客户端消息摘要和服务器端消息摘要的匹配
        SimpleAuthenticationInfo info = new SimpleAuthenticationInfo(
                username,
                serverDigest,
                getName());
        return info;
    }

授权、鉴权操作与 Web Application 雷同，不再赘述

## Web Application 与 Web Service 403 错误的分别处理

错误的分别处理类：CustomSimpleMappingExceptionResolver

采用了检查请求HTTP头中的Accept信息的方式，若请求application/json则认为是无状态请求

    @Override
    protected ModelAndView doResolveException(HttpServletRequest request,
            HttpServletResponse response,
            Object handler,
            Exception ex) {

        // Expose ModelAndView for chosen error view.
        String viewName = determineViewName(ex, request);
        if (viewName != null) {//JSP格式返回
            if(!(request.getHeader("accept").indexOf("application/json")>-1)){//如果不是异步请求
                // Apply HTTP status code for error views, if specified.
                // Only apply it if we're processing a top-level request.
                Integer statusCode = Integer.parseInt(viewName.split("/")[1]);
                if (statusCode != null) {
                    applyStatusCodeIfPossible(request, response, statusCode);
                    return getModelAndView(viewName, ex, request);
                }
            }else{//JSON格式返回
                JSONObject errorJson = new JSONObject();
                if(ex.getClass().equals(UnauthorizedException.class)){
                    errorJson.put("error", "Unauthorized");
                    errorJson.put("errno", HttpStatus.UNAUTHORIZED);
                }
                
                try {
                    response.setContentType("application/json");
                    response.getWriter().write(errorJson.toJSONString());
                } catch (IOException e) {
                    e.printStackTrace();
                }
                return new ModelAndView();
            }
            return null;
        }
        else {
            return null;
        }
    }

在Spring中的配置：

    <bean class="com.sjtu.icare.common.web.CustomSimpleMappingExceptionResolver">        
        <property name="exceptionMappings">  
            <props>  
                <prop key="org.apache.shiro.authz.UnauthorizedException">error/403</prop>
            </props>  
        </property>  
    </bean>

## 解决不同 realm 的不同登录方式的问题

Web Application 需要用 session 进行状态保持

Web Service 是无状态应用，不能保存session

所以需要分别这两种访问形式进行登录操作

用MultiSessionStorageEvaluator implements SessionStorageEvaluator 进行 session 是否存储的设置

采用了检查请求HTTP头中的Accept信息的方式，若请求application/json则认为是无状态请求

    public class MultiSessionStorageEvaluator implements SessionStorageEvaluator{
        private static final Logger logger = Logger.getLogger(MultiSessionStorageEvaluator.class);
        public boolean isSessionStorageEnabled(Subject subject) {
    
              boolean enabled = false;
    
              if(WebUtils.isWeb(subject)) {
    
                HttpServletRequest request = WebUtils.getHttpRequest(subject);
                if (request.getHeader("accept").indexOf("application/json")<0) {
                    enabled = true;
                }
                else {
                    enabled = false;
                }
                //set 'enabled' based on the current request.
    
              } else {
    
                //not a web request - maybe a RMI or daemon invocation?
    
                //set 'enabled' another way …
                
                  return enabled;
              }
              return enabled;
        }
    }

## 解决多Realm鉴权冲突问题

由于shiro在鉴权过程中采用遍历Realms方式，所以需要判断该principal是否属于该realm

采用重写鉴权函数isPermitted实现：

    /**
     * {@inheritDoc}
     * 重写函数，如果不是web app登录，则用无状态授权
     */
    @Override
    public boolean isPermitted(PrincipalCollection principals, String permission) {
        if (principals.fromRealm(getName()).isEmpty()) {
        	logger.debug("not web app auth");
            return false;
        }
        else {
            return super.isPermitted(principals, permission);
        }
    }