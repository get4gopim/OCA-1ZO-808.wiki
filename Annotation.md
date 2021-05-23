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
    String name() default "Udayan"; // should not use = operator to define default value. default = "Udayan" is wrong.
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

* @Target is not Repeatable annotation, therefore it can appear only once.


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

* The order of values for the elements is not important.
* When @Target annotation is not specified in the definition, it will be assumed that this annotation is applicable to all places where annotations can be used.
* You cannot omit the name of any element, if you are specifying values for more than one element. So, you must write value="value" instead of just "value".
* At the same time, when annotation contains only one element that is named as `value` then you con omit the name when it is used.
* Attribute value **cannot be assigned as null**. This applies to both default and normal names.
<pre>
@Retention(RetentionPolicy.CLASS)
public @interface Rating {
    int value();
}

@Rating(44)
public class Test {
    
}
</pre>
* When params is defined as a String[] (array). So, you can either use a single string such as used in this option or a String array such as `params="index"` or `params={"index1", "whatever"}` or even `params={}`.  Value and depth elements have default values so, the value for these elements can be omitted.
* When you assign multiple values to array it must be surrounded with parenthesis {"", ""}

<pre>
@DebugInfo(date = "2019", params = "index")

@DebugInfo(params={"index"}, date="01/01/2019")
</pre>

* @Deprecated can be used on several things. Its target can be a CONSTRUCTOR, FIELD, LOCAL_VARIABLE, METHOD, PACKAGE, MODULE, PARAMETER,TYPE.
* @Deprecated annotation has 2 attributes: 'since' and 'forRemoval'. Default value of 'since' is empty string "" and  default value of 'forRemoval' is false.
* Compiler doesn't issue any warning for codes tagged with @Deprecated annotation. Usage of deprecated methods in calling class or @Overrideed method will give warning by compiler.

* @Override can only be used on instance methods.
* When **base class constructor is @Deprecated** then sub class constructor will give warnings. To avoid that sub class constructor can be annotated with @SuppressWarnings("deprecation").

### SuppressWarnings

* @SuppressWarnings({"deprecation", "removal"}) - use this to remove both deprecated and removal warnings.
* @SuppressWarnings("all") - no meaning, only these are allowed: **unchecked, deprecation, and removal**

Although you can pass any string value to the SuppressWarnings annotation (unrecognized values are ignored), the Java specification mandates only three values - **unchecked, deprecation, and removal**. Different compilers and IDEs may support other values in addition to these three.  There is no rule that says the value "all" has to supress all warnings (although a compiler or an IDE may do that upon seeing this value.)

* Compiler generates the "unchecked or unsafe operations" warning when it notices the possibility of a **collection getting corrupt due to insertion of incompatible elements**. 

<pre>
static void doElements(List l) {     
       l.add("string"); // Compiler warning
       System.out.println(l.get(0)); // No warning while accessing elements in non-generic list.
}
</pre>
* In the given code, since the variable l uses a raw List, the compiler cannot know what kind of elements this list is supposed to contain. So, when you try to add a String to it, the compiler thinks that this might corrupt the list and generates a warning. If you are sure that it is ok to add strings to this list, you can apply @SuppressWarnings("unchecked") to the method to suppress this warning.

### Apply @SuppressWarnings("rawtypes") 
* The "rawtypes" warning is issued when you use a parameterized class without a type parameter. 
* For example, 

`List al = new ArrayList();` 

Here, List and ArrayList are parameterized classes and you should specify the type parameter in the declaration and instantiation 
i.e. `List<String> al = new ArrayList<>();`  The "unchecked" warning is issued where a compiler is not able to check the type safety of the operation. For example: 
 
<pre>
List al = new ArrayList(); // rawtypes warning here
al.add(""); // unchecked warning here
</pre>

### Allowed Annotation
* While using applying annotation to lambda parameter, the type of the parameter must also be present.
* Lamda input params can be annotated, one can be annotated and other can be normal.
<pre>
@Retention(value=RUNTIME) 
@Target(value={TYPE_USE,TYPE_PARAMETER}) 
public @interface NonNull {     
}

@NonNull String str = ""; // instance or class fields

var str = (@NonNull String) ""; // variable declaration

Function<Integer, String> f = ( @NonNull Integer val ) -> Integer.toHexString(val); // lamda

Function<Integer, String> f = ( @NonNull var val ) -> Integer.toHexString(val); // lamda with type inference

BinaryOperator<Integer> bin = ( @DebugInfo("lambda") var a, var b)-> a+b; // one variable can be annotated and other can be normal

BinaryOperator<Integer> bin = ( @DebugInfo("lambda") Integer a, Integer b)-> a+b; 

BinaryOperator<Integer> bin = ( @DebugInfo("lambda1") Integer a, @DebugInfo("lambda1") Integer b)-> a+b;

var str = "Hello"+ (@Interned String) "World";

@Target(value= { ElementType.TYPE_USE, ElementType.TYPE_PARAMETER })
@interface Meals { // It can be applied to a field, method parameter, or method return type.

}

@Interned Account acct = new Account();

Account acct = new @Interned Account();

</pre>

### NOT Allowed Annotation
<pre>
Function<Integer, String> f = ( Integer @NonNull val ) -> Integer.toHexString(val);

Function<Integer, String> f = ( var @NonNull val ) -> Integer.toHexString(val);

Function<Integer, String> f = ( @NonNull val ) -> Integer.toHexString(val);

BinaryOperator<Integer> bin = @DebugInfo("lambda")( a, b)-> a+b;

BinaryOperator<Integer> bin = ( @DebugInfo("lambda") var a, Integer b)-> a+b; // because you cannot mix var and explicit types in lambda.


var str = "Hello"+ (@Interned) "World";

Account acct = @Interned new Account();
</pre>

### @SafeVarargs

* This is to suppress possible heap pollution warnings.

@SafeVarargs annotation can be applied to **methods and constructors** only it causes error if:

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

## @Repeatable
<pre>
@interface Meals { // container annotation
    Meal[] value(); // must be named as value()
    String course() default "maincourse"; // must have default values
} 

@Repeatable(Meals.class) 
@interface Meal { // 
    int id() default 0; 
    String name(); 
}
</pre>
* The value of the @Repeatable meta-annotation, in parentheses, is the type of the container annotation that the Java compiler generates to store repeating annotations.  
* Containing annotation type must have a value element with an array type. In this case The name of the Meal[] array should be named as `value`, **not with any other name.**
* The component type of the array type must be the repeatable annotation type.  It is possible to use **other elements in the container annotation but they must have default values**.

<pre>
@Meals(value={@Meal(name="sandwich"), @Meal(name="fries") }, course="starter")
public void display() {

}


@Meal(name="sandwich")  
@Meal(name="fries")
public void display() {

}


@Meal(id=1, name="fries") 
@Meal(name="fries")
public void display() {

}

@Meal(id=1, name="fries") 
@Meal(name="fries")
public void display() {

}

@Meal(name="fries")
@Meals(value={@Meal(name="sandwich"), @Meal(name="fries") }, course="starter") // when you combine both container and normal annotation, you can have this combination only once. You can't define another @Meal in this combination, it will cause compilation error.
public void display() {

}

@Meal(name="fries")
@Meal(name="fries")
@Meals(value={@Meal(name="sandwich"), @Meal(name="fries") }, course="starter") // Not Allowed since two @Meal found with @Meals it should be one @Meal with @Meals
public void display() {

}
</pre>
