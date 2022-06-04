# Spring boot project
## Created this project to understand the concepts of dependency injection


### SOLID principles: https://www.freecodecamp.org/news/solid-principles-explained-in-plain-english/ ###

### Spring context
Also called application context. It is a type of spring IOC container. **What is a Spring IOC container?** The container is responsible for instanciating objects, configuring their dependencies and managing their entire lifecycle. 
The spring IOC container indetifies which objects to manage by annotations, xml config files and java code.

**Types of spring IOC containers**
1. BeanFactory
2. ApplicationContext or spring context

These are two interfaces. The applicationContext extends the BeanFactory interface. The applicationContext provides more functionality than the BeanFactory container like annotation support.
  
**Supporting documents to understand the topic further:**
1. https://www.geeksforgeeks.org/spring-ioc-container/
2. https://www.baeldung.com/spring-application-context

### [Commit](https://github.com/burpeeman/spring-boot-dependency-injection/commit/d0598bc0f479cf78c6a4f8de8cbe31cce9b8b58b)

Added a simple controller with the @controller annotation in this commit.

The SpringApplication's run method will provide the instance of the applicationContext. Demonstrated getting an object of the MySampleController class without creating an oject of it. The oject was created by the applicationContext, we just asked for the reference from the applicationContext.

Also printed the implementation of the applicationContext we are using in this commit(There are 3 types of applicationContexts as explained in the docs above)

### Dependency Injection ###

Intro: https://www.freecodecamp.org/news/a-quick-intro-to-dependency-injection-what-it-is-and-when-to-use-it-7578c84fa88f/

In Dependency Injection, the creation of object is not the responsible of the class who has the dependency on another class. In spring, dependency is managed by the spring framework and it creates the dependency object and injects the dependency at run-time. 

#### Types of Dependency Injection ####
Dependency can be injected in three ways:
1. Through construtor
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

2. `@Primary`: If there is no Qualifer or both the impls of a interface or if 2 impls have the same bean name. The impl marked with `@Primary` will get picked up. In the above commit, both impls of Greetings interface have the same bean name. Since one is marked as @Primary, it will get picked up.

#### Note: #### @Qualifer takes presedence over @Primary

3. `@Profile`: We can create profiles for each impl and the active profile is picked up. As in the above both impls of the Greetings interface have profiles and the active profile is marked in the application.properties file.
One of the profiles can also be marked as the default so in case there is no active profile, the default porfile is picked.