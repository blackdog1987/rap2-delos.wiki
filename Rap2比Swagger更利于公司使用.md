之前在公司推了rap1，然后推了rap2。由于我们后端是java，后来有很多同事建议我们使用swagger，最终还是保持了rap2作为接口文档工具和mockserver。以下是一些原因。

# Swagger的缺点
* 代码入侵度高
* 文档分散
* 改造难度大

## 代码入侵度高
swagger是一种动态的方式生成文档，方便之处是，写完代码，基本就写完文档了。但是这样在业务代码中，就出现了大量和业务无关的代码。如果要把文档写完善，差不多controller这一层里面50%以上会是swagger代码和配置信息。这有点本末倒置了，毕竟，我们使用各种spring框架，mybatis框架，util包，dubbo等等，就是希望开发人员专注于业务代码，业务无关的事情还是少让他在项目里去操心。

采用swagger减少了写文档的成本，但是同样带来了维护的成本。

除了维护成本，还带来了较大的迁移风险。如果公司将第三方组建强耦合进了自己的代码中，以后会有迁移的风险。举个例子，当初去IOE的时候，有多少童鞋差点死在“去O”上了。如果以后出了一个更好的接口文档工具hippop，一个一个剔除swagger代码能把人给累死。

## 文档分散
对于这个问题我是这么来看的，就像我们使用配置中心一样。以前的配置文件是随着项目走的，在项目中写properties，后来，有了配置中心，于是将配置信息抽离到了配置中心中管理。我认为这是一种将分散的资源整合到一个中心化的地方维护的。rap的信息都维护在了数据库中，swagger的文档资料，维护到了各个项目中。如此一来，有一些管理的事情就不好再做了。比如，文档的规范检查，统计，文档的权限控制等等。在rap里，可以通过扫数据库进行处理，如果是在swagger，可能需要专门写爬虫去处理了（通过爬虫处理，还是需要记录所有暴露接口信息的url地址）。

## 改造难度大
我们在使用接口文档的后期，管理人员，测试人员等，都提出了一些文档产品不支持的需求。比如，接口参数规范，工作量统计，文档变化通知（hooks）等。swagger2本身是一个很完善的产品，内容很多，改造难度极大，基本上无法进行改造。采用rap2，有精力做定制开发的，fork一个分支进行开发。没有node技术栈的公司，从数据库层面做文章，另外开发一个java项目，连上数据库读取数据，也可以做到很多。[这篇文档](https://github.com/blackdog1987/rap2-delos/wiki/Rap2定制开发需求整理)里我列举了一些我认为基于rap还可以做的一些事情。

## 用文档设计，而不是“补”文档
另一个关于swagger和rap之间的“竞争”可能是关于文档的编写时间点的。很多人使用swagger的最大原因是”通过代码自动生成文档“。也就是说，很多情况下他们是先开发，开发完成以后再生成文档。而这是一种非常不好的实现。
你应该总是先设计，后实现的。下文是[《Microservices Best Practices for Java》](https://www.redbooks.ibm.com/abstracts/sg248357.html) （译文：[《IBM红皮书：Java微服务最佳实践（译）》](http://blog.dogchao.cn/?p=146)）中提到的一段话：
> 2.4.1 Top down or bottom up?    
When creating a service from scratch, you can either define the APIs that you need first and write your code to fulfill the APIs, or write the code for the service first and derive your APIs from the implementation.
In principle, the first option is always better. A microservice does not operate in isolation. Either it is calling something, or something is calling it. The interactions between services in a microservices architecture should be well defined and well documented. Concerning domain driven design, APIs are the known intersection points between bounded contexts.    
As Alan Perlis says, “Everything should be built from the top down, except the first time.” When doing a proof of concept, you might be unclear about what APIs you are providing. In those early days, write something that works to help refine ideas about what it is that you are trying to build. However, after you have a better understanding of what your service needs to do, you should go back and refine the domain model and define the external APIs to match.

大概翻译一下提到的内容：

> 2.4.1 自下而上还是自上而下？    
当从头开始创建服务时，你可以先写API文档后实现，或者反过来。原则上，先文档后实现是更好的方式。微服务不是孤立运行的。要么是调用别人，要么是被调用。在微服务架构中的服务之间的交互应该被很好地定义和文档化。关于域驱动设计，API文档是上下文之间的交汇点。    
正如Alan Perlis所说，“除了刚开始的时候，一切都应该从上到下构建。”在进行POC时，你可能不清楚你提供的API。在这种早期阶段，写一些有助于改进你正在努力构建的想法的东西。但是，在你更好地理解了服务需要做什么之后，你应该回过头细化域模型，并定义要匹配的外部API。
