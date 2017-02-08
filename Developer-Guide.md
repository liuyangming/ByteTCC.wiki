
#### 一、整体设计
###### 1.1、模块依赖关系
[[resources/modules.png]]    
说明：    
1. ByteTCC包含ByteJTA事务管理器、ByteTCC事务管理器两个模块，其中：ByteJTA事务管理器用于管理普通事务；ByteTCC事务管理器用于管理TCC全局事务；    
2. ByteJTA & ByteTCC都包含TransactionManager、TransactionCoordinator/CompensableCoordinator、TransactionRecover、TransactionLogger/CompensableLogger等部件；    
3. TransactionManager：事务管理器，接收并处理bean容器的begin、commit、rollback等事务处理请求；    
4. TransactionCoordinator/CompensableCoordinator：事务管理器向外暴露的远程接口，接收并处理其他节点的事务管理器的commit、rollback等事务处理请求；    
5. TransactionRecover: 事务恢复部件；    
6. TransactionLogger/CompensableLogger：事务日志部件；    

###### 1.2、ByteTCC执行原理
[[resources/communication.png]]    
> 注意：图中的ConfirmX、ServiceY、ConfirmY均与ServiceX一样，由两部分组成：proxy为bean容器为service提供的封装类; BeanX为service的实际实现类。    

说明（以confirm为例，cancel的执行原理与confirm相似）：    


#### 二、本地事务管理
// TODO 待补充    

#### 三、全局事务管理
// TODO 待补充    

#### 四、集群支持
// TODO 待补充    

#### 五、扩展点
###### 5.1. CompensableLogger扩展
// TODO 待补充    

###### 5.2. TransactionInterceptor扩展
// TODO 待补充    

###### 5.3. TransactionRepository扩展
// TODO 待补充    

###### 5.4. ArchiveDeserializer扩展
// TODO 待补充    

###### 5.5. XAResourceDeserializer扩展
// TODO 待补充    

###### 5.6. TransactionRecovery扩展
// TODO 待补充    

