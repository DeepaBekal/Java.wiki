### Usage of super:  

* super.variable_name   
* super()    
* super.method_name   

1.__super.variable_name:__  
>__Refers to the variable of super class.__  

```java
 class ipod{
  int gen = 1;
 }
 
 class shuffle extends ipod{
  int gen = 2;
  void printGen(){
   System.out.println("parent gen is "+super.gen);
   System.out.println("child gen is "+gen);
  }
  public static void main(String args[]){
   shuffle pink = new shuffle(); 
   pink.printGen();
  }
 }
```
Output:  
parent gen is 1  
child gen is 2  

2.__super():__  
>__To invoke constructor of parent class.__  

```java
 class ipod{
  public ipod(){
   System.out.println("Constructor of super class");
  }
 }
 
 class shuffle extends ipod{
  public shuffle(){
   super();                            //if not added by user, compiler adds it by default
   System.out.println("Constructor of sub class");    
  }
  public static void main(String args[]){
   shuffle pink = new shuffle(); 
  }
 }
```
Output:  
Constructor of super class  
Constructor of sub class  

*While adding super() in sub class constructor super() should be the first statement otherwise it will lead to compilation error. Parameterized constructor of super class can also be called in sub class constructor by super(argument).*  

3.__super.method_name:__  
>__To call the overridden method of super class from sub class method.__  

```java
 class ipod{
  public void display(){
   System.out.println("Overridden method of super class");
  }
 }
 
 class shuffle extends ipod{
  public void display(){
   System.out.println("Overriding method of sub class");    
  }
  public void get(){
   super.display();
  }
  public static void main(String args[]){
   shuffle pink = new shuffle(); 
   pink.display();
   pink.get();
  }
 }
```
Output:  
Overriding method of sub class   
Overridden method of super class  
*If the method of super class in not overridden then no need to use super while calling the method from sub class.*  

 

