# Polymorphism
>*Dictionary: poly = multiple, morph = change*  
  
*__Polymorphism is the ability of a method to behave differently based on the object it is acting upon.__*  

*Single interface having multiple implementations. In our example of ipod, the user interface in a ipod shuffle has up, down, right, left buttons. With the use of a single right button(interface corresponding to method) the song can be fast forwarded(defined in right button method) or next track can be played(defined in right button method). This depends on the user input type, suppose say a single click(input/argument/parameter) on right button plays the next track whereas a press & hold(input/argument/parameter) on right button fast forwards the song being played.*  

* single interface can be used to initiate different behavior  
* different behavior for different instances  
* behavior depends of different types of data used  
* objects having different internal structures can share same external interface  
* Polymorphism is extensively used in implementing inheritance

___

## Types of Polymorphism:

*1.  __Method Overloading__ or __Compile time Polymorphism__ or __Static Polymorphism__*     
*2.  __Method Overriding__ or __Run time Polymorphism__ or __Dynamic Polymorphism__*  

___  

1.  __Method Overloading__ or __Compile time Polymorphism__ or __Static Polymorphism__  

Method overloading is a feature which allows to have multiple methods with the same name and different argument list.  
Argument list can differ in terms of:  
* Number of parameters  
* Data type of parameters  
* Sequence of data type of parameters  

*Note: If 3 of the above is same between the methods and return type is different, it will give compile error, since it wont have the clarity as to which method to be called. Return type does not matter for Method Overloading. Method Overloading is an example of Static binding, where binding of method call to definition happens at compile time.*  
So when Java encounters a call to overloaded method, it calls the method whose parameters match the arguments used in the call. 

Rules of Method Overloading:  
* independent of return type (the return type alone is insufficient to distinguish two versions of a method)  
* Overloading can take place in its same class or in sub class  
* constructors can also be overloaded  
* method can have same or different return types
* It allows user to achieve compile time polymorphism.  
* Overloaded method can throw different exceptions.
* Overloaded method can have different access modifier(public / private).

Example:  

    class ipod{
   
    void myipod(String a){
    System.out.println("Color: "+a);
    }

    void myipod(String a, int b){
    System.out.println("Color: "+a+"Qty: "+b);
    }

    double myipod(String a, double b){
    System.out.println("Color: "+a+"Rating: "+b);
    return b*100;
    }
    }

    class ipodRating{
    public static void main(String args[]){
    ipod mine = new ipod();
    double rate;
    mine.myipod("silver");
    mine.myipod("black", 2);
    rate = mine.myipod("purple", 2.3); 
    System.out.println("My ipod rate: "+rate);
    }
    }

Output:    
Color: silver  
Color: black Rating: 2  
Color: purple Rating: 2.3  
My ipod rate: 230  

____


2. __Method Overriding__ or __Run time Polymorphism__ or __Dynamic Polymorphism__  

Child class(sub class) can have same name of method as that of in parent class(super class or base class), in such case the child class(sub class) overrides the parent class(super class) without even touching the source code of the parent class. The child class can have its own method implementation with the same name as of parent class, and the object of sub class implements the method implementation defined in the sub class rather than parent class. This feature is known as Method Overriding.  

Rules of Method Overriding:  
* Applies only to inherited methods  
* Object type (whether object is of child or parent class) determines which overridden method will be used at run time  
* Overriding method can have different return type  
* Overriding method must not have more restrictive access modifier  
* Abstract methods must be overridden  
* static and final methods cannot be overridden
* constructors cannot be overridden  
* It allows user to achieve run time polymorphism.  




