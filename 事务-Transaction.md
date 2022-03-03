## 事务概念
事务原本是数据库中的概念，指系列的sql序列执行。多个sql序列操作需作为一个**整体**执行，要么都成功，要么都失败，ALLorNoting。  
在Spring中需要监控动作是否顺利执行，且需要调用数据库的方法（如有dao使用）常可考虑使用事务，一般放在业务层（service）的公共方法上。
## 事务管理   
常用接口
###   事务管理器接口 PlatformTransactionManager  
其主要用于完成事务的提交、回滚，及获取事务的状态 
* JDBC/MyBatis/Hibernate的实现类:  
1. `DataSourceTransactionManager`类  (JDBC 或 MyBatis)   
2. `HibernateTransactionManager`类  (Hibernate)  

![image](https://user-images.githubusercontent.com/60007266/156370304-9b391b1d-b9ab-483f-9c51-486b27682660.png)  

* Spring 的回滚方式  
1. 发生运行时异常和 error 时 回滚，  
2. 发生受查(编译)异常时 提交  

**---Sping事务管理器的底层是AOP，通过环绕通知判断提交或回滚**

###  事务定义接口 TransactionDefinition   
定义了事务描述相关的三类常量：事务隔离级别、事务传播行为、事务默认超时时限，及对它们的操作
* ISOLATION_（隔离）  
并发访问数据库时，保证用户的每一次**操作都是可靠**的，事务不能被其他事务干扰。因为事务隔离级别越高，在并发下会产生的问题就越少，但同时付出的性能消耗也将越大，因此很多时候必须在并发性和性能之间做一个权衡。
1. DEFAULT ： 采 用 DB 默 认 的 事 务 隔 离 级 别 。 MySql 的默认为
REPEATABLE_READ； Oracle 默认为 READ_COMMITTED。
2. READ_UNCOMMITTED：读未提交。未解决任何并发问题。
3. READ_COMMITTED：读已提交。解决脏读，存在不可重复读与幻读。
4. REPEATABLE_READ：可重复读。解决脏读、不可重复读，存在幻读
5. SERIALIZABLE：串行化。不存在并发问题。
> 1、脏读
所谓脏读，就是指事务A读到了事务B还没有提交的数据，比如银行取钱，事务A开启事务，此时切换到事务B，事务B开启事务-->取走100元，此时切换回事务A，事务A读取的肯定是数据库里面的原始数据，因为事务B取走了100块钱，并没有提交，数据库里面的账务余额肯定还是原始余额，这就是脏读。

> 2、不可重复读
所谓不可重复读，就是指在一个事务里面读取了两次某个数据，读出来的数据不一致。还是以银行取钱为例，事务A开启事务-->查出银行卡余额为1000元，此时切换到事务B事务B开启事务-->事务B取走100元-->提交，数据库里面余额变为900元，此时切换回事务A，事务A再查一次查出账户余额为900元，这样对事务A而言，在同一个事务内两次读取账户余额数据不一致，这就是不可重复读。

> 3、幻读
所谓幻读，就是指在一个事务里面的操作中发现了未被操作的数据。比如学生信息，事务A开启事务-->修改所有学生当天签到状况为false，此时切换到事务B，事务B开启事务-->事务B插入了一条学生数据，此时切换回事务A，事务A提交的时候发现了一条自己没有修改过的数据，这就是幻读，就好像发生了幻觉一样。幻读出现的前提是并发的事务中有事务发生了插入、删除操作。

* PROPAGATION_(事务传播行为)   
当事务**方法B**被另一个事务方法A调用时，必须指定被调用的事务方法B是加入A的事务过程还是自己的事务  
![image](https://user-images.githubusercontent.com/60007266/156382986-30df0a31-51c8-410b-9708-181222468e6d.png)


1. PROPAGATION_**REQUIRED**:   
**方法B**必须在事务内执行。若当前存在A事务，则方法就加入到A事务中；
若当前没有事务，则创建一个新事务B包含方法B。这种传播行为是最常见的选择，也是
Spring 默认的事务传播行为。
2. PROPAGATION_**SUPPORTS**:  
指定的方法支持当前事务，但若当前没有事务，也可以以非事务方式执行  
3. PROPAGATION_**REQUIRES_NEW**:  
总是新建一个事务，若当前存在事务，就将当前事务挂起，直到新事务执 
4. PROPAGATION_MANDATORY 
5. PROPAGATION_NESTED
6. PROPAGATION_NEVER
7. PROPAGATION_NOT_SUPPORTED
行完毕  
* 默认事务超时时限  
常量 TIMEOUT_DEFAULT 定义了事务超时时限，超则回滚。
注意，事务的超时时限起作用的条件比较多，且超时的时间计算点较复杂。所以，该值一般就使用默认值即可。
## Spring事务两种实现方式
- @Transactional （Spring自带,适合中小型的项目，使用方便效率搞）
1. 声明事务管理器
2. 开启注解驱动
3. 业务层 **public** 方法加入事务属性
> @Transactional 的所有可选属性如下所示：
*  propagation：用于设置事务传播属性。该属性类型为 Propagation 枚举，
默认值为 Propagation.REQUIRED。
*  isolation：用于设置事务的隔离级别。该属性类型为 Isolation 枚举，默认
值为 Isolation.DEFAULT。
*  readOnly：用于设置该方法对数据库的操作是否是只读的。该属性为
boolean，默认值为 false。
*  timeout：用于设置本操作与数据库连接的超时时限。单位为秒，类型为 int，
默认值为-1，即没有时限。
*  rollbackFor：指定需要回滚的异常类。类型为 Class[]，默认值为空数组。
当然，若只有一个异常类时，可以不使用数组。
*  rollbackForClassName：指定需要回滚的异常类类名。类型为 String[]，默
认值为空数组。当然，若只有一个异常类时，可以不使用数组。
*  noRollbackFor：指定不需要回滚的异常类。类型为 Class[]，默认值为空数
组。当然，若只有一个异常类时，可以不使用数组。
*  noRollbackForClassName：指定不需要回滚的异常类类名。类型为 String[]，
默认值为空数组。当然，若只有一个异常类时，可以不使用数组  
![image](https://user-images.githubusercontent.com/60007266/156587856-5bf3aa45-9a5c-46f7-904b-c460bd02afd1.png)

- 使用Aspectj的AOP匹配事务名称添加切入点的声明式事务 （事务和代码分离，适合大型项目）
1. aspectj 的依赖 
2. 在容器中添加事务管理器（使用 XML 配置添加事务及其属性）
3. 指定要给哪些方法式织入事务
4. AOP配置 指定将配置好的事务通知，织入给谁。