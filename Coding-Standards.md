Possibility to include Design Doc Assignment requirements here;
```
•  Any checklists or guides your team needs for asset creation / workflow 
(for instance colour palette reference, modelling style guide, 
Maya->Unity export checklist with which options to tick during export process, 
UI guidelines, etc etc)  
```

## C# Programming Principles
For this project, we will be using the C# coding language.

When coding, try to follow four basic principles for object-oriented programming known as **"Encapsulation, Abstraction, Inheritance, and Polymorphism"**. For the full article click [here](https://medium.com/@cancerian0684/what-are-four-basic-principles-of-object-oriented-programming-645af8b43727).


### Encapsulation
Basically means keeping variables in a script(class) set to be private(not marking it public makes it private automatically) and instead doing stuff like calling methods in the script to get or set the value of that variable when needed. 

So for example if you had a script that needed to change a value in another script. Instead of "otherscript.value = 1" you might call a function in that script in a way like "otherscript.SetValue(1);" 

### Abstraction
A class should not need to know the inner details of another in order to use it. Classes should have "interfaces" (such as the functions mentioned before) which are available for other scripts to use instead of the other scripts directly going in and touching the internal workings.

### Inheritance
You can "inherit" from classes, classes that derive from its parents can reuse code from its parent.

### Polymorphism
Code that works on the big parent class should work on the subclasses as well.



### Solid Principles
Additionally, try to follow [Solid Principles](https://en.wikipedia.org/wiki/SOLID).