# 源码分析

网上有非常详细的apollo源码分析(http://www.iocoder.cn/categories/Apollo/). 因此,这篇分析是站在50,000 英尺的高度去简单分析下, 目的是为了能快速掌握apollo的完整流程

ctrip-apollo是主要基于SpringBoot及少量基于SpringCloud技术开发的. 因此, 如果有SpringBoot的相关知识, 代码阅读起来会轻松很多

## 整理架构
官网有个非常清晰的架构流程图:
![整体架构](attachment/img/architecture.png)

同时, 也对各个模块做了说明. 这里, 再简要补充下:
- apollo-configService: 配置服务. 为apollo-client服务的. 其关键在于:
	- 启动eureka注册中心, 并注册自身
	- 封装eureka服务发现, 便于portal或client通过http的方式来调用adminService或configService(关键代码: `com.ctrip.framework.apollo.metaservice.controller.ServiceController`,`com.ctrip.framework.apollo.metaservice.service.DiscoveryService`)

- apollo-adminService: 管理服务.为apollo-portal服务的. 其代码相对比较简单.
	- 作为client注册到eureka注册中心
	- 提供对象访问的http接口, 便于portal通过metaService来进行对象的操作

- apollo-portal: 门户界面. 通过apollo-env.properties文件获取各个环境的meta service url.再通过SLB(Soft LoadBalance)的方式获取其中一个adminService的url地址, 并进行相应的对象操作(关键代码: `com.ctrip.framework.apollo.portal.component.AdminServiceAddressLocator`,`com.ctrip.framework.apollo.portal.component.RetryableRestTemplate`). 当然, 也并不是所有对象操作均通过这种方式, 其本身也访问ApolloPortalDB数据库

- apollo-client: 客户端包. 支持api, spring xml配置, spring注解等多种方式来获取配置数据. 在1.0.0版本之前, 可以通过内部的apollo-env.properties文件获取不同环境的meta service url.但1.0.0版本后只能通过外部方式获取(详见: https://github.com/ctripcorp/apollo/pull/1315)

在apollo的整个架构设计中, 有些事需要额外说明下的:
1. 每个环境均有各自eureka注册中心.每个注册中心注册有一个或多个configService和adminService. 只所以这样设计, 是由于每套环境对应一个独立的数据库ApolloConfigDB, 每套环境的configService和adminService均访问此数据库

2. portal有自己独立的数据库ApolloPortalDB. 当然, 如果其要访问不同环境的ApolloConfigDB, 则通过不同环境的meta service url,访问环境的adminService来实现

3. apollo-client在1.0.0版本后不再包含apollo-env.properties文件了, 这意味着需要外部传入环境的meta url来确定对应的configService. 携程这样做的目的在于便于apollo-client不带任何业务逻辑的放入maven中央仓储   

## 发布事件通知
在整个配置流程中, 最关键的就是配置发布.这直接影响到通知configService配置变更. apollo官网的配置设计说明中也简要介绍了这块的设计. 在阅读完源码后不禁还是要感慨实现的精妙. 这块实现之所以没有通过消息平台, 而是采用数据库轮询的方式来实现,是基于如下两点考虑:

1. 不想引入第三方依赖
2. configService和adminService在一套环境中对应的是同一个数据库(ApolloConfigDB), 因此adminService通知configService数据变更走数据库的访问就变得非常的简单. 

发布流程如下:
![发布流程](attachment/img/publish.png)

此时, configService已经获取到发布变更通知, 但又是如何通知到apollo-client配置变更发布, 需要重新获取发布数据呢?

根据官网的介绍, apollo-client通过定时长轮询, configService通过异步请求响应(DeferredResult)的方式, 使得apollo-client获取发布的namespace并进行同步操作. 流程如下:

![apollo-client获取更新发布信息流程](attachment/img/client-get-pubinfo.png)

## client配置获取流程
apollo-client支持api, spring xml, spring annotation等几种客户端的使用方式. 下面, 我们将一一讲解

### API
#### 使用方式
[API使用方式](https://github.com/ctripcorp/apollo/wiki/Java%E5%AE%A2%E6%88%B7%E7%AB%AF%E4%BD%BF%E7%94%A8%E6%8C%87%E5%8D%97#31-api%E4%BD%BF%E7%94%A8%E6%96%B9%E5%BC%8F "API使用方式")

#### 流程分析
![client获取namepace配置](attachment/img/client-get-namespace-conf.png)

总结一下:
- `ConfigSerive.getAppConfig()/ConfigService.getConfig()`这一步就已经实现了配置数据加载到缓存. 其根据不同的ENV:
	- LOCAL: 加载本地缓存(window: `c:/opt/data/${appId}/config-cache/`目录; linux: `/opt/data/${appId}/config-cache/`目录)到本地目录
	- 非LOCAL: 从env的meta service url获取configService集合, 再随机选取一个以HTTP方式获取namespace的配置, 返回数据同步到本地缓存文件和本地缓存

- `config.getProperty()`实际上就是从本地缓存读取. 当然, 也会综合应用系统参数, 环境变量等等考虑	

### Spring
#### 使用方式
- xml形式: 
[Spring XML使用方式](https://github.com/ctripcorp/apollo/wiki/Java%E5%AE%A2%E6%88%B7%E7%AB%AF%E4%BD%BF%E7%94%A8%E6%8C%87%E5%8D%97#3211-%E5%9F%BA%E4%BA%8Exml%E7%9A%84%E9%85%8D%E7%BD%AE "Spring XML使用方式")

- 注解形式:
[Spring 注解使用方式](https://github.com/ctripcorp/apollo/wiki/Java%E5%AE%A2%E6%88%B7%E7%AB%AF%E4%BD%BF%E7%94%A8%E6%8C%87%E5%8D%97#3212-%E5%9F%BA%E4%BA%8Ejava%E7%9A%84%E9%85%8D%E7%BD%AE%E6%8E%A8%E8%8D%90 "Spring 注解使用方式")

#### 流程分析
从上面的使用说明, 我们可以看出, Spring中的使用分为两种形式:
- xml形式: 其关键在于注册ConfigPropertySourcesProcessor bean,继承自PropertySourcesProcessor, 实现了运行时配置变更bean的自动加载. 同时,这又是个BeanDefinitionRegistryPostProcessor bean,用于对spring 容器注册自定义bean. 其注册有如下的bean:
	- PropertySourcesPlaceholderConfigurer: 这个无需多说了, 是spring自带的bean. 用于将配置文件中的配置项替换其他bean中的参数. 当然, 在这里的作用是带参数的bean添加propertySources, 便于后续的bean进行处理
	
	- ApolloAnnotationProcessor: 解析和处理@ApolloConfig及@ApolloConfigChangeListener注解
	
	-  SpringValueProcessor: 用于对xml形式和@Value注解形式的字段配置加载

	- ApolloJsonValueProcessor: 用于对@ApolloJsonValue注解的解析

- Annotation形式: 其关键点在于@EnableApolloConfig注解里面有个`ApolloConfigRegistrar`, 用于对应注解形式的spring容器创建引入自定义的bean注册. 查看ApolloConfigRegistrar内部实现, 大体和ConfigPropertySourcesProcessor相当, 这里就不再赘述了