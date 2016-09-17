1.__final variable:__  
>__final variable is not but constant, it cannot be changed once initialized.__  

```java
 class ipod{
  final int maxVolume = 10;
  public void volume(){
   maxVolume = 8;
  }
 public static void main(String args[]){
  ipod me = new ipod;
  me.volume();
 }
}
```
This will give a compilation error.


