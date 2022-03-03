# 采用传统JDBC实现操作数据  
1. 建表准备、MySQL数据库Jar包引入  
2. 建一个POJO对象的实体类，用于存放对表查询出来的数据  
3. JDBC的实现   
3.1 创建一个数据库的连接   
`connection = DriverManager.getConnection(url, user, password)`  
3.2 声明一个null的预处理的Statement  
` Connection connection = connection.prepareStatement("select * from user where id=?")`  
3.3 创建一个User类的实体对象POJO,存放在user对象中
```
User user = new User();
user.setId(user_id);
```  
* 工作量相对较大
* 对JDBC编程可能产生的异常进行捕捉处理并正确关闭资源。  

由于JDBC存在的缺陷，所以我们在实际工作中很少使用JDBC进行操作数据库的编程。于是我们就提出了对象关系映射（Object Relational Mapping）简称 ORM，或者O/RM，或者 O/R 
# ORM模型  
ORM模型就是数据库的表和简单Java对象（Plain Ordinary Java Object，简称POJO）的映射关系模型。   
ORM模型提供了统一的规则使得数据库的数据通过配置便可轻易的映射到POJO上  

# Mybatis和JDBC区别
- JDBC是Java提供的一个操作数据库的**API**；
- MyBatis是对JDBC的封装,是一个支持普通SQL查询，存储过程和高级映射的优秀持久层**框架**。
mapping。
# Mybatis和Hibernate区别
Hibernate作为较为流行的Java ORM框架，它确实编程简易，需要我们提供映射的规则，完全可以通过IDE生成。同时无需编写SQL确实开发效率优于MyBatis。而且，它也提供了缓存、日志、级联、等强大的功能，但是Hibernate的缺陷也是十分的明显的。就是在多表关联复杂的SQL时，数据系统权限限制时，根据条件变化的SQL时。存储过程等使用场景。Hibernate十分不便。而性能又难以通过SQL来优化。所以Hibernate一般只适用于场景不太复杂的、性能要求不太苛刻的时候使用。

　MyBatis 是一个灵活的、可以动态生成映射关系的框架，它几物可以替代JDBC。拥有动态列、动态表名，存储过程都支持。同时提供了简易的缓存（如(默认)一级缓存，还有二级缓存）、日志、级联。但是它的缺陷是需要你提供映射规则和SQL，所以它的开发工作量一般要比Hibernate略大一些。

## Mybatis的优点
易于上手和掌握。
1. sql写在xml里，便于统一管理和优化。
2. 解除sql与程序代码的耦合。
3. 提供映射标签，支持对象与数据库的orm字段关系映射
4. 提供对象关系映射标签，支持对象关系组建维护
5. 提供xml标签，支持编写动态sql。
## Mybatis的缺点
```
sql工作量很大，尤其是字段多、关联表多时，更是如此。
sql依赖于数据库，导致数据库移植性差。
由于xml里标签id必须唯一，导致DAO中方法不支持方法重载。
字段映射标签和对象关系映射标签仅仅是对映射关系的描述，具体实现仍然依赖于sql。（比如配置了一对多Collection标签，如果sql里没有join子表或查询子表的话，查询后返回的对象是不具备对象关系的，即Collection的对象为null）
DAO层过于简单，对象组装的工作量较大。
不支持级联更新、级联删除。
编写动态sql时,不方便调试，尤其逻辑复杂时。
提供的写动态sql的xml标签功能简单（连struts都比不上），编写动态sql仍然受限，且可读性低。
若不查询主键字段，容易造成查询出的对象有“覆盖”现象。
参数的数据类型支持不完善。（如参数为Date类型时，容易报没有get、set方法，需在参数上加@param）
多参数时，使用不方便，功能不够强大。（目前支持的方法有map、对象、注解@param以及默认采用012索引位的方式）
缓存使用不当，容易产生脏数据。
```

# Spring 配置文件全部配置

![image](https://user-images.githubusercontent.com/60007266/156574295-41a6f0db-4963-4826-a6fd-5642e0dfa3c8.png)  
1. 数据源的配置
2. 注册 SqlSessionFactoryBean
3.  定义 Mapper 扫描配置器 MapperScannerConfigurer  