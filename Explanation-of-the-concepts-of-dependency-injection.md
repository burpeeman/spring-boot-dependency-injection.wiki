# Spring boot project
## Created this project to understand the concepts of dependency injection


### SOLID principles: https://www.freecodecamp.org/news/solid-principles-explained-in-plain-english/ ###

## Spring context ##
Also called application context. It is a type of spring IOC container. **What is a Spring IOC container?** The container is responsible for instantiating objects, configuring their dependencies and managing their entire lifecycle. 
The spring IOC container identifies which objects to manage by annotations, xml config files and java code.

**Types of spring IOC containers**
1. BeanFactory
2. ApplicationContext or spring context

These are two interfaces. The applicationContext extends the BeanFactory interface. The applicationContext provides more functionality than the BeanFactory container like annotation support.
  
**Supporting documents to understand the topic further:**
1. https://www.geeksforgeeks.org/spring-ioc-container/
2. https://www.baeldung.com/spring-application-context

### [Commit](https://github.com/burpeeman/spring-boot-dependency-injection/commit/d0598bc0f479cf78c6a4f8de8cbe31cce9b8b58b)

Added a simple controller with the @controller annotation in this commit.

The SpringApplication's run method will provide the instance of the applicationContext. Demonstrated getting an object of the MySampleController class without creating an object of it. The object was created by the applicationContext, we just asked for the reference from the applicationContext.

Also printed the implementation of the applicationContext we are using in this commit(There are 3 types of applicationContexts as explained in the docs above)

## Dependency Injection ##

Intro: https://www.freecodecamp.org/news/a-quick-intro-to-dependency-injection-what-it-is-and-when-to-use-it-7578c84fa88f/

In Dependency Injection, the creation of object is not the responsible of the class who has the dependency on another class. In spring, dependency is managed by the spring framework and it creates the dependency object and injects the dependency at run-time. 

#### Types of Dependency Injection ####
Dependency can be injected in three ways:
1. Through constructor
2. Through the setter method
3. Through the field property

In spring `@Autowired` annotation is used to info spring that it will need to inject this dependency. Spring will then search in the application context for the object. 

The dependency we ask spring to inject has to be a spring managed component/Bean

[Message controller](https://github.com/burpeeman/spring-boot-dependency-injection/commit/18accb4465717911d9022dc20d34d451f0d2eddf#diff-01fbd1a7cb50449754a6add36dd8fc9f0d99f2ffa0c0729fa9d6b2d061ed76ff) : here we added the annotation to the Message interface to inform spring it will need to provide dependency injection. This is an example for constructor based dependency injection. 

[Commit](https://github.com/burpeeman/spring-boot-dependency-injection/commit/18accb4465717911d9022dc20d34d451f0d2eddf) Here we have created two classes which implement the Message interface and both these classes have been marked with `@Component` annotation, meaning these will be spring managed components.

In the MessageController class, even though we have created dependency of Message interface, the concrete implementations of that interface are annotated with `@Components` because spring components can only be concreate classes and not interfaces. It will be decided at run-time which implementation of Message interface will be injected by spring.

We have created dependency on Message interface in the MessageController and not on the concreate class because ideally we create dependencies to interfaces and not to concrete class(this is due to design specification. If we wanted to, we can create dependency on concrete classes also). This is also as per Dependency Inversion and open/close principle of SOLID principles.

#### Ways to decide which implementation will be injected at run-time ####
1. `@Qualifers`: This annotation is used to decide which implementation will of the dependency will have to be injected. 

#### [commit](https://github.com/burpeeman/spring-boot-dependency-injection/commit/84aee3d2cd3dc4c953cbb295617b28e25590cdd6) ####
In this commit, Greeting service has 2 implementations so we have to define which impl will be injected in GreetingController class. `@Qualifer` informs which implementation has to be added. Qualifer is the name of the impl class.

In this commit both the impl have a name defined along with the `@Components` which is the name by which these Beans will be refered to in spring framework. If we are creating a Qualifer, this will be the Bean name defined with the `@Components`.

2. `@Primary`: If there is no Qualifier or both the impls of an interface or if 2 impls have the same bean name. The impl marked with `@Primary` will get picked up. In the above commit, both impls of Greetings interface have the same bean name. Since one is marked as @Primary, it will get picked up.

###Note:### @Qualifer takes precedence over @Primary

3. `@Profile`: We can create profiles for each impl and the active profile is picked up. As in the above both impls of the Greetings interface have profiles and the active profile is marked in the application.properties file.
One of the profiles can also be marked as the default so in case there is no active profile, the default profile is picked.

### Spring framework configuration ###
The spring beans can be configured in 3 ways
1. XML config
2. Java based config
3. Java annotations

#### Spring bean annotations: #### there are 5 annotations which can be used to configure a class as a bean.
1. @Component
2. @Controller
3. @Service
4. @Respository
5. @RestController

These are class level annotations to define a bean. These classes are detected `Component Scan` and once detected, an instance is created of this class and brought in the spring context.

`@Component` is the parent parent annotation and the rest are child annotations. However, functionally there is not much difference between the child annotations.

All annotations can be used inter - changeably and are mostly used to define the intent of that class.

Together these annotations are called `spring stereotypes`

### ComponentScan ###
Scans for classes which have been marked by the spring stereoType annotations. ComponentScan is a feature of spring framework and not spring boot. We have to configure the packages where ComponentScan will scan for beans. By default, springBoot has configured ComponentScan to check for beans in package which the class with @SpringBootApplication annotation is present. It will also check in all sub-packages in this package.

We can configure the ComponentScan to check in other packages. In [commit](https://github.com/burpeeman/spring-boot-dependency-injection/commit/ea742b70bf62fa1d420ec96db4a415d13506c683) the main class with the `@SpringBootApplication` annotation we have created another annotation `@ComponentScan` and passed all the packages where ComponentScan should scan for Beans.

### External Properties ###
Defined a `.properties` file under resources folder with key-value pair. Under javaConfig file define `@PropertySource` annotation and passed the `classpath:fileName` as a string. This will add the .properties file under resources to the classPath in the .jar file and load the values in the spring context.

In the message Bean created as part of commit, Added the `@Value` annotation and passed the key from the key-value pair in the .properties file created. During run-time, spring will replace this key with the actual value from the .properties file.

This is a spring framework concept and not spring boot concept.

For spring boot, there is a default `.properties` file `application.properites` under the resources directory. This file is by default added as to the classPath and we need not pass the file name along with the `@PropertySource` annotation.

### Profiles ###
We define profiles which have set of configurations which can be used for different env. For eg. if we are connecting to a database and we have different username/password for different env(Dev, QA), we can set profiles for each env and add the configs there. Based on the env, the profile and its configs will get picked up.

Naming convention for profile .properties files: `application-<envName>-.properties`

Also we can add default configs in the `application.properties` file and also set which profile can get picked up under spring 'spring.profiles.active'.

[Commit](https://github.com/burpeeman/spring-boot-dependency-injection/commit/54f267f12ac3d0ed2eccdb3f357b82b2cd95dd96)
In this commit, removed the previous `message.properties` file and also removed the `@PropertySource` annotation. Added 2 profiles files and getting the message from there. Defined the active profile in the `application.properties` file.