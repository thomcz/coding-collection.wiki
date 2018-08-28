# Important
- [Java is pass-by-value!](http://javadude.com/articles/passbyvalue.htm)
- [volatile vs static variables](http://stackoverflow.com/a/12193970)
- [what does serialization of an object mean?](http://stackoverflow.com/a/447920)
- [nested classes](http://docs.oracle.com/javase/tutorial/java/javaOO/nested.html)
- [visibility and access of member](http://docs.oracle.com/javase/tutorial/java/javaOO/accesscontrol.html)

# Generics
## Generics (Java) vs. Templates (C++)
Generics are defined by erasure meaning the following examples have the same byte code:
``` 
List<String> w = new ArrayList<>();
String s = w.get(0);

List w = new ArrayList();
String s = (String) w.get(0);
```
Templates are defined by expansion meaning each of the following creates a new copy of the code:
```
List<Integer> u; ...
List<Number> v; ...
List<String> w; ...
```

## Wildcards
`List<? extends T>` 
- ? is subtype of T
- Get elements out of List, but cannot put elements into List, because another element of subtyp of T can already be in List

`List<? super T>` 
- ? is supertype of T
- Put elements into List, but cannot get elements ou of List

**Get/Put Principle**
- use extends if you always get elements out of a list
- use super if you always put elements into a list
- use neither of them if you do both 

Bounded Type Variable
- always indicated by the keyword `extends`
```
// means T is bound by Comparable<T> and T must implement that interface
public static <T extends Comparable<T>> T max(Collection<T> coll) {
    T candidate = coll.iterator().next();
    for (T elt : coll) {
        if (candidate.compareTo(elt) < 0) candidate = elt;
    }
    return candidate;
}
```

# Coding
- [how to implement singelton pattern in Java?](http://www.drdobbs.com/jvm/creating-and-destroying-java-objects-par/208403883?pgno=3)
- [Class Builder pattern](https://jlordiales.me/2012/12/13/the-builder-pattern-in-practice/)
- [Remove boilerplate code with Lombok](https://projectlombok.org/)
- [Why use Stringbuilder](https://stackoverflow.com/a/5234160)
- [Difference between HashMap, LinkedHashMap and TreeMap](https://stackoverflow.com/a/2889800)
- [Infinite Streams](http://www.baeldung.com/java-inifinite-streams)

  - **HashMap** makes absolutely no guarantees about the iteration order. It can (and will) even change completely when new elements are added.
  - **TreeMap** will iterate according to the "natural ordering" of the keys according to their compareTo() method (or an externally supplied Comparator). Additionally, it implements the SortedMap interface, which contains methods that depend on this sort order.
  - **LinkedHashMap** will iterate in the order in which the entries were put into the map
- Adding duplicate to set:
  - In the case of **HashMap**, it replaces the old value with the new one.
  - In the case of **HashSet**, the item isn't inserted.




