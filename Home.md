# Spring boot project
## Created this project to understand the concepts of dependency injection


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