# Hello MVC   
## MVC
- 模型  
> 封装**数据**和**业务**逻辑。代码，对象，存取数据库 
- 视图  
> 负责应用的**展示**。jsp文件  
- 控制器  
> 接收用户输入  
改变模型  
调整视图  

几乎所有的web框架都是MVC模型实现的
## 使用配置的方式进行跳转
1. 用户访问 /index ，识别url  
2. 配置web.xml文件 
 配置org.springframework.web.servlet.**DispatcherServlet**，相当于一个入口，所有的访问都会提交到一个Servlet，比如叫他"springmvc" 
```{
    <servlet>
       ——> <servlet-name>springmvc</servlet-name>
        <servlet-class>
         ——>     org.springframework.web.servlet.DispatcherServlet
        </servlet-class>
        <load-on-startup>1</load-on-startup>
    </servlet>

    <servlet-mapping>
        ——>  <servlet-name>springmvc</servlet-name>  
       ——>   <url-pattern>/</url-pattern> "/"对任意路径的访问
    </servlet-mapping>
}
```

3. 配置springmvc-servlet.xml，这是Spring MVC的 映射配置文件，根据配置文件springmvc-servlet.xml ，访问路径/index
会进入IndexController类 即业务逻辑类        
```{}
<beans>
    <bean id="simpleUrlHandlerMapping"
        class="org.springframework.web.servlet.handler.SimpleUrlHandlerMapping">
        <property name="mappings">
            <props>
        ——>        <prop key="/index">indexController</prop>
            </props>
        </property>
    </bean>
    ——>  <bean id="indexController" class="controller.IndexController"></bean>
</beans>
}
```
4. 用户访问 /index 首先提交到名为springmvc的Servlet，在springmvc-servlet配置中，判断 /indexIndex的处理类为IndexController
5. 中指定跳转到页面index.jsp，并传递`$(message)`数据,应该将jsp文件放在WEB-INF目录下，使他不被浏览器直接访问，或者使用过滤-serlet filter。
5. 在index.jsp中显示message信息  

# 第一个SpringMVC应用
## 描述符文件和springmvc的配置文件
### 描述符文件web.xml
> 告诉Servlet/jsp 容器我们要使用哪些servlet，对哪些url实行映射。
### SpringMVC配置文件
> 声明一些bean 比如controller类，和其映射的action。视图解析器，解析逻辑视图路径为真正的View视图对象。
## 控制器类  
- 控制器类实现controller接口，重写handleRequest方法，返回ModelAndView对象，  
ModelAndView包含视图路径（jsp文件位置）、模型名、模型（有属性信息的对象，）  
> 当该ModelAndView对象中不包含真正的视图，而是一个逻辑视图路径的时候，ViewResolver就会把该逻辑视图路径解析为真正的View视图对象，然后通过View的渲染，将最终结果返回给用户。

## 使用注解的方式进行跳转  
1. 修改IndexController类  
> - 在类前面加上@Controller  
> - 在方法handleRequest 前面加上 @RequestMapping("/index")
```
{
——> @Controller 表示该类是一个控制器
public class IndexController { 
——> @RequestMapping("/index") 对路径/index的访问会映射到该方法上
    public ModelAndView handleRequest(HttpServletRequest request, HttpServletResponse response) throws Exception {
        ModelAndView mav = new ModelAndView("index");
        mav.addObject("message", "Hello Spring MVC");
        return mav;
    }
  }
}
```
2. 从包下扫描有@Controller注解的类  
- 在配置文件中声明spring-context
`xmlns:context="http://www.springframework.org/schema/context`  
- 指定控制器类所在的基本包` <context:component-scan base-package="包名" /> `   
```
{
——> <context:component-scan base-package="controller" />
    <bean id="irViewResolver"
        class="org.springframework.web.servlet.view.InternalResourceViewResolver">
        <property name="prefix" value="/WEB-INF/page/" />
        <property name="suffix" value=".jsp" />
    </bean>

下面的映射配置都可以注释掉了
<!--     <bean id="simpleUrlHandlerMapping" -->
<!--         class="org.springframework.web.servlet.handler.SimpleUrlHandlerMapping"> -->
<!--         <property name="mappings"> -->
<!--             <props> -->
<!--                 <prop key="/index">indexController</prop> -->
<!--             </props> -->
<!--         </property> -->
<!--     </bean> -->
<!--     <bean id="indexController" class="controller.IndexController"></bean> -->
}
```

3. 使用@RequestMapping映射请求和方法  
```
{
@Controller
@RequestMapping("/kkkkk")在类上也可以加，但是好像还是要在方法上指定具体的方法处理/kkkkkk/sssss
public class a {
@RequestMapping("/xxxx")或者@RequestMapping(value="/xxxx") value是RequestMapping的默认属性，可以省略，还可以添加mothod=Request,ethod.post /.put /.get 指定接收的访问类型
public String ab(){
....
} 
``` 
> 在方法里 可以处理多种对象 如 httpseesion 流（inputstraem） 表单对象  
> 如 ` dosoming（HttpSeetion httpseesion）{} ` 
> 在可以返回多种类型的对象 如 modelandview model map callback 等

## 应用@Autowired进行依赖注入  
@Autowired注解  
是将依赖注入到SpringMVC容器最简单的方法，为了能被作为依赖注入，类必须为commponent类型  
## 请求参数&路径变量 
### 传值给服务器 
- 请求参数  
> 请求参数和路径变量都可以发送信息给服务器，   
请求参数的使用 @RequestParam     
**请求端url** /adada ? name="abc"  
**接收端** `public void dosomg（@RequestParam String a）{}  在方法形参上`使用@RequestParam注解标注变量  
- 路径变量 @RequestMapping @PathVariable  
> **请求端url** /abc 直接写上值即可  
**接收端** @RequestMapping("/kkkkk/{name}") 在方法上定义了一个名为name的路径变量    
> `public void dosomg（@PathVariable String name）{} 在参数上的变量要**同名**    
当方法被调用时 SpringMVC会将url上的值复制到路径变量上,非字符串的变量类型SpringMVC也会尽可能的自动转换·