# General
* Inserting null key or null in a ConcurrentHashMap will throw a NullPointerException.

# Deque

* Deque is an important interface for the exam. To answer the questions, you must remember that a **Deque can act as a Queue as well as a Stack**. 
* Based on this fact, you can deduce the following:
  
1. Since Queue is a FIFO structure (First In First Out i.e. add to the end and remove from the front), it has methods offer(e)/add(e)(for adding an element to the end or tail) and poll()/remove()(for removing an element from the front or head) for this purpose.  Note that offer and add are similar while poll and remove are similar.  

2. Since Stack is a LIFO structure (Last In First Out i.e. add to the front and remove from the front), it provides methods push(e) and pop() for this purpose, where push adds to the front and pop removes from the front.  

* Besides the above methods, Deque also has variations of the above methods. But it is easy to figure out what they do:  

* pollFirst()/pollLast() - poll is a Queue method. Therefore pollFirst and pollLast will remove elements from the front and from the end respectively.
* removeFirst()/removeLast() - These are Deque specific methods. They will remove elements from the front and from the end respectively. These methods differ from pollFirst/pollLast only in that they throw an exception if this deque is empty.  
* offerFirst(e)/offerLast(e) - offer is a Queue method. Therefore offerFirst and offerLast will add elements to the front and to the end respectively.
* addFirst(e)/addLast(e) - add is a Queue method. Therefore addFirst and addLast will add elements to the front and to the end respectively.  
* peek(), peekFirst(): return the first element from the front of the queue but does not remove it from the queue. 
* peekLast() : returns the last element from the end of the queue but does not remove it from the queue. 
* element(): retrieves, but does not remove, the head of the queue represented by this deque (in other words, the first element of this deque). 

This method differs from peek only in that it throws an exception if this deque is empty.  Notice that there is no pushFirst(e) and pushLast(e).  

You may wonder why there are multiple methods for the same thing such as offer(e) and add(e). Well, they are not exactly same. add(e) throws an exception if the element cannot be added to the queue because of lack of capacity, while offer(e) does not. There are similar differences in other methods but they are not too important for the exam.

<pre>
Deque&lt;Integer> d = new ArrayDeque<>();         
d.push(1);        // 1      
d.offerLast(2);   // 1, 2       
d.push(3);        // 3, 1, 2 
d.peekFirst();    // 3, 1, 2 (no change)     
d.removeLast();   // 3, 1      
d.pop();          // 1
System.out.println(d); // Ans: 1
</pre>

# Collections

## Generics: extends vs super

* PECS - **P**roducer **e**xtends, **C**onsumer **s**uper
* If you are only pulling items from a generic collection, it is a producer and you should use extends;
* If you are only stuffing items in, it is a consumer and you should use super. 
* If you do both with the same collection, you shouldn’t use either extends or super.

<pre>
class GrandParent {
}

class Parent extends GrandParent {
}

class Child extends Parent {
}

public class Test {

    public static void main(String[] args) {

    }

    public void do1(List &lt;? super Parent> dataList) { // consumer - stuffing items - accepts either Parent or Child
        // dataList.add(new GrandParent()); // not allowed
        dataList.add(new Parent());
        dataList.add(new Child());
    }

    public void do2(List &lt;? extends Parent> dataList) { // producer - pulling items - accepts either Parent or GrandParent.
        
        Parent p = dataList.get(0);
        GrandParent g = dataList.get(0);
        // Child c = dataList.get(0); // not allowed
    }
}
</pre>

## toArray
<pre>
var values = new ArrayList<String>();
String[] sa = values.toArray();
</pre>

* values.toArray(); will return an Object[]. 
* You cannot assign it to sa, which is of type String[], without a cast.  
* List has two toArray methods.  
1. Object[] toArray()     : Returns an array containing all of the elements in this list in proper sequence (from first to last element).  
2. <T> T[] toArray(T[] a) : Returns an array containing all of the elements in this list in proper sequence (from first to last element); the runtime type of the returned array is that of the specified array. 
* If the list fits in the specified array, it is returned therein. Otherwise, a new array is allocated with the runtime type of the specified array and the size of this list  Thus, the argument to this method can be an array with length 0 (but not null) 

<pre>
String[] sa = values.toArray(new String[0]); //valid, sa will be assigned a new array of Strings containing all the elements of the array pointed to by values. 
</pre>

<pre>
String[] temp = null; 
String[] sa = values.toArray(temp); //will compile but will throw NullPointerException
</pre>

## Map.merge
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
