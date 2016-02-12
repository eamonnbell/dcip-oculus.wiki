# From Python to Java

- http://fpl.cs.depaul.edu/jriely/java4python/
- http://home.wlu.edu/~lambertk/pythontojava/
- [Java for Python Programmers](http://interactivepython.org/courselib/static/java4python/Java4Python.html#why-learn-another-programming-language)

## Import statements 

> You can think of the import statement in Java as working a little bit like the from module import xxx statement in Python. However, behind the scenes the two statements actually do very different things. The first important difference to understand is that the class naming system in Java is very hierarchical. The full name of the Scanner class is really java.util.Scanner [...] it is the Java class loader’s responsibility to load classes into memory, not the import statement’s.

> So, what exactly does the import statement do? What it does is tell the compiler that we are going to use a shortened version of the class’s name. In this example we are going to use the class java.util.Scanner but we can refer to it as just Scanner. We could use the java.util.Scanner class without any problem and without any import statement provided that we always referred to it by its full name.

- http://fpl.cs.depaul.edu/jriely/java4python/


## Implicit calls to `.toString()`

> The second parameter is "The temperature in C is, " + cel. Now you may be thinking to yourself that this must surely be a violation of the strong typing I have been describing to you. After all you should not be able to add together a string and a double right? You are correct, however, all java objects have a method called tostring. The tostring method acts much like the Python method __str__() and is called automatically by the compiler whenever it makes sense to convert a Java object to a string.

## Overloading constructors in Java

> To solve the problem of adding an int and a Fraction in Java we will overload both the constructor and the add function. We will overload the constructor so that if it only receives a single int it will convert the int into a Fraction. We will also overload the add method so that if it receives an int as a parameter it first construct a Fraction from that integer and then add the two Fractions together. 

Something like this:

```java
public Fraction(int num) {
    this.numerator = num;
    this.denominator = 1;
}

public Fraction add(int other) {
    return add(new Fraction(other));
}
```