# Inheritance
>__New class is derived from existing class. New derived class can inherit variables and methods from base class if declared as public or protected in base class.__  


Different kind of objects can have certain common features common in between them.
Coming to the example of ipod, there can be Classic, Shuffle, Nano, Touch ipods which share the characteristics of ipod. These ipods share common features and added new features to each one of them.

So Classic, Shuffle, Nano , Touch can be subclass of ipod, which will inherit/contain same variables & methods and in addition to this can have variables, methods which make them unique.

Inheritance is a compile-time mechanism. A subclass can have only 1 direct super class. And a superclass can have unlimited subclasses. This is because Java does not support multiple inheritance. By using the keyword *__extends__* subclass can inherit from superclass.
```java
    class Shuffle extends ipod {
        /*contains code for uniqueness of class Shuffle*/
    }  
```
Inheritance allows a class to use properties and methods of another class.  
The derived class is called a sub class and the base class is called as super class.  
The sub class inherits all members and methods of super class which are public or protected. But sub class cannot inherit member or methods of super class if declared as private. Private instance variables of super class can only be accessed by sub class only through public methods of super class.  
Example:  
```java
    class ipod{
      String name;  //variable is not private , so can be accessed by sub class directly
      private int ID;  //private variables, can be accessed by sub class only through public methods
      private String playList;  //private variables, can be accessed by sub class only through public methods
      private RandomGenerator rgen = new RandomGenerator();

      public void setPlayList(String b){  //public method setter to access private variable
        playList = b;
      }
      public String getPlayList(){  //public method getter to access private variable
        return playList;
      }
      public int getID(){      //read-only variable ID, getter public method
        ID = 100*(rgen.nextInt(1,99));
        return ID;
      }
      public void printIt(){
        System.out.println("ipod name: "+name);
        System.out.println("ipod id: "+ID);
        System.out.println("ipod play list: "+playList);
      }
    }

    class advanceipod extends ipod{
     int songCount;
     public void advanceprintIt(){
       System.out.println("ipod name is: "+name);  //public variable of super class directly accessible from sub class
       System.out.println("ipod id is: "+getID()); //private variable of super class access via public method
       System.out.println("ipod play list is: "+getPlayList());  //private variable of super class access via public method
       System.out.println("ipod song count is: "+songCount);  //unique variable of the sub class     
     }
    }

    public class myipod{
      public static void main(String args[]){
       advanceipod nano = new advanceipod();
       nano.name ="Dewy";
       nano.setPlayList("Rock");
       nano.songCount=100;
       nano.advanceprintIt();
      }
    }  
```
Output:  
ipod name is: Dewy  
ipod id is: 8900  
ipod play list is: Rock  
ipod song count is: 100  

Hence a sub class inherits all the variables and methods of the super class. And when variables and methods are private, it cannot be inherited by the sub class. Private variables can be accessed directly in its own class. For a sub class to access private variables of super class through public method as shown in the example.  

*Note: The sub class cannot inherit variables or methods of super class , if the variables or methods with same name as of the super class is defined in sub class , which will lead to overriding and sub class method definition is executed.*  

____  

__Types of Inheritance__  

*__1.Single Inheritance__*  

When a class B extends another class A, then it is called as Single Inheritance. Class A is the super class/base class/ parent class and Class B is sub class/ derived class/ child class.  

*__2.Multiple Inheritance__(NOT supported in Java)*  

When a class is extending more than one base class it is called as Multiple Inheritance. The problem with Multiple Inheritance is that the Derived class has to manage dependency on two base classes.  

Multiple Inheritance is rarely used in software projects, it leads to complications in the hierarchy. Java, C#, SmallTalk do NOT support Multiple Inheritance. C++ supports Multiple Inheritance.  

*__3.Multilevel Inheritance__*  

When Class C is derived from Class B, and Class B is derived from Class A, it is called as Multilevel Inheritance.  
The Object of Class C can access public methods of Class B as well as Class A.  
Example: Class nano extends Class Shuffle and Class shuffle extends Class ipod. Now the object of Class nano inherits public variables and methods of ipod and shuffle.  

*__4.Hierarchical Inheritance__*  

When a class B, C, D is derived from class A, it is called as Hierarchical Inheritance. That is a super class having multiple sub classes.  

*__5.Hybrid Inheritance__*  

Hybrid inheritance is a combination of *Single* and *Multiple* Inheritance.  
*Java does NOT support hybrid inheritance by using just classes. But Java does support hybrid inheritance using interfaces.*  
As we know single inheritance is supported in Java, but not multiple inheritance. And by definition Hybrid inheritance is combination of single and multiple inheritance. Since one class cannot extend more than one class, hybrid inheritance can be achieved by interfaces. Java allows implementation of multiple interfaces by a single class.  

Example:  

```java
    interface ipod1
    {
     public void ipodA();
    }
    interface shuffle extends ipod1
    {
     public void shuffleB();
    }
    interface nano extends ipod1
    {
     public void nanoC();
    }
    class touch implements shuffle, nano
    {
    public void ipodA()
    {
         System.out.println("ipodA");
    }
    public void shuffleB()
    {
         System.out.println("shuffleB");
    }
    public void nanoC()
    {
         System.out.println("nanoC");
    }
    public static void main(String args[])
    {
         touch obj1= new touch();
         obj1.ipodA();
         obj1.shuffleB();
         obj1.nanoC();
     }
    }  
```
Output:  
ipodA  
shuffleB  
nanoC     

So in this example interface shuffle and nano extend interface ipod1. Class touch extends interface shuffle and nano. In this way hybrid inheritance can be achieved. Single inheritance ipod1 with 2 sub interface shuffle and nano. Multiple inheritance with class touch implementing two interfaces shuffle and nano.  
Eventhough class touch did not implement interface ipod1, it has to define ipodA method since shuffle and nano extend ipod1 interface.