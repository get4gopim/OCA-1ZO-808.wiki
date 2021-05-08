# Collections

## Arrays.sort
* Arrays.sort - will take only arrays not List.   `<T> Arrays.sort ( T[] a, Comparator<? super T> c )`
* and Collections.sort will take only List.       `<T> Collections.sort ( List<T> list, Comparator<? super T> c) `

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

## Collectors.groupingBy
* Collectors.groupingBy expects all keys to be non-null.

* IF the collection's object is not implemented comparable interface compareTo method, then if we try to sort the collection it will throw ClassCastException.
<pre>
List<Book> books = getBooksList();

// class com.example.data.Movie cannot be cast to class java.lang.Comparable
books.stream().sorted().forEach(b->System.out.println(b.getIsbn())); 
</pre>

* This applies to `Collections.sort(movies);` as well

## Generics

![](https://github.com/get4gopim/OCA-1ZO-808/blob/main/wiki_generics.jpeg)
