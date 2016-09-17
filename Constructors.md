# Constructors  

>__Block of code which allows to create an object of class.__  

Constructors look like a method but they do NOT have return type.  

Types of Constructors:  

1. Default Constructor: When no constructor is defined by us, Java defines one and it is not visible but present.    
```java
public volume(){    //not visible to us but created by Java
}
```
2. No-arg Constructor: Constructor with no argument.   
```java
 class volume{
  public volume(){
  System.out.println("no arg constructor");
 }
}
```
3. Parameterized Constructor: Constructor with argument.  
```java
 class volume{
  public volume(int vol){
  System.out.println("parameterized constructor");
 }
}
```