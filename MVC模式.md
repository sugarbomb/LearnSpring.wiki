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

