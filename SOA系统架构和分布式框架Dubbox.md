---
typora-root-url: doc_image
typora-copy-images-to: doc_image
---

## SOA系统架构

#### 什么是SOA架构

​	SOA是Service-Oriented Architecture的首字母简称，它是一种支持面向服务的架构样式。从服务、基于服务开发和服务的结果来看，面向服务是一种思考方式。

#### 为什么采用SOA架构

​	其实SOA架构更多应用于互联网项目开发。随着互联网的发展，网站应用的规模不断扩大，常规的垂直应用架构已无法应对，分布式服务架构以及流动计算架构势在必行，迫切需一个治理系统确保架构有条不紊的演进。

![1533447801020](/1533447801020.png)



## Dubbox框架

### Dubbox简介

​	Dubbox 是一个分布式服务框架，其前身是阿里巴巴开源项目Dubbo ，被国内电商及互联网项目中使用，后期阿里巴巴停止了该项目的维护，当当网便在Dubbo基础上进行优化，并继续维护，为了与原有的Dubbo区分，故将其命名为**Dubbox**。

​	Dubbox 致力于提供高性能和透明化的RPC远程服务调用方案，以及SOA服务治理方案。简单的说，dubbox就是个服务框架，如果没有分布式的需求，其实是不需要用的，只有在分布式的时候，才有dubbox这样的分布式服务框架的需求，并且本质上是个服务调用的东东，说白了就是个远程服务调用的分布式框架。

![1533447830085](/1533447830085.png)

**节点角色说明：**

* Provider: 暴露服务的服务提供方。
* Consumer: 调用远程服务的服务消费方。
* Registry: 服务注册与发现的注册中心。
* Monitor: 统计服务的调用次调和调用时间的监控中心。
* Container: 服务运行容器。

**调用关系说明：**

0. 服务容器负责启动，加载，运行服务提供者。
1. 服务提供者在启动时，向注册中心注册自己提供的服务。
2. 服务消费者在启动时，向注册中心订阅自己所需的服务。
3. 注册中心返回服务提供者地址列表给消费者，如果有变更，注册中心将基于长连接推

送变更数据给消费者。

4. 服务消费者，从提供者地址列表中，基于软负载均衡算法，选一台提供者进行调用，

如果调用失败，再选另一台调用。

5. 服务消费者和提供者，在内存中累计调用次数和调用时间，定时每分钟发送一次统计

数据到监控中心。

### 注册中心Zookeeper

#### Zookeeper 介绍

​	官方推荐使用 zookeeper 注册中心。注册中心负责服务地址的注册与查找，相当于目录服务，服务提供者和消费者只在启动时与注册中心交互，注册中心不转发请求，压力较小。

​	Zookeeper 是 Apacahe Hadoop 的子项目，是一个树型的目录服务，支持变更推送，适合作为Dubbox 服务的注册中心，工业强度较高，可用于生产环境。

#### Zookeeper 在Linux系统的安装

**zookeeper安装步骤**：

1. 安装 jdk（此步省略，我给大家提供的镜像已经安装好JDK，因为这里需要挂载虚拟机镜像，相关内容看文档《**关于虚拟机镜像的挂载**》）。

2. 把 zookeeper 的压缩包（资源\配套软件\dubbox\zookeeper-3.4.6.tar.gz）上传到 linux 系统。

   `Alt+P 进入SFTP ，输入put d:\zookeeper-3.4.6.tar.gz 上传`

3. 解压缩压缩包

   `tar -zxvf zookeeper-3.4.6.tar.gz`

4. 进入 zookeeper-3.4.6 目录，创建 data 文件夹。

   `mkdir data `

5. 进入conf目录 ，把 zoo_sample.cfg 改名为 zoo.cfg

   `cd conf `

   `mv zoo_sample.cfg zoo.cfg`

6. 打开zoo.cfg ,  修改 data 属性：dataDir=/root/zookeeper-3.4.6/data

#### Zookeeper 服务启动

* 进入bin目录，启动服务输入命令

  `./zkServer.sh start`

* 输出以下内容表示启动成功

  ![1533447845135](/1533447845135.png)

* 关闭服务输入命令

  `./zkServer.sh stop `

* 输出以下提示信息

  ![1533447854535](/1533447854535.png)

* 查看状态：

  `./zkServer.sh status `

* 如果启动状态，提示

  ![1533447863380](/1533447863380.png)

* 如果未启动状态，提示：

  ![1533447870398](/1533447870398.png)

### Dubbox的 JAR包管理

​	Dubbox的jar包并没有部署到Maven的中央仓库中，大家在Maven的中央仓库中可以查找到Dubbo的最终版本是2.5.3 , 阿里巴巴解散了Dubbo团队后由当当网继续维护此项目，并改名为 Dubbox ,坐标不变，版本变更了，但是并没有提交到中央仓库。

​	如何让本地仓库也有dubbox的jar包，可以参考附录2《**Maven仓库管理**》

### 配置离线约束

​	**此配置和spring框架的离线约束配置方式一致,不在赘述**

​	地址：<http://code.alibabatech.com/schema/dubbo/dubbo.xsd> 

### 入门小Demo

#### 需求分析

​	注册中心已经部署成功，那么接下来开发一个**服务提供者**，将服务注册到注册中心，开发一个**服务消费者**，去注册中心获取服务信息，模拟请求，调用消费者的方法，通过dubbo协议调用服务提供者的方法。

#### 服务提供者开发

开发步骤：

​	**1.创建Maven工程（WAR）dubboxdemo_service ，在pom.xml中引入依赖**

```xml
	<properties>
        <spring.version>4.2.4.RELEASE</spring.version>
    </properties>

    <dependencies>
        <!-- Spring -->
        <dependency>
            <groupId>org.springframework</groupId>
            <artifactId>spring-context</artifactId>
            <version>${spring.version}</version>
        </dependency>
        <dependency>
            <groupId>org.springframework</groupId>
            <artifactId>spring-beans</artifactId>
            <version>${spring.version}</version>
        </dependency>
        <dependency>
            <groupId>org.springframework</groupId>
            <artifactId>spring-webmvc</artifactId>
            <version>${spring.version}</version>
        </dependency>
        <dependency>
            <groupId>org.springframework</groupId>
            <artifactId>spring-jdbc</artifactId>
            <version>${spring.version}</version>
        </dependency>
        <dependency>
            <groupId>org.springframework</groupId>
            <artifactId>spring-aspects</artifactId>
            <version>${spring.version}</version>
        </dependency>
        <dependency>
            <groupId>org.springframework</groupId>
            <artifactId>spring-jms</artifactId>
            <version>${spring.version}</version>
        </dependency>
        <dependency>
            <groupId>org.springframework</groupId>
            <artifactId>spring-context-support</artifactId>
            <version>${spring.version}</version>
        </dependency>

        <!-- dubbo相关 -->
        <dependency>
            <groupId>com.alibaba</groupId>
            <artifactId>dubbo</artifactId>
            <version>2.8.4</version>
        </dependency>
        <dependency>
            <groupId>org.apache.zookeeper</groupId>
            <artifactId>zookeeper</artifactId>
            <version>3.4.6</version>
        </dependency>
        <dependency>
            <groupId>com.github.sgroschupf</groupId>
            <artifactId>zkclient</artifactId>
            <version>0.1</version>
        </dependency>

        <dependency>
            <groupId>javassist</groupId>
            <artifactId>javassist</artifactId>
            <version>3.11.0.GA</version>
        </dependency>

    </dependencies>
    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <version>2.3.2</version>
                <configuration>
                    <source>1.8</source>
                    <target>1.8</target>
                </configuration>
            </plugin>
            <plugin>
                <groupId>org.apache.tomcat.maven</groupId>
                <artifactId>tomcat7-maven-plugin</artifactId>
                <configuration>
                    <!-- 指定端口 -->
                    <port>8080</port>
                    <!-- 请求路径 -->
                    <path>/</path>
                </configuration>
            </plugin>
        </plugins>
    </build>
```

​	**2.在工程的webapps下创建WEB-INF文件夹，引入web.xml配置**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<web-app xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xmlns="http://java.sun.com/xml/ns/javaee"
	xsi:schemaLocation="http://java.sun.com/xml/ns/javaee http://java.sun.com/xml/ns/javaee/web-app_2_5.xsd"
	version="2.5">		
	<!-- 加载spring容器 -->
	<context-param>
		<param-name>contextConfigLocation</param-name>
		<param-value>classpath:applicationContext*.xml</param-value>
	</context-param>
	<listener>
		<listener-class>org.springframework.web.context.ContextLoaderListener</listener-class>
	</listener>
</web-app>
```

​	**3.创建业务接口**

​	创建包cn.itcast.dubbodemo.service，用于存放业务接口，创建接口

```java
package cn.itcast.dubbodemo.service;
/**
 * 业务接口
 * @author Administrator
 */
public interface UserService {
    public String getName();
}
```

​	**4.创建业务实现类**

​	创建包cn.itcast.dubbodemo.service.impl，用于存放业务实现类。创建业务实现类：

```java
package cn.itcast.dubbodemo.service.impl;

import cn.itcast.dubbodemo.service.UserService;
import com.alibaba.dubbo.config.annotation.Service;

@Service
public class UserServiceImpl implements UserService{

    @Override
    public String getName() {
        return "张三";
    }
}
```

​	注意：**Service注解与原来不同，需要引入com.alibaba包下的**

​	**5.编写配置文件**

​	在src/main/resources下创建applicationContext-service.xml ,内容如下：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:p="http://www.springframework.org/schema/p"
       xmlns:context="http://www.springframework.org/schema/context"
       xmlns:dubbo="http://code.alibabatech.com/schema/dubbo"
       xmlns:mvc="http://www.springframework.org/schema/mvc"
       xsi:schemaLocation="http://www.springframework.org/schema/beans
                        http://www.springframework.org/schema/beans/spring-beans.xsd
        				http://www.springframework.org/schema/mvc
                        http://www.springframework.org/schema/mvc/spring-mvc.xsd
        				http://code.alibabatech.com/schema/dubbo
                        http://code.alibabatech.com/schema/dubbo/dubbo.xsd
        				http://www.springframework.org/schema/context
                        http://www.springframework.org/schema/context/spring-context.xsd">
    <!--指定应用名称-->
    <dubbo:application name="dubboxdemo-service"/>
    <!--连接zookeeper注册中心-->
    <dubbo:registry address="zookeeper://192.168.25.128:2181"/>
    <!--包注解扫描-->
    <dubbo:annotation package="cn.itcast.dubbodemo.service" />
</beans>
```

​	注意：dubbo:annotation用于扫描@Service注解。

1. 测试运行

   `tomcat7:run`

#### 3.5.3服务消费者开发

开发步骤：

​	**1.创建Maven工程（WAR）dubboxdemo_web ，在pom.xml引入依赖** 

​	同“dubboxdemo_service”工程。区别就是把tomcat插件的运行端口改为8081 。

​	**2.在webapps目录下创建WEB-INF 目录，并创建web.xml** 

```xml
<?xml version="1.0" encoding="UTF-8"?>
<web-app xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xmlns="http://java.sun.com/xml/ns/javaee"
         xsi:schemaLocation="http://java.sun.com/xml/ns/javaee http://java.sun.com/xml/ns/javaee/web-app_2_5.xsd"
         version="2.5">
    <!-- 解决post乱码 -->
    <filter>
        <filter-name>CharacterEncodingFilter</filter-name>
        <filter-class>org.springframework.web.filter.CharacterEncodingFilter</filter-class>
        <init-param>
            <param-name>encoding</param-name>
            <param-value>utf-8</param-value>
        </init-param>
        <init-param>
            <param-name>forceEncoding</param-name>
            <param-value>true</param-value>
        </init-param>
    </filter>
    <filter-mapping>
        <filter-name>CharacterEncodingFilter</filter-name>
        <url-pattern>/*</url-pattern>
    </filter-mapping>
    <servlet>
        <servlet-name>springmvc</servlet-name>
        <servlet-class>org.springframework.web.servlet.DispatcherServlet</servlet-class>
        <!-- 指定加载的配置文件 ，通过参数contextConfigLocation加载-->
        <init-param>
            <param-name>contextConfigLocation</param-name>
            <param-value>classpath:applicationContext-web.xml</param-value>
        </init-param>
        <load-on-startup>2</load-on-startup>
    </servlet>
    <servlet-mapping>
        <servlet-name>springmvc</servlet-name>
        <url-pattern>*.do</url-pattern>
    </servlet-mapping>
</web-app>
```

​	**3.拷贝业务接口**

​	将“dubboxdemo_service”工程的cn.itcast.dubbodemo.service 包以及下面的接口拷贝至此工程。

​	**4.编写Controller** 

```java
package cn.itcast.dubbodemo.controller;

import cn.itcast.dubbodemo.service.UserService;
import com.alibaba.dubbo.config.annotation.Reference;
import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.ResponseBody;
@Controller
@RequestMapping("/user")
public class UserController {
    @Reference
    private UserService userService;
    @RequestMapping("/showName")
    @ResponseBody
    public String showName(){
        return userService.getName();
    }
}
```

​	**5.编写spring配置文件**

​	在src/main/resources下创建applicationContext-web.xml  

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:p="http://www.springframework.org/schema/p"
       xmlns:context="http://www.springframework.org/schema/context"
       xmlns:dubbo="http://code.alibabatech.com/schema/dubbo" xmlns:mvc="http://www.springframework.org/schema/mvc"
       xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd
        http://www.springframework.org/schema/mvc http://www.springframework.org/schema/mvc/spring-mvc.xsd
        http://code.alibabatech.com/schema/dubbo http://code.alibabatech.com/schema/dubbo/dubbo.xsd
        http://www.springframework.org/schema/context http://www.springframework.org/schema/context/spring-context.xsd">

    <mvc:annotation-driven>
        <mvc:message-converters register-defaults="false">
            <bean class="org.springframework.http.converter.StringHttpMessageConverter">
                <constructor-arg value="UTF-8"/>
            </bean>
        </mvc:message-converters>
    </mvc:annotation-driven>
    <!-- 引用dubbo 服务 -->
    <dubbo:application name="dubboxdemo-web"/>
    <dubbo:registry address="zookeeper://192.168.25.128:2181"/>
    <dubbo:annotation package="cn.itcast.dubbodemo.controller"/>
</beans>
```

​	**6.测试运行**

​	`tomcat7:run`

​	`在浏览器输入http://localhost:8082/user/showName.do，查看浏览器输出结果`

### 3.6管理中心的部署(选做)

​	我们在开发时，需要知道注册中心都注册了哪些服务，以便我们开发和测试。我们可以通过部署一个管理中心来实现。其实管理中心就是一个web应用，部署到tomcat即可。

#### 3.6.1管理端安装

（1）编译源码，得到war包（此步骤可以忽略）

​	给大家下发的资源中有个dubbox-master.zip  ，这个是dubbox的源码，我们可以使用maven命令编译源码得到“管理端”的war包，将此压缩包解压，在命令符下进入dubbo-admin目录 ，输入maven命令

​	`mvn package -Dmaven.skip.test=true `

​	如果你看到如下信息，就说明成功了

![1533447920253](/1533447920253.png)

（2）进入target文件夹，你会看到一个dubbo-admin-2.8.4.war ， 在linux服务器上安装tomcat,  将此war包（资料包中有准备好的war包）上传到linux服务器的tomcat的webapps下。为了访问方便，你可以把版本号去掉。 启动tomcat后自动解压。

（3）如果你**部署在zookeeper同一台主机并且端口是默认的2181，则无需修改任何配置**。如果不是在一台主机上或端口被修改，需要修改WEB-INF下的dubbo.properties  ，修改如下配置：

​	`dubbo.registry.address=zookeeper://127.0.0.1:2181 `

​	修改后重新启动tomcat

#### 3.6.2管理端使用

（1）打开浏览器，输入http://192.168.25.132:8080/dubbo-admin/ ,登录用户名和密码均为root 进入首页。 (192.168.25.132:)是我部署的linux主机地址。

![1533447945900](/1533447945900.png)

（2）启动服务提供者工程，即可在服务治理-提供者查看到该服务。

![1533447956399](/1533447956399.png)

点击其中一条数据后可以查看详情。

![1533447989857](/1533447989857.png)

（3）启动服务消费者工程，运行页面，观察“消费者”列表

![1533448022479](/1533448022479.png)

## 4.品优购-框架搭建

### 4.1工程结构分析与设计

最终完整的工程结构如下：

![1533448057588](/1533448057588.png)

工程说明：

pyg_parent 聚合工程

pyg_pojo 通用实体类层

pyg_dao 通用数据访问层

pyg_xxxxx_interface  某服务层接口

pyg_xxxxx_service   某服务层实现

pyg_xxxxx_web     某web工程  

### 4.2创建数据库表

执行资源文件夹中pinyougou-db.sql 

### 4.3搭建框架

#### 4.3.1父工程

​	创建Maven工程pyg_parent （POM） ，groupId 为com.pyg ,artifactId 为pyg_parent ,  在pom.xml中添加锁定版本信息dependencyManagement与pluginManagement，详见“资源/配置文件/第一天搭建/父工程/pom.xml”。

​	以下模块均继承自此父工程

#### 4.3.2通用实体类模块

​	创建通用实体类模块-pyg_pojo 

#### 4.3.3通用数据访问模块

​	1.创建通用数据访问模块pyg_dao .添加依赖Mybatis和pyg_pojo 

```xml
<!-- 分页插件 -->
<dependency>
    <groupId>com.github.pagehelper</groupId>
    <artifactId>pagehelper</artifactId>
</dependency>
<!-- Mybatis -->
<dependency>
    <groupId>org.mybatis</groupId>
    <artifactId>mybatis</artifactId>
</dependency>
<dependency>
    <groupId>org.mybatis</groupId>
    <artifactId>mybatis-spring</artifactId>
</dependency>
<dependency>
    <groupId>com.github.miemiedev</groupId>
    <artifactId>mybatis-paginator</artifactId>
</dependency>
<!-- MySql -->
<dependency>
    <groupId>mysql</groupId>
    <artifactId>mysql-connector-java</artifactId>
</dependency>
<!-- 连接池 -->
<dependency>
    <groupId>com.alibaba</groupId>
    <artifactId>druid</artifactId>
</dependency>
<dependency>
    <groupId>com.pyg</groupId>
    <artifactId>pyg_pojo</artifactId>
    <version>1.0-SNAPSHOT</version>
</dependency>
```

​	2.将“配置文件/第一天搭建/数据访问层工程”下的配置文件拷贝到pyg_dao工程

#### 4.3.4通用工具类模块

​	创建通用工具类模块pyg_common 

#### 4.3.5商家商品服务接口模块

创建maven（jar）模块pyg_sellergoods_interface  , pom.xml添加依赖

```xml
<dependencies>
    <dependency>
        <groupId>com.pyg</groupId>
        <artifactId>pyg_pojo</artifactId>
        <version>1.0-SNAPSHOT</version>
    </dependency>
</dependencies>
```

#### 4.3.6商家商品服务模块

创建maven（war）模块pyg_sellergoods_service ，pom.xml引入依赖

```xml
<dependencies>
    <!-- Spring -->
    <dependency>
        <groupId>org.springframework</groupId>
        <artifactId>spring-context</artifactId>		
    </dependency>
    <dependency>
        <groupId>org.springframework</groupId>
        <artifactId>spring-beans</artifactId>		
    </dependency>
    <dependency>
        <groupId>org.springframework</groupId>
        <artifactId>spring-webmvc</artifactId>		
    </dependency>
    <dependency>
        <groupId>org.springframework</groupId>
        <artifactId>spring-jdbc</artifactId>		
    </dependency>
    <dependency>
        <groupId>org.springframework</groupId>
        <artifactId>spring-aspects</artifactId>		
    </dependency>
    <dependency>
        <groupId>org.springframework</groupId>
        <artifactId>spring-jms</artifactId>		
    </dependency>
    <dependency>
        <groupId>org.springframework</groupId>
        <artifactId>spring-context-support</artifactId>		
    </dependency>
    <dependency>
        <groupId>org.springframework</groupId>
        <artifactId>spring-test</artifactId>		
    </dependency>
    <!-- dubbo相关 -->
    <dependency>
        <groupId>com.alibaba</groupId>
        <artifactId>dubbo</artifactId>	
    </dependency>
    <dependency>
        <groupId>org.apache.zookeeper</groupId>
        <artifactId>zookeeper</artifactId>	
    </dependency>
    <dependency>
        <groupId>com.github.sgroschupf</groupId>
        <artifactId>zkclient</artifactId>		
    </dependency>
    <dependency>
        <groupId>junit</groupId>
        <artifactId>junit</artifactId>		
    </dependency>
    <dependency>
        <groupId>com.alibaba</groupId>
        <artifactId>fastjson</artifactId>		
    </dependency>
    <dependency>
        <groupId>javassist</groupId>
        <artifactId>javassist</artifactId>		
    </dependency>
    <dependency>
        <groupId>commons-codec</groupId>
        <artifactId>commons-codec</artifactId>	   
    </dependency>
    <dependency>
        <groupId>javax.servlet</groupId>
        <artifactId>servlet-api</artifactId>		
        <scope>provided</scope>
    </dependency> 
</dependencies>
<build>  
    <plugins>	     
        <plugin>
            <groupId>org.apache.tomcat.maven</groupId>
            <artifactId>tomcat7-maven-plugin</artifactId>
            <version>2.2</version>
            <configuration>
                <!-- 指定端口 -->
                <port>9001</port>
                <!-- 请求路径 -->
                <path>/</path>
            </configuration>
        </plugin>
    </plugins>  
</build>
```

在webapps下创建WEB-INF/web.xml ，加载spring容器

```xml
<?xml version="1.0" encoding="UTF-8"?>
<web-app xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xmlns="http://java.sun.com/xml/ns/javaee"
	xsi:schemaLocation="http://java.sun.com/xml/ns/javaee 
                        http://java.sun.com/xml/ns/javaee/web-app_2_5.xsd" version="2.5">	
	<!-- 加载spring容器 -->
	<context-param>
		<param-name>contextConfigLocation</param-name>
		<param-value>classpath*:spring/applicationContext*.xml</param-value>
	</context-param>
	<listener>
		<listener-class>org.springframework.web.context.ContextLoaderListener</listener-class>
	</listener>
</web-app>
```

创建包com.pyg.sellergoods.service.impl

在src/main/resources下创建spring/applicationContext-service.xml  

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
       xmlns:p="http://www.springframework.org/schema/p"
       xmlns:context="http://www.springframework.org/schema/context"
       xmlns:dubbo="http://code.alibabatech.com/schema/dubbo" 
       xmlns:mvc="http://www.springframework.org/schema/mvc"
       xsi:schemaLocation="http://www.springframework.org/schema/beans 
                           http://www.springframework.org/schema/beans/spring-beans.xsd
                           http://www.springframework.org/schema/mvc 
                           http://www.springframework.org/schema/mvc/spring-mvc.xsd
                           http://code.alibabatech.com/schema/dubbo 
                           http://code.alibabatech.com/schema/dubbo/dubbo.xsd
                           http://www.springframework.org/schema/context 
                           http://www.springframework.org/schema/context/spring-context.xsd">

    <dubbo:protocol name="dubbo" port="20881"></dubbo:protocol>
    <dubbo:application name="pyg_sellergoods_service"/> 
    <dubbo:registry address="zookeeper://192.168.25.128:2181"/>
    <dubbo:annotation package="com.pyg.sellergoods.service.impl"/>

</beans>
```

#### 4.3.7运营商管理后台

创建maven（war）模块pyg_manager_web ，  pom.xml引入依赖  

```xml
<dependencies>
    <!-- Spring -->
    <dependency>
        <groupId>org.springframework</groupId>
        <artifactId>spring-context</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework</groupId>
        <artifactId>spring-beans</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework</groupId>
        <artifactId>spring-webmvc</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework</groupId>
        <artifactId>spring-jdbc</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework</groupId>
        <artifactId>spring-aspects</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework</groupId>
        <artifactId>spring-jms</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework</groupId>
        <artifactId>spring-context-support</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework</groupId>
        <artifactId>spring-test</artifactId>
    </dependency>
    <!-- dubbo相关 -->
    <dependency>
        <groupId>com.alibaba</groupId>
        <artifactId>dubbo</artifactId>
    </dependency>
    <dependency>
        <groupId>org.apache.zookeeper</groupId>
        <artifactId>zookeeper</artifactId>
    </dependency>
    <dependency>
        <groupId>com.github.sgroschupf</groupId>
        <artifactId>zkclient</artifactId>
    </dependency>
    <dependency>
        <groupId>junit</groupId>
        <artifactId>junit</artifactId>
    </dependency>
    <dependency>
        <groupId>com.alibaba</groupId>
        <artifactId>fastjson</artifactId>
    </dependency>
    <dependency>
        <groupId>javassist</groupId>
        <artifactId>javassist</artifactId>
    </dependency>
    <dependency>
        <groupId>commons-codec</groupId>
        <artifactId>commons-codec</artifactId>
    </dependency>
    <dependency>
        <groupId>javax.servlet</groupId>
        <artifactId>servlet-api</artifactId>
        <scope>provided</scope>
    </dependency>
</dependencies>

<build>
    <plugins>
        <plugin>
            <groupId>org.apache.tomcat.maven</groupId>
            <artifactId>tomcat7-maven-plugin</artifactId>
            <version>2.2</version>
            <configuration>
                <!-- 指定端口 -->
                <port>9101</port>
                <!-- 请求路径 -->
                <path>/</path>
            </configuration>
        </plugin>
    </plugins>
</build>
```

在webapps下创建WEB-INF/web.xml ，加载spring容器

```xml
<?xml version="1.0" encoding="UTF-8"?>
<web-app xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xmlns="http://java.sun.com/xml/ns/javaee"
         xsi:schemaLocation="http://java.sun.com/xml/ns/javaee 
                             http://java.sun.com/xml/ns/javaee/web-app_2_5.xsd" version="2.5">
  <!-- 解决post乱码 -->
  <filter>
    <filter-name>CharacterEncodingFilter</filter-name>
    <filter-class>org.springframework.web.filter.CharacterEncodingFilter</filter-class>
    <init-param>
      <param-name>encoding</param-name>
      <param-value>utf-8</param-value>
    </init-param>
    <init-param>
      <param-name>forceEncoding</param-name>
      <param-value>true</param-value>
    </init-param>
  </filter>
  <filter-mapping>
    <filter-name>CharacterEncodingFilter</filter-name>
    <url-pattern>/*</url-pattern>
  </filter-mapping>

  <servlet>
    <servlet-name>springmvc</servlet-name>
    <servlet-class>org.springframework.web.servlet.DispatcherServlet</servlet-class>
    <!-- 指定加载的配置文件 ，通过参数contextConfigLocation加载-->
    <init-param>
      <param-name>contextConfigLocation</param-name>
      <param-value>classpath:spring/springmvc.xml</param-value>
    </init-param>
    <load-on-startup>2</load-on-startup>
  </servlet>
  <servlet-mapping>
    <servlet-name>springmvc</servlet-name>
    <url-pattern>*.do</url-pattern>
  </servlet-mapping>

</web-app>
```

创建包com.pyg.manager.controller

在src/main/resources下创建spring/springmvc.xml 

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
       xmlns:p="http://www.springframework.org/schema/p"
       xmlns:context="http://www.springframework.org/schema/context"
       xmlns:dubbo="http://code.alibabatech.com/schema/dubbo" 
       xmlns:mvc="http://www.springframework.org/schema/mvc"
       xsi:schemaLocation="http://www.springframework.org/schema/beans 
                           http://www.springframework.org/schema/beans/spring-beans.xsd
                           http://www.springframework.org/schema/mvc 
                           http://www.springframework.org/schema/mvc/spring-mvc.xsd
                           http://code.alibabatech.com/schema/dubbo 
                           http://code.alibabatech.com/schema/dubbo/dubbo.xsd
                           http://www.springframework.org/schema/context 
                           http://www.springframework.org/schema/context/spring-context.xsd">
    <context:property-placeholder location="classpath:config/application.properties"/>

    <mvc:annotation-driven>
        <mvc:message-converters register-defaults="true">
            <bean class="com.alibaba.fastjson.support.spring.FastJsonHttpMessageConverter">
                <property name="supportedMediaTypes" value="application/json"/>
                <property name="features">
                    <array>
                        <value>WriteMapNullValue</value>
                        <value>WriteDateUseDateFormat</value>
                    </array>
                </property>
            </bean>
        </mvc:message-converters>
    </mvc:annotation-driven>

    <!-- 引用dubbo 服务 -->
    <dubbo:application name="pyg_manager_web"/>
    <dubbo:registry address="zookeeper://192.168.25.128:2181"/>
    <dubbo:annotation package="com.pyg.manage.controller"/>

</beans>
```

#### 4.3.8商家管理后台

构建web模块pyg_shop_web  与运营商管理后台的构建方式类似。区别：

（1）定义tomcat的启动端口为9102

（2）springmvc.xml

```xml
<!-- 引用dubbo 服务 -->
<dubbo:application name="pyg-shop-web" />
<dubbo:registry address="zookeeper://192.168.25.132:2181"/>
<dubbo:annotation package="com.pyg.shop.controller" />  
```

### 4.4实体类与数据访问层模块

#### 4.4.1 生成代码

利用反向工程generatorSqlmapCustom实现实体类与数据访问层代码的自动生成   

#### 4.4.2 拷贝代码

将com.pyg.pojo包拷贝到pyg_pojo工程

将com.pyg.mapper包和resouce下的com.pyg.mapper文件夹拷贝到pyg_dao工程

#### 4.4.3 修改实体类代码

修改每个实体类，让其实现Serializable接口

### 4.5管理项目间依赖关系

​	第一天完成8个工程的创建，其中pyg_parent父工程和pyg_common工程不参与工程间的依赖，所以需要管理的只有6个工程。其中三个jar工程（被依赖的工程）、三个war工程（需要tomcat启动的工程）

#### 4.5.1安装jar工程

​	安装三个jar工程(可以统一通过pyg_parent工程安装，也可以单独安装)

* pyg_pojo
* pyg_dao
* pyg_sellergoods_interface

#### 4.5.2管理项目依赖关系

![1533467975507](/1533467975507.png)

处理依赖关系一定要清楚tomcat运行web工程需要的内容有哪些

**dao层**：

* dao<--pojo

**service层**（商家商品服务）：

* sellergoods_service<--sellergoods_interface<--pojo

**web层**（运营商管理平台）:

* manage_web<--sellergoods_interface<--pojo

**web层**（商家管理平台）:

* shop_web<--sellergoods_interface<--pojo

**web**<--dubbo--**service**<--**dao**

## 5.品牌列表-后端代i码

### 5.1需求分析

​	完成品牌管理的后端代码，在浏览器可查询品牌的数据（json格式）

### 5.2数据库表

**tb_brand**  **品牌表**

| 字段       | 类型    | 长度 | 含义       |
| ---------- | ------- | ---- | ---------- |
| Id         | Bigint  |      | 主键       |
| Name       | Varchar | 255  | 品牌名称   |
| First_char | Varchar | 1    | 品牌首字母 |

 

### 5.3后端代码

#### 5.3.1 服务层接口

在pyg_sellergoods_interface 工程创建BrandService接口

```java
package com.pyg.sellergoods.service;
import java.util.List;
public interface BrandService {
    /*
    *@Description 返回品牌列表
    *@Param []
    *@return java.util.List<com.pyg.sellergoods.service.TbBrand>
    **/
    public List<TbBrand> findAll();
}
```

#### 5.3.2 服务实现类

在pyg_sellergoods_service 工程创建BrandServiceImpl类

```java
package com.pyg.sellergoods.service.impl;
import com.alibaba.dubbo.config.annotation.Service;
import com.pyg.sellergoods.service.BrandService;
import com.pyg.sellergoods.service.TbBrand;
import com.pyg.sellergoods.service.TbBrandMapper;
import org.springframework.beans.factory.annotation.Autowired;
import java.util.List;
@Service
public class BrandServiceImpl implements BrandService{
    @Autowired
    private TbBrandMapper brandMapper;
    @Override
    public List<TbBrand> findAll() {
        return brandMapper.selectByExample(null);
    }
}
```

#### 5.3.3 控制层代码

在pyg_manager_web工程创建com.pyg.manager.controller包，包下创建BrandController类

```java
package com.pyg.manage.controller;
import com.alibaba.dubbo.config.annotation.Reference;
import com.pyg.sellergoods.service.BrandService;
import com.pyg.sellergoods.service.TbBrand;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;
import java.util.List;
@RestController
@RequestMapping("/brand")
public class BrandController {
    @Reference
    private BrandService brandService;
    @RequestMapping("/findAll")
    public List<TbBrand> findAll(){
        return brandService.findAll();
    }
}
```

### 5.4测试

启动pyg_sellergoods_service  

启动pyg_manager_web 

地址栏输入http://localhost:9101/brand/findAll.do

![1533448080164](/1533448080164.png)

可以看到浏览器输出了json数据。

## 附录1：dubbox常见错误

### 1.在注册中心找不到对应的服务

```java
java.lang.IllegalStateException: Failed to check the status of the service com.pinyougou.sellergoods.service.BrandService. No provider available for the service com.pinyougou.sellergoods.service.BrandService from the url zookeeper://192.168.25.129:2181/com.alibaba.dubbo.registry.RegistryService?application=pinyougou-manager-web&dubbo=2.8.4&interface=com.pinyougou.sellergoods.service.BrandService&methods=update,get,delete,selectOptionList,add,getListByPage&pid=3980&revision=0.0.1-SNAPSHOT&side=consumer&timestamp=1501146823396 to the consumer 172.16.17.14 use dubbo version 2.8.4
```

这种错误是服务层代码没有成功注册到注册中心导致，请检查一下你的服务层代码是否添加了@service注解，并且该注解的包一定是com.alibaba.dubbo.config.annotation包，不是org.springframework.stereotype.Service，这个地方极容易出错。另外还有一个原因就是你的服务层工程由于某些原因没有正常启动，也无法注册到注册中心里。

### 2.无法连接到注册中心

```java
org.I0Itec.zkclient.exception.ZkTimeoutException: Unable to connect to zookeeper server within timeout: 5000	
	org.I0Itec.zkclient.ZkClient.connect(ZkClient.java:876)	
	org.I0Itec.zkclient.ZkClient.<init>(ZkClient.java:98)	
	org.I0Itec.zkclient.ZkClient.<init>(ZkClient.java:92)	
	org.I0Itec.zkclient.ZkClient.<init>(ZkClient.java:80)
	com.alibaba.dubbo.remoting.zookeeper.zkclient.ZkclientZookeeperClient.<init>(ZkclientZookeeperClient.java:26)

```

请检查IP与端口是否填写正确，检查注册中心是否正常启动

## 附录2：maven仓库管理

​	我们发现maven阶段的仓库中并没有Dubbox的jar包，当当网维护的dubbo版本并没有更新到中央仓库，所以我们需要手动将Dubbox的jar包安装到我的本地仓库中。

​	先将dubbo-2.8.4.jar包放到d:\setup, 然后输入命令

`mvn install:install-file -Dfile=d:\setup\dubbo-2.8.4.jar -DgroupId=com.alibaba -DartifactId=dubbo -	Dversion=2.8.4 -Dpackaging=jar`

​	**不过**，我们后面会发现项目阶段还有一些jar包在maven阶段的仓库中不存在，每次都需要独立安装。这里为避免课下出现jar包相关问题，建议eclipse中更换项目资料中提供的仓库（锻炼maven环境的配置），另外，由于教室网络等原因，**建议关闭maven阶段配置的阿里私服镜像**，如果不愿更换仓库，千万记得在用到相关jar包时安装到本地仓库中。也可以按如下方式实现jar的安装使用：

步骤一：将资料中repository_pinyougou仓库的jar包Ctrl+A全选，Ctrl+C复制，覆盖替换掉maven阶段原仓库中的jar。 

![1533448091856](/1533448091856.png)

步骤二：对**eclipse**(IDEA不建议用覆盖方式)中maven的索引进行重建（**这个步骤很关键**）

![1533448098694](/1533448098694.png)

**三种方式总结**：

​	1.命令安装，缺点：只能单独操作一个jar。

​	2.更换maven指定的仓库，优点：可以锻炼maven的配置，缺点：以前仓库中可能包含特有的jar包。

​	3.覆盖仓库，优点：操作方便，但要记得更新索引。（IEDA不建议用，建议第二种方式）