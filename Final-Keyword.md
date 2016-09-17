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
*__Good practice to have final variables in all caps.__*  
*__If a blank final variable is declared, it has to be defined in the constructor.__*  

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



