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
