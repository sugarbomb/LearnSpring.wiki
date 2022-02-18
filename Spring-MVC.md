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

## 使用注解