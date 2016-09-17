1.__final variable:__  
>__final variable is nothing but constant, it cannot be changed once initialized.__  

```java
 class ipod{
  final int MAX_VOLUME = 10;
  public void volume(){
   MAX_VOLUME = 8;
  }
 public static void main(String args[]){
  ipod me = new ipod;
  me.volume();
  }
 }
```
This will give a compilation error.  
*Good practice to have final variables in all caps.*   
*If a blank final variable is declared, it has to be defined in the constructor.*  

2.__final method:__  
>__A final method cannot be overridden.__  

Example:  
```java
 class ipod{
  final void name(){
  System.out.println("Brand : Apple");
  }
 }
 class shuffle extends ipod{
  void name(){
   System.out.println("Brand : Orange");
  }
 public void static main(String args[]){
  shuffle giga = new shuffle();
  giga.name();
 }
 }
```
Will give compilation error.  

3.__final class:__  
>__A new class cannot extend a final class.__  

__final keyword:__  
* constructor cannot be declared as final.  
* local final variable must be initialized during declaration.  
* all variables declared in interface are by default final.  
* if method parameters are declared final, then it cannot be changed.  
* __final__, __finally__, __finalize__ are 3 different terms.  

__finally__ is used in exception handling.  
__finalize__ is a method called by JVM during garbage collection.  

