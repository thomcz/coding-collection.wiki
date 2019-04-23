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