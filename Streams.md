## Lambda
<pre>
int a; 
String b; 
Doer d = (a,  b)->b.substring(0, a); 
</pre>
* This will not compile because a and b are already defined. Remember that the parameter specification of a lambda expression does not create a new scope. The parameter names in the lambda expression exist in the same scope as the method or the block in which the lambda expression is created.

## Streams

* forEach, count, toArray, reduce, collect, findFirst, findAny, anyMatch, allMatch, sum, min, max, average etc. are considered as terminal operations.
* allMatch, noneMatch, anyMatch, findFirst, and findAny are short-circuiting terminal operations. This means, the given predicate will not be executed for each element of the stream if the result can be determined by testing an element in the beginning itself.

* allMatch, anyMatch and nonMatch will take predicate as input to evaluate the stream elements.

* Once the terminal operation is complete, all the elements of the stream are considered as used. Any attempt to use the stream again causes IllegalStateException.

* findFirst - Returns an Optional describing the first element of this stream, or an empty Optional if the stream is empty. If the stream has no encounter order, then any element may be returned.

* findAny - Returns an Optional describing some element of the stream, or an empty Optional if the stream is empty.

   The behavior of this operation is explicitly nondeterministic; it is free to select any element in the stream. 

   This is to allow for maximal performance in parallel operations; the cost is that multiple invocations on the same source may not return the same result. (If a stable result is desired, use findFirst() instead.)

* anyMatch - Returns whether any elements of this stream match the provided predicate. May not evaluate the predicate on all elements if not necessary for determining the result. **If the stream is empty then false** is returned and the predicate is not evaluated.

* nonMatch - Returns whether no elements of this stream match the provided predicate. May not evaluate the predicate on all elements if not necessary for determining the result. **If the stream is empty then true** is returned and the predicate is not evaluated.

* allMatch - Returns whether all elements of this stream match the provided predicate. May not evaluate the predicate on all elements if not necessary for determining the result. **If the stream is empty then true** is returned and the predicate is not evaluated.


### count 

##### API Note:

* Returns the count of elements in this stream. 

An implementation may choose to not execute the stream pipeline (either sequentially or in parallel) if it is capable of computing the count directly from the stream source. In such cases no source elements will be traversed and no intermediate operations will be evaluated. Behavioral parameters with side-effects, which are strongly discouraged except for harmless cases such as debugging, may be affected. For example, consider the following stream:
 
     List<String> l = Arrays.asList("A", "B", "C", "D");
     long count = l.stream().peek(System.out::println).count();
 
The number of elements covered by the stream source, a List, is known and the intermediate operation, peek, does not inject into or remove elements from the stream (as may be the case for flatMap or filter operations). Thus the count is the size of the List and there is no need to execute the pipeline and, as a side-effect, print out the list elements.

* map stream can be operated via entryKeySet() or values() set.

## Stream.sorted()
* It has two flavours - with parameter Comparator and without.
* Returns a stream consisting of the elements of this stream, sorted according to natural order. 
* If the elements of this stream are not Comparable, a *java.lang.ClassCastException* may be thrown when the terminal operation is executed.


## Peak
* peek(Consumer) is an intermediate function.
* Streams are lazily evaluated, which means for finite streams, if terminal operations such as: forEach, toArray, reduce, collect, sum, min, max, average etc. are not present, the given stream pipeline is not evaluated and hence peek() method doesn't do anything.

## Collectors.toMap
* Returns a Collector that accumulates elements into a Map whose keys and values are the result of applying the provided mapping functions to the input elements.
* If the mapped keys contain duplicates (according to Object.equals(Object)), an IllegalStateException is thrown when the collection operation is performed. 
* If the mapped keys might have duplicates, use toMap(Function, Function, BinaryOperator) instead.
* There are no guarantees on the type, mutability, serializability, or thread-safety of the Map returned.

var mapBooks = books.stream()
                .collect(Collectors.toMap((b->b.getTitle()), b->b.getPrice()));

## Collectors.partitioningBy

* Returns a Collector which partitions the input elements according to a Predicate, and organizes them into a Map<Boolean, List<T>>. 
* The returned Map always contains mappings for both false and true keys. There are no guarantees on the type, mutability, serializability, or thread-safety of the Map or List returned.

`Map<Boolean, List<Integer>> map = IntStream.rangeClosed(10, 15).boxed().collect(Collectors.partitioningBy(x -> x % 2 == 0));`

Result: `{false=[11, 13, 15], true=[10, 12, 14]}`

## Functional Interfaces - only one method
* A functional interface is an interface that contains exactly one abstract method. 
* It may contain zero or more default methods and/or static methods in addition to the abstract method. Because a functional interface contains exactly one abstract method, you can omit the name of that method when you implement it using a lambda expression.
### Pre Defined Functional Interfaces 

* Supplier - T get();
* DoubleSupplier - getAsDouble(); - similarly BooleanSupplier, LongSupplier, IntSupplier follows

* Consumer - void accept(T t);
* BiConsumer - void accept(T t, U u);
* DoubleConsumer - void accept(double value) - similarly LongConsumer, IntConsumer follows

* Predicate - boolean test(T t);
* BiPredicate - test(T t, U u);
* DoublePredicate - boolean test(double value); - similarly LongPredicate, IntPredicate follows

* UnaryOperator - identity(); - similarly Double, Int, LongUnaryOperator

* BinaryOperator - similarly Double, Int, LongBinaryOperator - applyAsDouble, applyAsInt, applyAsLong
<pre>
double applyAsDouble(double left, double right);
</pre>

## Collectors
* mapping and filtering method always accepts two params:
1. mapper – a function to be applied to the input elements
1. downstream – a collector which will accept mapped values

* partitioningBy and groupingBy will accept either one param or two param with collector downstream.

<pre>
List &lt;Employee> roster = List.of(new Employee("", LocalDate.of(1982, 8, 13)),
                new Employee("", LocalDate.of(1988, 5, 19)));

       Predicate&lt;Employee> predicate = (Employee e) -> e.bday.isBefore(IsoChronology.INSTANCE.date(1989, 1, 1));

       TreeSet&lt;String> ts = roster.stream()
                .collect(Collectors.partitioningBy(predicate))
               .get(true)
               .stream()
               .map(x -> x.name)
               .collect(Collectors.toCollection(TreeSet::new));

        Map&lt;Boolean, List&lt;Employee>> s2 = roster.stream().collect(Collectors.partitioningBy(predicate));
        Map&lt;Boolean, Set&lt;Employee>> s3 = roster.stream().collect(Collectors.partitioningBy(predicate, Collectors.toSet()));
        Map&lt;Boolean, Set&lt;String>> s13 = roster.stream().collect(Collectors.partitioningBy(predicate, 
                Collectors.mapping(Employee::getName, Collectors.toSet()) ));
        Map&lt;Boolean, Long> s1 = roster.stream().collect(Collectors.partitioningBy(predicate, Collectors.counting()));

        Map&lt;String, List&lt;Employee>> s4 = roster.stream().collect(Collectors.groupingBy(b -> b.name));
        Map&lt;String, Set&lt;Employee>> s5 = roster.stream().collect(Collectors.groupingBy(b -> b.name, Collectors.toSet()));
        Map&lt;String, Set&lt;String>> s12 = roster.stream().collect(Collectors.groupingBy(b -> b.getName(), 
                Collectors.mapping(Employee::getName, Collectors.toSet()) ));

        // find Employee with highest salary for each nieighbourHood.
        Map&lt;String, Optional&lt;Emp>> result1 = roaster.stream()
                .collect(Collectors.groupingBy(Emp::getNeighborhood,
                        Collectors.maxBy( Comparator.comparing(Emp::getSalary) )));

        // another variant of above
        Map&lt;String, Optional&lt;Emp>> result = roaster.stream()
                .collect(Collectors.groupingBy(Emp::getNeighborhood,
                        Collectors.maxBy( (x,y) ->  x.getSalary() - y.getSalary() )));

        List&lt;String> s6 = roster.stream().collect(Collectors.mapping(b -> b.name, Collectors.toList()));

        Map&lt;String, LocalDate> s7 = roster.stream().collect(Collectors.toMap(x -> x.name, x -> x.bday));

        List&lt;Employee> s8 = roster.stream().collect(Collectors.filtering(predicate, Collectors.toList()));
        Set&lt;String> s10 = roster.stream()
                .collect( Collectors.filtering( predicate, Collectors.mapping(Employee::getName, Collectors.toSet()) ) );
        List&lt;Employee> s9 = roster.stream().filter(predicate).collect(Collectors.toList());

       String str = roster.stream().filter(predicate).map(x -> x.name).collect(Collectors.joining());

</pre>