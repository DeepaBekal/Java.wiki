#OOP: Objects & Classes#
### OOP stands for Object Oriented Programming.
## Object  
>__Object have state and behavior__  
Software Objects are similar to real world objects. Like real world objects have state and behavior associated with them.

For example: 

A ipod has State: ON, OFF, Volume, Previous, Next (In software these become the variables)
A Computer has Behavior: Turn On, Turn off, goToPrevious, goToNext, increaseVolume, decreaseVolume, playPauseStop (In software these become the methods)

So Objects in software has variables and methods. Variables are accessible to users through methods. By hiding the internal state/variable and exposing the interaction to the variable through behavior/methods , is an important aspect of OOP. By doing this the internal complexity in order perform certain actions remains hidden but performing the action is available to the user.

By bringing together state & behavior or variable & methods which defines an object has various benefits:
* Modularity :Each object can be defined and its source code can be maintained independently and exclusively of the other objects. And can be reused across the system. 
* Information hiding: By exposing only the interaction part through methods, so the actual internal implementation remains hidden from the outside world.
* Code re-use: The available objects can be used to build complex systems.
* Plug-gable & ease of debugging : If an object is problematic , it can be removed and some other object which fits in can be used very much similar to real world situation when a part of a computer say ear phones are not working, replace the ear phones rather than discarding the ipod.

## Class
>__Classes are like blue print or a pattern of similar objects.__  
There may be many ipods all of the same make and model, all of them made from a same blue print or pattern and has same components. 

So, your ipod is an instance of (copy of) class of object called as ipod (blueprint/pattern).

Example:
```java
    Class ipod {
    boolean onOff = true;
    int volume = 5;
    int trackNo = 0;
    boolean play = true;

    void turnOnOff(boolean state){
        onOff= state;
    }

    void volIncDec(int vol){
        volume = vol;
    }

    void track(int trk){
        trackNo= trk;
    }

    void playPause(boolean pp){
        play = pp;
    }

    void printIpod(){
        System.out.println("ipod is "+onOff+" volume is: "+vol+" track number is: "+trk+"State is: "+play);
    }
    }
```
Once a class is defined like shown above, copy of/instance of this class can be created i.e., Object.
```java
    class myipod {
    public static void main(Strings[] args){
    ipod blue = new ipod();
    blue.turnOnOff(true);
    blue.volIncDec(5);
    blue.track(3);
    blue.play(true);
    blue.printIpod();
    }
    }
```
Output:

ipod is true volume is: 5 track number is: 3 State is: true



