# Inheritance

Different kind of objects can have certain common features common in between them.
Coming to the example of ipod, there can be Classic, Shuffle, Nano, Touch ipods which share the characteristics of ipod. These ipods share common features and added new features to each one of them.

So Classic, Shuffle, Nano , Touch can be subclass of ipod, which will inherit/contain same variables & methods and in addition to this can have variables, methods which make them unique.

A subclass can have only 1 direct super class. And a superclass can have unlimited subclasses. By using the keyword __"extends"__ subclass can inherit from superclass.

    class Shuffle __extends__ ipod {
        /*contains code for uniqueness of class Shuffle*/
    }