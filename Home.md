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

## JDBC Basics

* All column / row index starts with 1 (NOT 0)
* Method createStatement is overloaded:

1. createStatement()
2. createStatement​(int resultSetType, int resultSetConcurrency)
3. createStatement​(int resultSetType, int resultSetConcurrency, int resultSetHoldability)

* There are 3 ResultSet types: TYPE_FORWARD_ONLY, TYPE_SCROLL_INSENSITIVE and TYPE_SCROLL_SENSITIVE.
* ResultSet concur types: CONCUR_READ_ONLY and CONCUR_UPDATABLE.
* Please note: there is no need to invoke `con.commit();` method as by default Connection object is in auto-commit mode.

* Please note, If the cursor is at insert row and refreshRow() or updateRow() or deleteRow() method is called, then SQLException is thrown.
* A JDBC drive must provide implementation for Driver, Statement, PreparedStatement, CallableStatement, ResultSet and Connection interfaces.
* Starting with JDBC 4, there is no need to manually load the driver class. For JDBC 3 drivers, java.lang.Class.forName method is used to load the driver class.

* Table Rows

| ID  | FIRST  | LAST  | SALARY   
|---|---|---|---|
| 101  | John  | Smith  | 12000  |  
| 102 | Sean  | Smith  | 15000  |  
| 103  | Regina  | Williams   | 15500  | 
| 104 |  Natasha | George | 14600 |
| 105 | Gui | Amy | 14600 |

### absolute vs relative

* rs.absolute(2) -> Move 2nd Row
* rs.relative(2) -> Move 2 records forward from the current position
* rs.absolute(-1) -> Move to the last Row
* rs.relative (-3) -> Move 3 records backwards from the current position
* rs.afterLast() -> Move end of the result set after last row
* rs.beforeFirst() -> Move front of the result set before first row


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

## Concurrency

* `new CyclicBarrier(2, match);` means 2 threads must call await() so that Cyclic Barrier is tripped and barrier action is executed, this means run() method of thread referred by match is invoked and this will print expected output on to the console. 

* `Executors.newSingleThreadExecutor();` creates an Executor that uses a single worker thread. 
When `es.shutdown();` is not invoked, the program won't be terminated.

### AtomicInteger

* AtomicInteger overrides toString() method hence when ai is passed to println method, its value is printed.


`ai.addAndGet(1)` first adds 1 (10+1) and returns 11. 'ai' also prints 11. 

`ai.getAndAdd(1)` first returns 10 and then adds 1. 

`ai.getAndIncrement()` first returns 10 and then adds 1. 

`ai.incrementAndGet()` increments the value by 1 (10+1) and returns 11. 

`ai.incrementAndGet(1)` causes compilation failure. 

`ai.get()` returns the current value of ai. 

### ForkJoinPool
* RecursiveTask is used to define tasks which returns a value 
* where as RecursiveAction is used to define tasks that don't return a value.
* As RecursiveAction and RecursiveTask extend from ForkJoinTask, hence their instances can also be passed to the invoke method.
* After invoking fork() on 1st subtask, it is necessary to invoke join() on 1st subtask and compute() on 2nd subtask.
* The order of execution of calling join() and compute() on divided subtasks is important in a fork/join framework. 
* First invoke compute() on 2nd subtask and then join() on 1st subtask.

## Enum
* Java enums cannot extend from another class or enum but an enum can implement interfaces.
* All java enums implicitly extend from <u>java.lang.Enum</u> class.
* The natural order for enum elements is the sequence in which they are defined.

## Stream
* IntStream.range(int start, int end) => start is inclusive and end is exclusive and incremental step is 1. So, stream consists of value from 1 to 9 and these values are printed by forEach method.

## Annotation
To create an annotation, use "@interface"

@Retention has value attribute of RetentionPolicy type and enum RetentionPolicy has 3 constants:

- RetentionPolicy.SOURCE : Only for the source file but discarded by the compiler

- RetentionPolicy.CLASS: Available in the .class file but not to the VM [default behavior]

- RetentionPolicy.RUNTIME: Available in the .class file and also to the VM, so that annotations can be read reflectively

<pre>
@Target(ElementType.TYPE)
@Retention(RetentionPolicy.CLASS)
public @interface Rating {
    String name() default "Udayan";
    int value() default 40;
}

@Rating(3)
interface Printable {
    void print(String msg);
}

@Rating(44)
public class Test {
    public static void main(String[] args) {
        var arr = Test.class.getAnnotationsByType(Rating.class);
        System.out.println(arr[0].value());
    }
}

Output: 44
</pre>

@Target has value attribute of ElementType[] type and enum ElementType has 11 constants:

* ElementType.TYPE

* ElementType.FIELD

* ElementType.METHOD

* ElementType.PARAMETER

* ElementType.CONSTRUCTOR

* ElementType.LOCAL_VARIABLE

* ElementType.ANNOTATION_TYPE

* ElementType.PACKAGE

* ElementType.TYPE_PARAMETER

* ElementType.TYPE_USE

* ElementType.MODULE

---
* Type of attribute could be of following:
<pre>
    primitive, String, java.lang.Class, Enum, Annotation, an array of all the previous type.
</pre>

* `@Repeatable(ChessRules.class)` annotation indicates that containing annotation type is ChessRules, so repeating @ChessRule annotations is stored in an @ChessRules annotation.
* @Deprecated annotation has 2 attributes: 'since' and 'forRemoval'. Default value of 'since' is empty string "" and  default value of 'forRemoval' is false.
* Compiler doesn't issue any warning for codes tagged with @Deprecated annotation. Usage of deprecated methods in calling class or @Overrideed method will give warning by compiler.
* @SuppressWarnings({"deprecation", "removal"}) - use this to remove both deprecated and removal warnings.

### @SafeVarargs

@SafeVarargs annotation can be applied to methods and constructors only it causes error if:

- If it is applied to a fixed arity method/constructor
<pre>@SafeVarargs public Test(String msg) {}</pre>
- If it is applied to a variable arity method that is neither static nor final nor private
<pre>@SafeVarargs public void greet(String... msg) {}</pre>

Rest are all allowed:
<pre>
public class Test {
    @SafeVarargs Test(String... strings) {} //Line n1  - constructor  

    @SafeVarargs private void print(String... strings) {} //Line n4 - private instance method

    @SafeVarargs public static void log(String... msg) {} //Line n3 - static method

    @SafeVarargs final Integer sum(Integer... integers) {return null;} //Line n5 - final instance method
}
</pre>

## Localization / Resource Bundle
* There are no setCountry(...) and setLanguage(...) methods defined in Locale class.

* Locale class has 3 public overloaded constructors:
<pre>
Locale(String language)

Locale(String language, String country)

Locale(String language, String country, String variant)
</pre>
Passing blank string is OK and Locale objects are successfully created.

Locale loc = new Locale ("", "", ""); // OK

* Format of resource bundle properties file is:
<pre>
key1=value1
key2=value2
</pre>
> * There must be a newline between 2 pairs of key and value. Colon(:) and Semicolon(;) are not used as separators.
> * Even if value has space in between, double quotes are not used.

* ListResourceBundle has one abstract method: `abstract protected Object[][] getContents();`.
All the concrete sub classes of ListResourceBundle must override this method.

* As all the resource bundles have same key(s), the search order for matching resource bundle is:
<pre>

1. com.udayankhattry.ocp.MyResourceBundle_en_US [1st: Complete, en_US]. 

2. com.udayankhattry.ocp.MyResourceBundle_en [2nd: Only language, en]. 

3. com.udayankhattry.ocp.MyResourceBundle_fr_IT [3rd: Complete Default Locale, fr_IT]. 

4. com.udayankhattry.ocp.MyResourceBundle_fr [4th: Language of Default Locale, fr]. 

5. com.udayankhattry.ocp.MyResourceBundle [5th: ResourceBundle's name without language or country].

If search reaches the 5th step and no matching resource bundle is found, then MissingResourceException is thrown at runtime.

</pre>

