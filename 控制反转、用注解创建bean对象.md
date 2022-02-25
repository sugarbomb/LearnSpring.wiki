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

## 通过使用**注解**进行bean对象的声明  
修改applicationContext.xml，什么都去掉，只新增：
`` <context:component-scan base-package="com.how2java.pojo"/> ``
```{<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
...
    <context:component-scan base-package="com.how2java.pojo"/>
     其作用是告诉Spring，bean都放在com.how2java.pojo这个包下
</beans>
}
```
### 为Product类加上@Component注解，即表明此类是bean
``` @Component("p")```  
```public class Product {```