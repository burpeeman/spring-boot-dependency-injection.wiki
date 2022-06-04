# Spring boot project
## Created this project to understand the concepts of dependency injection


SOLID principles: https://www.freecodecamp.org/news/solid-principles-explained-in-plain-english/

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