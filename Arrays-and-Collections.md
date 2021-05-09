# Collections

# Map.merge
* key – key with which the resulting value is to be associated
* value – the non-null value to be merged with the existing value associated with the key or, if no existing value or a null value is associated with the key, to be associated with the key
* remappingFunction – the remapping function to recompute a value if present. (BiFunction)

<pre>
        Map<String, Integer> map1 = new HashMap<>();
        map1.put("a", 1);
        map1.put("b", 1);
        map1.merge("b", 1, (i1, i2) -> i1 + i2);
        map1.merge("c", 3, (i1, i2) -> i1 + i2);
        System.out.println(map1); // Output: {a=1, b=2, c=3}
</pre>

## Arrays.sort
* Arrays.sort - will take only arrays not List.   `<T> Arrays.sort ( T[] a, Comparator<? super T> c )`
* and Collections.sort will take only List.       `<T> Collections.sort ( List<T> list, Comparator<? super T> c) `

* If the second parameter to sort(List<T> list,  **Comparator**<? super T> c) is null, the elements' **natural ordering is used** for comparing them. (There is no NullPointerException.)  
* Natural ordering means that the sort method will make use of java.lang.Comparable interface and will call compareTo method on the objects stored in the collection.
* The second parameter (in sort method) is null, every object in the collection must be of a class that implements Comparable interface (which is true in this case), and further, all objects in the collection should be comparable with each other i.e. the implementation of the compareTo method of each class should be able to compare objects of that class with objects of other classes present in the collection. * The implementation of compareTo methods of String, Integer, and Double classes are not compatible with each other and they throw ClassCastException when an object of one class is compared with an object of another class.

<pre>
Object[] sa = {100, 100.0, "100"};
Arrays.sort(sa, null); // unrelated object sort will cause classCastException
//Collections.sort(Arrays.asList(sa), null);
System.out.println(sa[0] + " " + sa[1] + " " + sa[2]); // classCastException
</pre>

## List Methods

* `of` method Provides a convenient way to create unmodifiable lists/sets.
* The `of` and `copyOf` methods **do not support null elements**. Thus, a **NullPointerException will be thrown**.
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
