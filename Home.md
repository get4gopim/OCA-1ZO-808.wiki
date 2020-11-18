# Welcome to the OCA-1ZO-808 wiki!

## Overriding Rules:

**Override Function**
> In this case suppose a parent and child class both have same name of function with own definition. But which function will execute it depends on object type not on reference type on run time.

**_2 rules related to return types of overriding method:_**
* If return type of overridden method is of primitive type, then overriding method should use same primitive type.
* If return type of overridden method is of reference type, then overriding method can use same reference type or its sub-type (also known as covariant return type).

**Override Variable**
> Variables are resolved at compile-time, methods are resolved at run-time.

**Override Constructor**
> If the constructor is overridden in derived class, Base class constructor will be called implicitly.

Subclass overrides the methods of superclass but it hides the variables of superclass. There is no rules related to hiding (type and access modifier can be changed).

## Exception Rules:

#### Override Function

**If the superclass method does not declare an exception**
> If the superclass method does not declare an exception, subclass overridden method cannot declare the checked exception but it can declare unchecked exception.

**If the superclass method declares an exception**
> If the superclass method declares an exception, subclass overridden method can declare <u>same, subclass exception or no exception<u> but cannot declare parent exception.

#### Override Constructor

If the base class constructor throws checked exception, then derived class constructor should capture the same or parent exception. Since the base constructor will be called implicitly.

#### multi-catch syntax
* Multi catch exceptions are not related to each other in multi-level inheritance, hence this multi-catch syntax is valid.
* Order of exceptions in multi-catch syntax doesn't matter.
<pre>
catch(IOException | SQLException ex) { }
catch(SQLException | IOException ex) { }
</pre>

## this
this keyword can be used to refer static variables as well.

## static
> For invoking static fields, object is not needed, therefore even if interface reference refers to null, accessing its variables via null reference  doesn't throw NullPoionterException. This applies to both interface and super class.

<pre>
interface Super {
    String name = "SUPER"; // Implicitly public, static and final
}

public static void main(String[] args) {
    Sub sub = null;
    System.out.println(sub.name); // Valid
}
</pre>

* Static and non-static methods with same signature are not allowed in one scope and this causes conflict (compilation error will occur).
This applies for class-class inheritance. This doesn't apply for interface-class inheritance. 
* The static method of subclass cannot hide the instance method of superclass. (Instance method cannot override static methods).
* Super class static method can be invoked using its references (even null reference will work). Since static methods cannot be overridden, so actual CLASS containing static method will be invoked.
* Interface Static method may be invoked on containing interface class only, it cannot be invoked using it references.

<pre>
class M {
    public void main(String[] args) { 
        System.out.println("M");
    }
}
 
class N extends M {
    public static void main(String[] args) { // Compilation Error
        new M().main(args); 
    }
}
</pre>

## arrays
arrays are objects. 
`Counter [] arr = new Counter[2];`

## casting
If choice is between implicit casting and variable arguments, then implicit casting takes precedence because variable arguments syntax was added in Java 5 version.

m('A'); is tagged to m(int) as 'A' is char literal and implicitly casted to int.

m('A', 'B'); is tagged to m(int, int) as 'A' and 'B' are char literals and implicitly casted to int.

## interface - static methods
Static method may be invoked on containing interface class only.
It can't be overridden. It can't be invoked by its subclass.

[public final] static variables defined in interface can be accessed from its sub class.

## interface - default methods
It can be overridden.

An interface in java can override the default method of super type with abstract modifier.

<pre>
interface X1 {
    default void print() {
        System.out.println("X1");
    }
}

interface X2 extends X1 {
    void print();
}
</pre>

## StringBuilder
StringBuilder class doesn't override equals(Object) method. So Object version is invoked, when `sb.equals` called.

## 2D Array
int[][] arr = new int[0][];
First array size initialization is mandatory, without giving 2nd array size the code will compile. While accessing it will throw run time error.

## main() Method
Valid Main Methods:
* public static void main(String [] args) {}
* static public void main(String [] args) {}
* public static final void main(String... args) {}


## Variable arguments (char... args)
If choice is between implicit casting and variable arguments, then implicit casting takes precedence because variable arguments syntax was added in Java 5 version.
