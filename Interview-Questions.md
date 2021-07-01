## Q1

Given:

<pre>
public class Book {
   private String title;
   private String genre;
   public Book(String title, String genre){
        this.title = title; this.genre = genre;
   }

   // assume getter and setter is there
}
</pre>

and the following code:

<pre>
List&lt;Book> books = //code to create the list goes here

Comparator&lt;Book> c1 =  (b1, b2)->b1.getGenre().compareTo(b2.getGenre()); //1
books.stream().sorted(c1.thenComparing(Book::getTitle)); //2
System.out.println(books);
</pre>

## Q2

What will the following code print when run?  

<pre>    
String[] sa = { "charlie", "bob", "andy", "dave" };     
var ls = Arrays.asList(sa);     
ls.sort((var a, var b) -> a.compareTo(b));     
System.out.println(sa[0] + " " + ls.get(0));
</pre>

## Q3

// var ls = new ArrayList&lt;String>(Arrays.asList(sa));

## Q4

What can be inserted in the below code to compile and run?

<pre>
//assume appropriate imports 

public class Calculator {     
    public static void main(String[] args) {         
              double principle = 100;         
              int interestrate = 5;         
              double amount = compute(principle, x -> x * interestrate);     
     }          

     // INSERT CODE HERE 

}
</pre>

## Q5

Which interface from java.util.function package should be used to refactor this code? And How ?

<pre>
interface AmountValidator {
    public boolean checkAmount(double value);
}

public class TestMain {
    public void updateBalance(double bal) {
        
        boolean isOK = new AmountValidator() {
            public boolean checkAmount(double val) {
                return val >= 0.0;
            }
        }.checkAmount(bal);

    }
}
</pre>

## Q6

Given:

<pre>
class Person {
    private String name;
    private int age;

    public Person(String name, int age) {
        this.name = name;
        this.age = age;
    }     
    
    //getters/setters not shown
}
</pre>

What will the following code print? 

<pre>

List&lt;Person> friends = Arrays.asList(new Person("Bob", 31), 
                new Person("Paul", 32), 
                new Person("John", 33));
        
double averageAge = friends.stream()
                .filter(f -> f.getAge() < 30)
                .mapToInt(f -> f.getAge())
                .average().getAsDouble();
        
System.out.println(averageAge);

</pre>
