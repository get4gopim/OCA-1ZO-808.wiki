# Collections

## List Methods

* `of` method Provides a convenient way to create unmodifiable lists/sets.
*  Thus, an attempt to add/remove/sort their elements will cause an java.lang.UnsupportedOperationException to be thrown at runtime.
* The of methods accept either an array or multiple individual parameters. If you pass it a collection, it will be treated as a regular object i.e. it will return a list/set containing the same collection object instead of returning a list/set containing the objects that the passed collection contains.

<pre>
Collection<Number> col = new HashSet<>();
col.add(1);

List<Collection<Number>> list1 = List.of(col); // List of collection
List<Number> list2 = List.copyOf(col); // List of numbers
</pre>

* The `copyOf`, on the other hand, accepts only a Collection. It iterates through the passed Collection and adds all the elements of that Collection in the returned list/set.

* `Arrays.asList' method will allow to replaceAll(unary operator) and sort functions. But an attempt to add/remove their elements will cause an java.lang.UnsupportedOperationException.

## java.lang.Comparable<T> interface
* int compareTo(T o);

## java.util.Comparator<T> interface
* int compare(T o1, T o2);