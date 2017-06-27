### **注意**：本文档仅介绍和Spring Cloud集成相关内容，如需使用dubbo，请参考0.3.x版本的[用户指南](https://github.com/liuyangming/ByteTCC/wiki/User-Guide)。

## 一、使用约束
1. 仅支持使用@Transactional来配置事务，而不能通过xml来配置事务；
1. JDK版本：7.0及以上版本；
1. 用@Compensable注解的TCC型服务Controller必须实现一个业务接口（业务系统自行指定，但需要与Compensable.interfaceClass一致）；
1. 业务系统不可使用随机端口（本约束与采用的负载均衡分发粒度相关，**当使用ByteTCC按请求粒度负载均衡时可忽略该约束**）；

## 二、配置ByteTCC
#### 2.1、引入ByteTCC配置
    
```java
@ImportResource({ "classpath:bytetcc-supports-springcloud.xml" })
```
#### 2.2、配置扫描的应用包名
```java
@SpringBootApplication(scanBasePackages = "com.yourcompany.service...")
```

#### 2.3、配置数据源

```java
	@Bean(name = "dataSource")
	public DataSource getDataSource() {
		LocalXADataSource dataSource = new LocalXADataSource();
		dataSource.setDataSource(this.invokeGetDataSource());
		return dataSource;
	}

	public DataSource invokeGetDataSource() {
	    // ......
	}
```
> 注意：补偿型service中应该使用org.bytesoft.bytejta.supports.jdbc.LocalXADataSource封装过的数据源（如本例中的'dataSource'）。    

## 三、可补偿型业务服务开发
TCC型服务可以有两种配置方式：简化配置、一般配置，业务开发者可视情况选择任意一种。

#### 3.1、简化配置
```java
@Service("accountService")
@Compensable(interfaceClass = IAccountService.class, simplified = true)
public class AccountServiceImpl implements IAccountService {

	@Transactional
	public void increaseAmount(String accountId, double amount) throws ServiceException {
	    // TODO ...
	}

	@Transactional
	public void confirmIncreaseAmount(String accountId, double amount) throws ServiceException {
	    // TODO ...
	}

	@Transactional
	public void cancelIncreaseAmount(String accountId, double amount) throws ServiceException {
	    // TODO ...
	}
}
```
> **简化配置仅适合一个接口只提供一个方法的服务场景**，当一个接口有多个方法时，必须使用一般配置。    

#### 3.2、一般配置
###### 3.2.1、可补偿型service定义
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

###### 3.2.2、confirm实现类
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


###### 3.2.3、cancel实现类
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

### 本文档仅介绍0.4.x版本的新增特性，若您想更多了解ByteTCC，请参考0.3.x版本的[用户指南](https://github.com/liuyangming/ByteTCC/wiki/User-Guide)。