## Enum
* Enum constructors are implicitly private, even though you can provide private access modifier but it will be redundant.
* Using 'public' or 'protected' for enum constructors is not allowed.
* Java enums cannot extend from another class or enum but an enum can implement interfaces.
* All java enums implicitly extend from <u>java.lang.Enum</u> class.
* The natural order for enum elements is the sequence in which they are defined.
* Enum constructor is invoked once for every constant.

<pre>
enum Flags {
    TRUE, FALSE;
 
    Flags() {
        System.out.println("HELLO");
    }
}
 
public class Test {
    public static void main(String[] args) {
        Flags flags = Flags.TRUE;
    }
}

Ans: HELLO is printed twice
</pre>

* Enum constant list must be the first item in an enum.

<pre>
public enum TrafficLight {

    private String message; 

    GREEN("go"), AMBER("slow"), RED("stop"); // Enum constants should be in first line

    TrafficLight(String message) {
        this.message = message;
    }

    public String getMessage() {
        return message;
    }
}
</pre>

* Two different enum can't be compared using == operator. This causes compilation error.

`TrafficLight.GREEN == Flags.TRUE`

* Every enum extends from java.lang.Enum class and it contains clone method which is protected in Enum class so it cannot be accessed outside. It causes compilation error.
