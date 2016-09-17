# Constructors  

>__Block of code which allows to create an object of class.__  
 
Constructors:  
* looks like a method but they do NOT have return type.  
* should have same name as class.

*How constructors are called?*  
Whenever an object of a class is created with __new__ keyword, constructor is called.  
----  
*Note:*  
Object of a class ipod is declared :   
```java
ipod my;
```
Object of a class ipod is created :+1: ```java
ipod my = new ipod;
```
----  

Types of Constructors:  

1.__Default Constructor__: When no constructor is defined by us, Java defines one and it is not visible but present.    
```java
public volume(){    //not visible to us but created by Java
}
```

2.__No-arg Constructor__: Constructor with no argument.   
```java
 class volume{
  public volume(){
  System.out.println("no arg constructor");
 }
}
```

3.__Parameterized Constructor__: Constructor with argument.  
```java
 class volume{
  public volume(int vol){
  System.out.println("parameterized constructor");
 }
}
```