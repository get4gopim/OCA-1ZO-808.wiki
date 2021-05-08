## Lambda

### forEach

* It will alow only consumer
* For Map it will allow only BiConsumer<K, V>
* inside consumer we can do post/pre increment or decrement.
* inside consumer we can assign value
* but we can't return since consumer won't return anything.

<pre>
List<Integer> names = Arrays.asList(1, 2, 3); 
names.forEach(x->x=x+1); // Allowed
names.forEach(x->x += 1); // Allowed
names.forEach(x-> x++ ); // Allowed
names.forEach(x-> x*x); // Not Allowed
names.forEach(System.out::println); // Allowed
</pre>