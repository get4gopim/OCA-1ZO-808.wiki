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
<pre>
class Game{ }
class Cricket extends Game{ }
class Instrument{ }
class Guitar extends Instrument{ }

interface Player<E>{ void play(E e); }
interface GamePlayer<E extends Game> extends Player<E>{ }
interface MusicPlayer<E extends Instrument> extends Player{ }

class Bowler implements Player<Guitar> {
    @Override
    public void play(Guitar guitar) { }
}

class Bowler1 implements GamePlayer<Game> {
    @Override
    public void play(Game game) { }
}

class Batsman implements GamePlayer<Cricket> {
    @Override
    public void play(Cricket cricket) { }
}

class MidiPlayer implements MusicPlayer<Instrument> {
    @Override
    public void play(Object o) { }
}

class MidiPlayer1 implements MusicPlayer {
    @Override
    public void play(Object o) { }
}

</pre>