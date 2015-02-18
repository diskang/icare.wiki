[Mybatis文档](http://mybatis.github.io/mybatis-3/zh/index.html)

[MyBatis-Spring相关文档](http://mybatis.github.io/spring/zh/index.html)

1. 先当然要在pom.xml里加入想对应的包了
2. mybatis.config 好像不要也可以的，反正先留着
3. spring-context-mybatis.xml 这个比较重要

    <!-- MyBatis begin -->
    <bean id="sqlSessionFactory" class="org.mybatis.spring.SqlSessionFactoryBean">
        <property name="dataSource" ref="dataSource"/>
        <property name="typeAliasesPackage" value="com.sjtu.icare"/>
        <property name="mapperLocations" value="classpath:/mappings/${jdbc.type}/**/*.xml"/>
        <property name="configLocation" value="classpath:/mybatis-config.xml"></property>
    </bean>

指定了配置文件路径，数据库sql文件路径

    <!-- 扫描basePackage下所有以@MyBatisDao注解的接口-->
    <bean class="org.mybatis.spring.mapper.MapperScannerConfigurer">
        <property name="sqlSessionFactoryBeanName" value="sqlSessionFactory" />
        <property name="basePackage" value="com.sjtu.icare"/>
        <property name="annotationClass" value="com.sjtu.icare.common.persistence.annotation.MyBatisDao"/>
    </bean>

扫描com.sjtu.icare包下所有指定了@MyBatisDao的接口类（在/modules/persistence 文件夹下）
如果不指定annotationClass，也可以正常运行的，可能扫描会慢点而已。

##数据库使用简单举例

####建一张养老院表

    CREATE TABLE T_GERO
    (
        id int NOT NULL AUTO_INCREMENT COMMENT '编号',
        name varchar(50) NOT NULL COMMENT '养老院名称',
        cancel_date datetime,
        PRIMARY KEY (id)
    ) COMMENT = '机构表';

####创建数据模型

modules/sys/entity/Gero.java

    private int id;
    private String name;
    private String cancelDate;

写各自的getter和setter函数

####创建持久层接口
modules/sys/persistence/GeroMapper.java

    @MyBatisDao
    public interface GeroMapper {

        List<Gero> getGerosByName(String name);

        Gero getGero(int id);
  
        void insertGero(Gero gero);
    }

####持久层类实现（sql语句）
resources/mappings/mysql/sys/GeroMapper.xml
    <select id="getGero" resultType="Gero" parameterType="int">
        SELECT
            id,
            name,
            cancel_date      
        FROM T_GERO
        WHERE T_GERO.id = #{value}
    </select>

    <select id="getGerosByName" resultType="Gero" parameterType="String">
        SELECT
            id,
            name,
            cancel_date      
        FROM T_GERO
        WHERE T_GERO.name = #{value}
            AND T_GERO.cancel_date is null
    </select>

    <insert id="insertGero" parameterType="Gero">
        insert into T_GERO(name, cancel_date)
        values(#{name}, #{cancelDate})
    </insert>

####业务层service
modules/sys/service/GeroService.java

这里的逻辑比较简单，调用一下就可以了

    @Service
    public class GeroService{
        @Autowired
        private GeroMapper geroMapper;

        public Gero getGero(int id){
            return geroMapper.getGero(id);
        }
        
        public List<Gero> getGerosByName(String name){
            return geroMapper.getGerosByName(name);
        }
        
        public void insertGero(Gero gero){
            geroMapper.insertGero(gero);
        }
    }

@Service注解是spring扫描用来自动注入的

@Autowired 代替了setter和getter方法

####web层
modules/sys/web/GeroController.java

其实没啥好说的了，自己看

    @Controller
    @RequestMapping("/test/gero")
    public class GeroController extends BaseController{
        @Autowired
        private GeroService geroService;

        @RequestMapping(method = RequestMethod.POST)
        public String insertGero( Gero gero, BindingResult result, Model model){
            if (beanValidator(model, gero)){
                geroService.insertGero(gero);
                model.addAttribute("id",gero.getId());
                model.addAttribute("name",gero.getName());
                return "test/demoGero";
            }
            else {
                return "error/500";
            }
        }

        @RequestMapping(value="/{id}",method = RequestMethod.GET)
        public String getGero(@PathVariable int id, Model model){
            Gero gero= geroService.getGero(id);
            model.addAttribute("id",gero.getId());
            model.addAttribute("name",gero.getName());
            return "test/demoGero";    
        }
    }

运行工程，

先post到localhost:8181/resthouse/test/gero， post内容为{name:XXXX}

然后在浏览器里输入localhost:8181/resthouse/test/gero/1

就可以看到页面信息了