# Spring

Uses dependancy injection
- Object or service provides dependancy for another object
- object or service is provided instead of created or searched by client
## Terminology

### Spring Container
provides infrastructure for SpringBeans to live

### BeanFactory/ApplicationContext
Bean instantiation/wiring

[**use ApplicationContext instead BeanFactory**](https://stackoverflow.com/a/243454)

### SpringBean
Object that is init/config/managed by SpringContainer

#### vs JavaBeans
must not implement serializable

may have arguments in constructor

### Injections
#### setter
```
<property name={id} value={class name}/>
```

#### constructor
```
<constructor-arg value={argument value}/>

//index i sets i-th argument of constructor 
<constructor-arg index={i} value={argument value}/>
```


#### object
```
<property name={id} ref={object id}/>/>
```

## [Scope](https://docs.spring.io/spring/docs/current/spring-framework-reference/core.html#beans-factory-scopes)
control the scope of the objects created from a particular bean definition
### singleton
(Default) Scopes a single bean definition to a single object instance for each Spring IoC container. Use for stateless beans.

### prototype
Scopes a single bean definition to any number of object instances. Use for statefull beans.

### request
Scopes a single bean definition to the lifecycle of a single HTTP request. That is, each HTTP request has its own instance of a bean created off the back of a single bean definition. Only valid in the context of a web-aware Spring ApplicationContext.

### session
Scopes a single bean definition to the lifecycle of an HTTP Session. Only valid in the context of a web-aware Spring ApplicationContext.

### application
Scopes a single bean definition to the lifecycle of a ServletContext. Only valid in the context of a web-aware Spring ApplicationContext.

### websocket
Scopes a single bean definition to the lifecycle of a WebSocket. Only valid in the context of a web-aware Spring ApplicationContext.