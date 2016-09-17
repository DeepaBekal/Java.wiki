# Encapsulation  
>*Dictionary encapsulate = enclose in a capsule*  
>__Encapsulation simply means encapsulating information or details or knowledge within an object.__  

Encapsulation is also called as __*Information Hiding*__.  
The whole idea behind Encapsulation is to hide the implementation details from its users.  

*How Encapsulation works?*  
* Data and implementation details are encapsulated in an object, so object acts like a black box to the outside world by hiding the implementation details but exhibits certain behavior.  
* Users of the object will only be concerned with the behavior of the object.  
* Behavior of object is exposed in the form of methods.  
* Exposed object behavior in the form of methods, acts as interface of the object.

*How to achieve Encapsulation?*  

1. Make instance variables protected.  
2. Create public accessible methods, use these methods from within the calling code.  
3. Use JavaBeans naming convention getters/setters. Eg. setID,getID  

*When a instance variable is made private, it can only be accessed from within the same class. No outside member can access private instance variable. To facilitate setting or getting values of the private instance variable, public methods getters/setters can be defined to access the private variables through public methods. Thus making the private variables and the implementation hidden for outside classes, this way information hiding or Encapsulation is achieved.*

Example:  
```Java
    public class ipod{
      private String name;
      private int ID;
      private RandomGenerator rgen = new RandomGenerator();

      public void setName(String a){
      name = a;
      }
      public String getName(){
      return name;
      }
      public int getID(){      
      ID = 100*(rgen.nextInt(1,99));
      return ID;
      }
    }

    public myipod{
      public void static main(String args[]){
       ipod shuffle = new ipod();
       shuffle.setName("Daisy");
       System.out.println("My ipod name is "+shuffle.getName()+" and ID is "+shuffle.getID());
       }
    }
```
Output:  
My ipod name is Daisy and ID is 800  

So in the above mentioned example name & ID are private instance variables and can be accessed only via setName(), getName(), getID public methods. But the inside implementation of the methods remain hidden. It can be well understood by getID method, while generating the ID, no outside class other than the same class will know the internal implementation of generating the ID.

__Advantages of Encapsulation__  

1. Improves maintainability, flexibility, re-usability : The internal implementation of public methods can be changed or improved or enhanced any time without disturbing the external accessibility, without breaking the classes which uses the code.  
2. According to the application needs fields can be made read-only or write-only. By defining only setter methods write-only can be implemented, similarly by defining getter methods  read-only can be implemented.  
3. Implementation stays hidden from the user.
