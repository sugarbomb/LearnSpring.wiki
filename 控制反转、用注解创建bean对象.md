# Spring配置文件和bean

## xml文件
### 在xml文件中添加bean
``` 
{
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
...
  
    <bean name="关键字" class="com.how2java.pojo.Category">  
-------通过关键字即可获取对象，
        <property name="属性值1" value="属性值2" />  
-------获取时即被注入了属性 
    </bean>
  
</beans>
}
```
> id 是自定义名称 唯一值 可以没有 spring会提供默认值  
class 类的全限定名称 ，Spring会通过反射机制创建对象 放入一个map对象中 map.put(id,对象)

### 包含关系的xml文件的组合使用  
> `<import resource="classpath:xx/xx.xml" />` 导入其他配置文件，  
也可以用通配符 spring-*.xml  

## 创建容器
```
{    
    ApplicationContext context = new ClassPathXmlApplicationContext(new String[] { "applicationContext.xml" });  
----指定spring配置文件，并创建容器对象，此时配置里的所有bean也一次性创建完毕 
    T c = (T) context.getBean("ciml");  
----从容器中获取指定名称的对象 getbean（" "） 
默认调用无参构造方法
    System.out.println(c.getName());
.....
}
```
> applicationContext.xml是Spring的核心配置文件，  
### 引用类型的set注入
``` 
{
    <bean name="a" class="com.aaaa">
        <property name="name">
    </bean>
    <bean name="b" class="com.bbbb">
        <property name="...>
     ---->   <property ref="a" />
    </bean>
}
```
> 也可以在a.java的属性变量前加上**@Autowired**注解来实现注入对象的行为，  
>> 除了@Autowired之外，@Resource也是常用的手段  
 `` @Resource(name="c")``  
``private Category category; ``  

```{
public class a{
    private int id;
    private String name;
    @Autowired
    private B b;

    public int getId() {
        return id;
    }
    ...
}
```
> 在方法前也可以使用@Autowired
```{    

@Autowired
    public void setB(B b) {
        this.b = b;
    }
}
```
# 注解
## @Component注解    
为类加上@Component注解，创建bean对象，交由Spring容器管理  
```{ 
@Component("p") 
public class Product { 
}
```
> - ` @Component("p") == <bean name="p" class="xx.product"> `   
 省略"p" Spring使用默认小写class小写名创建bean名 name="product"  

修改applicationContext.xml，增加组件扫描器：`` <context:component-scan base-package="com.how2java.pojo"/> ``
```{<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
...
    <context:component-scan base-package="com.how2java.pojo"/>
     其作用是告诉Spring，bean都放在com.how2java.pojo这个包下
</beans>
}
```

### 其他创建对象的注解 
@Repository  
> 创建能**访问数据库**的持久层对象，放在dao接口的实现类上，表示创建dao对象  

@Service
> 创建能实现**事务功能**的业务层对象，放在业务层接口的实现类上，表示创建业务层对象

@Controller
> 创建能实现**请求映射/返回结果**的表示层对象，放在控制器类上，表示控制器类对象

有角色说明 实现了分层 具有额外的功能 扩展了@Component  

## @Value 赋值
```{
@Value(value="张三") value可省
private String name

@Value(value="张三") value可省
private void SetName（String name）{
this.name=name
}
```
用外部属性文件中的数据进行赋值  
1. 创建properties文件 key=value形式 name=张三
2. 添加properties文件扫描器 `<context:property-placeholder lacation="classpath:/xx.properties">`
3. 在属性上加上@Value(${"key"})
```
{
@Value(${"key"})
private String name
}
```

> 好处是改动内部值很灵活

## @Autowirted 引用类型赋值  
@Autowirted
private School school  
在属性定义的上面 
> 支持byType和byName 默认是按byType类型注入  
byName方式 ` @Autowirted`  + `@Qualifier("beanName")`组合 指定某个bean赋值  
## @Resource 引用类型赋值  
同上 默认按byName类型注入，失败后按byType查找
> jdk1.8以上版本不支持 需额外添加依赖