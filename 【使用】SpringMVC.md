祭出官网-[17. Web MVC framework](http://docs.spring.io/spring/docs/current/spring-framework-reference/html/mvc.html)

关于框架的使用

请看第一个简单demo，仅仅为了显示如何使用Controller，不涉及业务层和数据访问。

####Controller
在controller里使用@RequestMapping注解。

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

-注解：可以选择在类名或方法名上注解，类名上的路径注解是公共的。

-return值：返回的String，代表jsp的文件路径，在/webapp/WEB-INF/views下

####如何取得Spring管理的bean
使用SpringContextHolder，封装的代码参见/common/utils/SpringContextHolder.java

如何使用可以参考/modules/sys/utils/UserUtils.java

####
