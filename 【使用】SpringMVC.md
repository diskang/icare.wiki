祭出官网-[17. Web MVC framework](http://docs.spring.io/spring/docs/current/spring-framework-reference/html/mvc.html)

####Controller使用

请看第一个简单demo，仅仅为了显示如何使用Controller，不涉及业务层和数据访问。

见TestController.java
    
    @Controller
    @RequestMapping("/test")
    public class TestController {
    
        /*simple example*/
    	@RequestMapping("/jsp")
        public String jsp() {
            return "test/testJsp";
        }
	
    	/*param passing*/
	@RequestMapping("/index")
        public String index(int param) {
        	System.out.println("param:" + param);
            return "index";
        }

        /*send HTTP body instead of jsp*/
        @RequestMapping("ajax")
        @ResponseBody
        public Object ajax(HttpServletRequest request){  
            List<String> list=new ArrayList<String>();  
            list.add("电视");  
            list.add("洗衣机");  
            ...
            list.add("热水器");  
            return list;  
        }  
        @RequestMapping("/log")
        public String log(@RequestParam(defaultValue="default",required=false)String id){
            return "index";
        } 
    }


-@RequestMapping注解：可以选择在类名或方法名上注解，类名上的路径注解是公共的。

-return值：返回的String，代表jsp的文件路径，在/webapp/WEB-INF/views下，是在spring-mvc.xml中的视图文件解析中配置的。

-json返回：使用@ResponseBody, REST式的服务建议直接使用@RestController注解

-参数传入：可以注意一下，示例中几种不同的参数传入方法，也可以直接传入数据model。参考GeroController和LoginController.java

####BaseController
Controller的基类，代码路径/common/web/BaseController.java

-初始化数据绑定

-提供了模型数据验证方法

####如何取得Spring管理的bean
使用SpringContextHolder，封装的代码参见/common/utils/SpringContextHolder.java

如何使用可以参考/modules/sys/utils/UserUtils.java


