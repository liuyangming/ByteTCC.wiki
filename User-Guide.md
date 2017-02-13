#### 一、使用约束
1. 仅支持使用@Transactional来配置事务，而不能通过xml来配置事务；
1. 针对一个特定的可补偿型服务接口，业务系统提供的Try、Confirm、Cancel三个实现类，其Try实现类必须定义@Compensable注解，而Confirm、Cancel实现类则不能定义Compensable注解；
1. 可补偿型服务的Try/Confirm/Cancel实现类的方法必须定义Transactional注解，且propagation必须是Required, RequiresNew, Mandatory中的一种（即业务代码必须参与事务，从0.3.0开始强制要求）；
1. 必须且仅可指定一个\<dubbo:application name="..." />元素，其name不能为空，且必须唯一；
1. 必须且仅可指定一个\<dubbo:protocol port="..." />元素，其port不能为空，也不能为-1；
1. 定义dubbo服务提供者时（\<dubbo:service />）：a、filter必须为compensable；b、loadbalance必须为compensable；c
、cluster必须为failfast；d、retries必须为0；e、group必须为org.bytesoft.bytetcc；
1. 定义dubbo服务消费者时（\<dubbo:reference />）：a、filter必须为compensable；b、loadbalance必须为compensable；c
、cluster必须为failfast；d、retries必须为0；e、group必须为org.bytesoft.bytetcc；
1. 在每个参与tcc事务的数据库中创建bytejta表（ddl见bytetcc-supports.jar/bytetcc.sql）；
1. JDK版本：7.0及以上版本；

#### 二、业务系统配置
###### 2.1、引入ByteTCC配置
    
```xml
<import resource="classpath:bytetcc.xml" />
```
    
###### 2.2、配置扫描的应用包名
```xml
<context:component-scan base-package="com.yourcompany.service..." />
```
###### 2.3、配置数据源
```xml
<bean id="doNotUseThisDataSourceDirectly" class="org.apache.commons.dbcp.BasicDataSource">
    <!-- ...... -->
</bean>

<bean id="dataSource" 
      class="org.bytesoft.bytejta.supports.jdbc.LocalXADataSource">
    <property name="dataSource" ref="doNotUseThisDataSourceDirectly" />
</bean>
```
> 注意：补偿型service中应该使用org.bytesoft.bytejta.supports.jdbc.LocalXADataSource封装过的数据源（如本例中的'dataSource'，而不是'doNotUseThisDataSourceDirectly'）。    

#### 三、可补偿型业务服务开发
###### 3.1、可补偿型service定义
```java
@Service("accountService")
@Compensable(
  interfaceClass = IAccountService.class 
, confirmableKey = "accountServiceConfirm"
, cancellableKey = "accountServiceCancel"
)
public class AccountServiceImpl implements IAccountService {

	@Transactional
	public void increaseAmount(String accountId, double amount) 
               throws ServiceException {
	    // TODO ...
	}

	@Transactional
	public void decreaseAmount(String accountId, double amount) 
               throws ServiceException {
	    // TODO ...
	}

}
```
通过@Compensable注解定义的service为可补偿型service。@Compensable注解需要定义三个参数：    
1）interfaceClass，必需。该值用于指定confirm/cancel针对的业务接口，该接口同时被用于校验confirm/confirm实现类。confirm/cancel实现类如果没有实现该业务接口则会被认为无效；    
2）confirmableKey，可选。该值用于指定confirm实现类在容器中的beanId，若没有confirm逻辑则不必指定；    
3）cancellableKey，可选。该值用于指定cancel实现类在容器中的beanId，若没有cancel逻辑则不必指定；注意：若try阶段执行了写操作则必须有相应的取消逻辑；    

###### 3.2、confirm实现类
```java
@Service("accountServiceConfirm")
public class AccountServiceConfirm implements IAccountService {
	static final Logger logger = LoggerFactory.getLogger(AccountServiceConfirm.class);

	@Transactional
	public void increaseAmount(String accountId, double amount) 
               throws ServiceException {
	    // TODO ...
	    logger.info("done increase: acct= {}, amount= {}", accountId, amount);
	}

	@Transactional
	public void decreaseAmount(String accountId, double amount) 
               throws ServiceException {
	    // TODO ...
	    logger.info("done decrease: acct= {}, amount= {}", accountId, amount);
	}

}
```
> 注意：    
> 1）全局事务决定提交时，可补偿型service的confirm逻辑总是会被执行；    
> 2）全局事务决定提交时，可能会存在某个分支事务try操作没有执行成功的情况，此时该分支的confirm逻辑仍然会被调用。存在该情况的原因是：分支事务执行出错并抛出异常（如ServiceException），其业务逻辑通过Transactional定义了该异常应该回滚事务（或容器通过判断其异常类型最终决定回滚），因而导致分支的try阶段操作没有生效；然而发起方捕捉到了分支抛出的异常，此时如果发起方可以处理分支执行出错的逻辑，则不再向外抛出异常；最终发起方的容器认为执行成功，并决定提交全局事务，因此就会通知分支事务管理器提交分支事务，而分支事务会回调分支事务中涉及的所有service的confirm逻辑。    
> 3）confirm逻辑被回调时，若不确定try阶段事务是否成功执行，则可以通过CompensableContext.isCurrentCompensableServiceTried()来确定。    
> 4）confirm阶段仅负责本service的confirm逻辑，而不应该再执行远程调用。如果try阶段调用过远程服务，则事务上下文已传播至远程节点，全局事务提交时，将由其所在节点的事务管理器负责执行confirm逻辑。

###### 3.3、cancel实现类
```java
@Service("accountServiceCancel")
public class AccountServiceCancel implements IAccountService {
	static final Logger logger = LoggerFactory.getLogger(AccountServiceCancel.class);

	@Transactional
	public void increaseAmount(String accountId, double amount) 
               throws ServiceException {
	    // TODO ...
	}

	@Transactional
	public void decreaseAmount(String accountId, double amount) 
               throws ServiceException {
	    // TODO ...
	}
}
```
> 注意：    
> 1） 全局事务决定回滚时，分支事务中可补偿型service的cancel逻辑总是会被执行；    
> 2） 全局事务决定回滚时，主事务中可补偿型service的cancel逻辑并不一定会被执行；原因是：主事务控制着全局事务的最终完成方向，当其最终决定回滚全局事务时，有机会通过将自己本地Try阶段的事务直接rollback来完成撤销try阶段操作，而不必通过cancel逻辑来实现。    
> 3） cancel阶段仅负责本service的cancel逻辑，而不应该再执行远程调用。如果try阶段调用过远程服务，则事务上下文已传播至远程节点，全局事务回滚时，将由其所在节点的事务管理器负责执行cancel逻辑。

###### 3.4、CompensableContextAware & CompensableContext    
尽管Confirm/Cancel阶段的执行会使用和Try阶段一样的参数，有时候将try阶段的计算结果直接传递给confirm/cancel阶段使用还是有必要的。例如，处于性能的考虑不想在confirm/cancel阶段再次计算数据的状态，又或者confirm/cancel阶段无法计算出try阶段执行时的历史状态时，可以考虑将临时结果放置在CompensableContext变量中供confirm/cancel阶段直接使用。
    
**3.4.1、 在Try阶段设置CompensableContext变量**    
```java
@Service("accountService")    
@Compensable(interfaceClass = IAccountService.class    
    , confirmableKey = "accountServiceConfirm", cancellableKey = "accountServiceCancel"
)    
public class AccountServiceImpl implements IAccountService, CompensableContextAware {    
    private CompensableContext compensableContext;    
    
    @Transactional    
    public void increaseAmount(String accountId, double amount) 
           throws ServiceException {    
        // TODO ...    
        Object value = null; // TODO    
        this.compensableContext.setVariable("resultInTryPhase", value);    
    }    
    
    public void setCompensableContext(CompensableContext aware) {    
        this.compensableContext = aware;    
    }    
}
```
> 注意：需要使用CompensableContext的service，必须实现CompensableContextAware接口。    
    
**3.4.2、 在Confirm/Cancel阶段使用CompensableContext变量**    
```java
 @Service("accountServiceConfirm")    
 public class AccountServiceConfirm implements IAccountService, CompensableContextAware {    
     static final Logger logger = LoggerFactory.getLogger(AccountServiceConfirm.class);    

     private CompensableContext compensableContext;    

     @Transactional    
     public void increaseAmount(String accountId, double amount) 
            throws ServiceException {    
         Object value = this.compensableContext.getVariable("resultInTryPhase");    
         boolean svcTried = this.compensableContext.isCurrentCompensableServiceTried();    
         // TODO ...
         logger.info("done increase: acct= {}, amount= {}", accountId, amount);    
     }    

     public void setCompensableContext(CompensableContext aware) {    
         this.compensableContext = aware;    
     }    

}    
```
> 注意：    
> 1） Confirm/Cancel阶段仅可以获取变量，而不能再新建/更新/删除变量；    
> 2） 如果confirm/cancel阶段想知道其对应的try阶段是否执行成功，可以通过CompensableContext.isCurrentCompensableServiceTried()获知。    

#### 四、可补偿型业务服务的幂等性说明
**ByteTCC不要求service的实现逻辑具有幂等性**。事实上，ByteTCC也不推荐在业务层面保障业务操作幂等性，因为在业务层面实现幂等性，其复杂度非常高。因此ByteTCC在实现时也做了这方面的考虑。ByteTCC在TCC事务提交/回滚时，虽然也可能会多次调用confirm/cancel方法，但是ByteTCC可以确保每个confirm/cancel方法仅被"执行并提交"一次。所以，在使用ByteTCC时可以仅关注业务逻辑，而不必考虑事务相关的细节。    

###### 4.1、 “仅执行并提交一次”的说明：
1）Confirm操作虽然可能被多次调用，但是其参与的LocalTransaction均由ByteTCC事务管理器控制，一旦Confirm操作所在的LocalTransaction事务被ByteTCC事务管理器成功提交，则ByteTCC事务管理器会标注该Confirm操作成功，后续将不再执行该Confirm操作。    
2）Cancel操作的控制原理同Confirm操作。需要说明的是，Cancel操作只有在Try阶段所在的LocalTransaction被成功提交的情况下才会被调用，Try阶段所在的LocalTransaction被回滚时Cancel操作不会被执行。    

#### 五、TCC（Try/Confirm/Cancel）模式
一个业务被划分为两个阶段：一个未决的操作，和随后的一个确认/取消操作，即Try/Confirm/Cancel。ByteTCC提供TCC模式支持。    
> 注意：    
> 1）TCC模式下，全局事务最终决定提交时，事务管理器需要对Try阶段的未决操作，显式地回调其相应的Confirm操作；    
> 2）TCC模式无法保障Confirm操作一定会成功，失败的原因可能是由业务逻辑错误，或者数据不正确所致；    
> 3）TCC模式相对业务补偿模式，占用了更多资源（如Try阶段/Confirm阶段都需要操作数据库）；    

#### 六、业务补偿模式
使用一个反向的业务操作，来撤销先前的业务操作，以此来保障事务一致性。ByteTCC提供业务补偿模式支持。    
> 注意：    
> 1）相对于TCC模式模式，业务补偿模式并不需要Confirm操作；    
> 2）并非所有的业务操作，都能提供出相应的反向操作；    
> 3）全局事务回滚时执行取消操作，造成当前TCC事务（无效事务）相对普通事务而言，占用了更多资源（如，Try阶段/Cancel阶段都需要操作数据库）;    

#### 七、ByteTCC对dubbo集群的支持
ByteTCC支持dubbo集群环境。当consumer端向provider端（集群环境）发起请求时，ByteTCC使用random负载均衡策略将请求随机发送到一个provider实例上。    
ByteTCC计划对负载均衡的支持粒度，可分为两种：a、按事务进行负载均衡；b、按请求进行负载均衡。    

###### 7.1、按事务进行负载均衡
在某个事务内，consumer端应用app1首次向provider端应用app2（集群环境）发起请求时，ByteTCC使用random负载均衡策略将其随机分发到一个app2实例（如inst2）；后续app1在该事务内再次向app2发起请求时，将始终落在inst2（即首次请求的处理实例）上。    

> 注意    
> 1）ByteTCC 0.3.0-alpha版本默认支持“按事务进行负载均衡”的特性。    

###### 7.2、按请求进行负载均衡
consumer端应用app1首次向provider端应用app2（集群环境）发起请求时，ByteTCC始终按random负载均衡策略将其随机分发到一个app2实例。    

> 注意    
> 1）ByteTCC 0.3.0-alpha版本暂不提供“按请求进行负载均衡”的特性，如果您希望使用该特性，请联系bytefox@126.com。    

#### 八、ByteTCC对长事务的支持
ByteTCC使用org.bytesoft.compensable.UserCompensable接口来处理长事务。    

###### 8.1、开启长事务
```java
public Xid compensableBegin() throws NotSupportedException, SystemException;
```
> 注意：该方法返回一个Xid参数，即全局事务的ID，应用程序应该设法记录该XID，以便后续恢复需要。由于全局事务是由业务代码开启，在业务代码未显式的提交/回滚全局事务之前，ByteTCC事务将不会提交/回滚该全局事务。倘若此时发起该全局事务的业务系统宕机，则需要业务系统重启后显式的对全局事务进行恢复，此时就需要使用该全局事务XID。

###### 8.2、提交长事务
```java
public void compensableCommit() throws RollbackException
    , HeuristicMixedException, HeuristicRollbackException
    , SecurityException, IllegalStateException, SystemException;
```
> 注意：    
> 1）该方法仅可在执行compensableBegin()方法后发起方系统未重启的情况下被调用；    
> 2）该方法必须在与compensableBegin()操作相同的线程中调用。    

###### 8.3、回滚长事务
```java
public void compensableRollback() 
    throws IllegalStateException, SecurityException, SystemException;
```
> 注意：    
> 1）该方法仅可在执行compensableBegin()方法后发起方系统未重启的情况下被调用；    
> 2）该方法必须在与compensableBegin()操作相同的线程中调用。    

###### 8.4、（恢复）开启长事务
```java
public void compensableRecoveryBegin(Xid xid) 
    throws NotSupportedException, SystemException;
```
> 注意：    
> 1）业务系统在调用compensableBegin()方法后，并在未调用/未成功调用compensableRollback()/compensableCommit()之前宕机时，重启后需要调用该方法，使用compensableBegin()方法返回的XID作为参数（该XID需要业务系统自行记录）；    
> 2） 业务系统重启并执行compensableRecoveryBegin后，可以在该事务中继续执行未完成的业务逻辑，ByteTCC会将宕机重启之前、之后的业务操作一并提交/回滚。    

###### 8.5、（恢复）提交长事务
```java
public void compensableRecoveryCommit() 
    throws RollbackException, HeuristicMixedException, HeuristicRollbackException
         , SecurityException, IllegalStateException, SystemException;
```
> 注意：    
> 1）该方法仅可在执行compensableRecoveryBegin()方法后被调用；    
> 2）该方法必须在与compensableRecoveryBegin()操作相同的线程中调用。    

###### 8.6、（恢复）回滚长事务
```java
public void compensableRecoveryRollback() 
    throws IllegalStateException, SecurityException, SystemException;
```
> 注意：    
> 1）该方法仅可在执行compensableRecoveryBegin()方法后被调用；    
> 2）该方法必须在与compensableRecoveryBegin()操作相同的线程中调用。    

#### 九、ByteTCC对多数据源的支持
以在同一个业务系统中的ConsumerService（访问数据源consumerDs）和ProviderService（访问数据源providerDs）两个service为例，其中ConsumerService.invoke()方法调用ProviderService.execute()方法（二者使用了不同的数据源）。

```java
public class ProviderServiceImpl implements ProviderService {
    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void execute() {
        // TODO: operation on data-source: providerDs
    }
}
```
> 注意：如果被调用的服务（ProviderService）和调用它的服务（ConsumerService）使用的是不同的数据源，则被调用的服务（ProviderService）方法的Transactional.propagation必须设置为Propagation.REQUIRES_NEW。    

```java
public class ConsumerServiceImpl implements ConsumerService {
    private ProviderService service;
    @Transactional
    public void invoke() {
        // TODO: operation on data-source: consumerDs
        service.execute();
    }
}
```
> 注意：不管是ConsumerService还是ProviderService，每个方法中都不可以操作超过一个以上的DataSource。    

由于ProviderService.execute()传播级别设置为Propagation.REQUIRES_NEW，因此ByteTCC会在Try阶段中为ConsumerService.invoke()和ProviderService.execute()这两个方法操作分别开启独立的分支事务（这两个分支事务归属于同一个TCC事务），并记录每个service和其分支事务的对应关系以及分支事务的提交/完成情况；当TCC全局事务最终决定提交/回滚时，ByteTCC再根据Try阶段各service及对应分支事务完成的情况，决定每个service是否需要确认/取消，并最终执行确认/取消操作。
