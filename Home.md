# Welcome to the OCA-1ZO-808 wiki!

## Operator Precendence
![Operator Precendence](https://qphs.fs.quoracdn.net/main-qimg-0755200da1dbafd34d3b0909ec3a2369-c)

## Modifiers
* **static** and **fina**l are valid modifiers for both member field and method declarations within a class. 
* **transient** and **volatile** modifiers are only valid for member field declarations. 
* **abstract** and **native** are only valid for member methods.
* a class declaration can have only **final**, **abstract** and **public** as modifiers, unless it is a _nested class_, in which case, it can be declared **private** or  **protected** as well.
* Within a method, a local variable may be declared as **final**.

## String intern
 1. Java maintains a pool of strings, which is initially empty, but is filled gradually as and when the program uses constant strings. All literal strings and string-valued constant expressions go into this pool. Strings in this pool are said to be "interned". For example, in the given code, "OCP Java 11" is a string literal and thefore goes into this interned pool of string. But new String(examName); is neither a String literal nor a string-valued constant expression (constant expressions that returns a string such as "hello"+" world"), and therefore, it creates a new String object outside this string pool.  
2. When the intern method is invoked on a String reference, if the pool already contains a string equal to this String object as determined by the equals(Object) method, then the string from the pool is returned. Otherwise, a new String object containing the same characters is added to the pool and a reference to this String object is returned.

## String.replace
1. replace(char oldChar, char newChar) method returns the same String object if both the parameters are same, i.e. if there is no change. Thus, "String" == "String".replace('g', 'g') will return true. 
2. replace(CharSequence oldSeq,  CharSequence newSeq) method returns a new String object even if there is no change after replacement. Thus, "String" == "String".replace("g", "g") will return false.

## switch case acceptable types:
 `byte, short, char, int, Byte, Short, Character, Integer`

 `String, or an enum`

## char
* The final primitive data type to look at is char. Also called a character, char is a **16-bit unsigned integer** representing a **Unicode-encoded character**. Its range is from **0 to 65,535**. It won't accept negative integers.

## float
* variable assignment for float may not require 'f' at the end if the value is absolute.
* capital letter 'F' also allowed at the end.

<pre>
float f1 = 10;
float f2 = 10.0; // not allowed it is considered as double if we don't have 'f' at the end.
float f3 = -123;
        
double d1 = 10;
double d2 = 10.0;
double d3 = -123;
</pre>

* We can compare float with (short, byte, char, int). it becomes float during comparsion.
<pre>
int i = 10; // short, byte, char will give the same result when compared with float (i == f). ie., 10.0
float f = 10.0f;

if (i == f) System.out.println(true); // true since i converted to 10.0
else System.out.println(false); // false only if variable f = 10.5f then conversion 10.0 == 10.5 becomes false
</pre>

## Constructor
* When a programmer does not define ANY constructor, the compiler inserts one automatically, the **access modifier** of which is same as that of the class.

## Rule of Covariant Returns 
* An overriding method (i.e. a sub class's method) is allowed to return a sub-type of the type returned by the overridden method (i.e. super class's method).  
* So, first check whether the return type of the overriding method is a subtype. For example, if the overridden method returns List, the overriding method can return ArrayList but not Object.  
* Next, you need to check the type specification of generic types. This is a bit complicated. To determine this, you must remember the following hierarchy of subtypes. Assuming that S is a sub type of T and <<< means "is a subtype of", here are the two hierarchies:  
* Hierarchy 1 : A<S> <<< A<? extends S> <<< A<? extends T> 

Example: Since Integer is a subtype of Number, List<Integer> is a subtype of List<? extends Integer> and List<? extends Integer> is a subtype of List<? extends Number>. Thus, if an overridden method returns List<? extends Integer>, the overriding method can return List<Integer> but not List<Number> or List<? extends Number>. 
  
* Hierarchy 2 : A<T> <<< A<? super T> <<< A<? super S> 

Example: List<Number> is a subtype of List<? super Number> and List<? super Number> is a subtype of List<? super Integer> Thus, if an overridden method returns List<? super Number>, the overriding method can return List<Number> but not List<Integer> or List<? super Integer>.   
* It is important to understand that List<Integer> is not a subtype of List<Number> even though Integer is a subtype of Number.

## Classes and Objects
* Top-level class can use only two access modifiers [public and default(don't specify anything)]. private and protected cannot be used.
<pre>
class M {
}

public class N { // class cannot be private or protected modifiers
}
</pre>

* Order of execution
* Static and instance blocks will execute on the order it is defined.
<pre>
class Base {

    {
        System.out.println("1"); // 1
    }

    Base() {
        System.out.println("2"); // 2
        Base();                  // 2.1
    }

    void Base() {
        System.out.println("3");
    }
}

class Derived extends Base {
    int id = 2000;

    {
        System.out.println("4"); // 4
    }

    Derived() {
        System.out.println("5"); // 5
    }

    void Base() {
        System.out.println("6"); // 3
    }
}

public class Test {
    public static void main(String[] args) {
        Base base = new Derived();
    }
}

Ans: 
1
2
6
4
5 
</pre>

## Char
* default char assignment on instance variable would be empty space. When you convert this char variable to int it will be displayed as 0.
<pre>
char c1; // assume c1 is instance variable without any declaration. default empty space.

System.out.println((int) new Test().c1); // print this c1 and convert to int will be 0.
</pre>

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

### Try With Resources
* A try-with-resources statement can have catch as well as finally blocks **but does not require either**. For example, the following is a valid try-with-resources statement:  

<pre>
Resourse r1  = //get an AutoCloseable object 
try(r1){   
    //do something with r1 
} 
//no catch, no finally here
</pre>

* The auto-closeable variables defined in the try-with-resources statement are implicitly final. Thus, they cannot be reassigned.

* The type of the resource must be specified in the try itself. Since Java 9 - it now allows you to use a variable declared before the try statement in the try-with-resource block as long as it is final or effectively final.

<pre>
Statement stmt = null; 
Connection c = DriverManager.getConnection("jdbc:derby://localhost:1527/sample", "app", "app"); 
try(stmt = c.createStatement();) { // It will not compile, it should be either :  try(Statement stmt = c.createStatement())
                                   // Statement stmt = c.createStatement();    try(stmt) { ... }
      
}
</pre>

* whatever resource is specified in the try with resources block should be closed as soon as the try block ends (i.e. before the control goes to the catch or the finally block) irrespective of what happens in the try block.
* Thus, close() method will be invoked on all resources specified in the try with resource block even through the try block encounters an exception. 
* In this case, three resources have been specified - d1, d2, and d3 (d1 is not instantiated in the try with resource block, but that is ok) and so, the close() method will be invoked on d3, d2, and d1 (in that order).
* Resources are closed in the reverse order of their declaration in the try clause (or creation, if they are created in the try clause).
* Closeable extends AutoCloseable. (both are interfaces). AutoCloseable is parent.
* e.getSuppressed():  other than try wiht resources this will be empty only.

### Exceptions
* Catch clause for more specific exceptions (i.e. a SubClassException) should come before the catch clause for more general exceptions ( i.e. a SuperClassException). Failure to do so results in a compiler error as the more specific exception is unreachable.
* Remember that most of the I/O operations (such as opening a stream on a file, reading or writing from/to a file) throw IOException and this code does not handle IOException.  FileNotFoundException is a subclass of IOException.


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
* this keyword can be used to refer static variables only in non-static methods.
* this keyword can't be used inside static methods.
<pre>
public class Test {

    static int si = 10;

    public static void main(String args[]) {
        new TestClass();
        System.out.println(this.si); // not allowed
    }

    public Test() {
        System.out.println(this);
        System.out.println(this.si); // allowed
    }

    public String toString() {
        return "" + this.si; // allowed
    }
}
</pre>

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
<strike>This applies for class-class inheritance. This doesn't apply for interface-class inheritance. </strike>

* The static method of subclass cannot hide the instance method of superclass. (Instance method cannot override static methods).
* Super class static method can be invoked using its references (even null reference will work). Since static methods cannot be overridden, so actual CLASS containing static method will be invoked.
* Interface Static method may be invoked on containing interface class only, it cannot be invoked using it references.
* Top level class can't be declared as static. But inner class can be declared.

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

* It can be overridden.
* An interface in java can override the default method of super type with abstract modifier.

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

* Rule 1: When a class implements several interfaces that define the same default methods, we must explicitly provide an implementation for the methods.

<pre>
interface Alarm {
    default String turnAlarmOn() {
        return "Turning the alarm on.";
    }
    
    default String turnAlarmOff() {
        return "Turning the alarm off.";
    }
}
interface Vehicle {
    default String turnAlarmOn() {
        return "Turning the vehicle alarm on.";
    }
    
    default String turnAlarmOff() {
        return "Turning the vehicle alarm off.";
    }
}

class Car implements Vehicle, Alarm {
    //  the code simply won't compile, as there's a conflict caused by multiple interface inheritance
}

class Car implements Vehicle, Alarm {
    @Override
    public String turnAlarmOn() {
         return Vehicle.super.turnAlarmOn() + " " + Alarm.super.turnAlarmOn(); //  possible to make the Car class use both sets of default methods
    }
    
    @Override
    public String turnAlarmOff() {
        return Vehicle.super.turnAlarmOff() + " " + Alarm.super.turnAlarmOff();
    }
}
</pre>

* Rule 2: When a class implements a interface that extends another interface which define the same default methods, then immediate interface's default method will be invoked.
<pre>
interface Alarm {
    default String turnAlarmOn() {
        return "Turning the alarm on.";
    }

    default String turnAlarmOff() {
        return "Turning the alarm off.";
    }
}

interface Vehicle extends Alarm {
    default String turnAlarmOn() {
        return "Turning the vehicle alarm on.";
    }

    default String turnAlarmOff() {
        return "Turning the vehicle alarm off.";
    }
}

class Car implements Vehicle, Alarm {

}

public class TestClass {
    public static void main(String[] args) {
        Alarm a = new Car();
        System.out.println(a.turnAlarmOn());
    }
}
</pre>

## StringBuilder
* StringBuilder class doesn't override equals(Object) method. So Object version is invoked, when `sb.equals` called.
* To set the initial capacity:

<pre>
StringBuilder sb = new StringBuilder(100); // option 1

StringBuilder sb = new StringBuilder(); 
sb.ensureCapacity(100); // option 2
<pre>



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


***


# Java 11 (IZ0-819-J)

## Variable Type Inference

* var is not a keyword so it can be used as variable name.
<pre>
   var var = 10; // allowed
</pre>

* var is not allowed in method return type and method parameters
<pre>
  public var add(var param1, var param2) { }   // not allowed
</pre>

* var is not allowed for class instance variable and static variables. But it is allowed inside method. final keyword can be used along with var type inside method.
<pre>
public class Test {

    var count = 0; // not allowed
    static var max = 0; // not allowed

    public static void main(String[] args) throws Exception {
        final var count = 0; // allowed
    }
}
</pre>

* var can be used for Objects too.
<pre>
   var list = new ArrayList<String>(); // arrayList class with String TYPED.
   var list = new ArrayList<>(); // empty <> operator will lead arrayList class with Object TYPED.
</pre>

## Stream
* IntStream.range(int start, int end) => start is inclusive and end is exclusive and incremental step is 1. So, stream consists of value from 1 to 9 and these values are printed by forEach method.




