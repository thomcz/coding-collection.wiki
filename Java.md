# Important
- [Java is pass-by-value!](http://javadude.com/articles/passbyvalue.htm)
- [volatile vs static variables](http://stackoverflow.com/a/12193970)
- [what does serialization of an object mean?](http://stackoverflow.com/a/447920)
- [nested classes](http://docs.oracle.com/javase/tutorial/java/javaOO/nested.html)
- [visibility and access of member](http://docs.oracle.com/javase/tutorial/java/javaOO/accesscontrol.html)
- [Generics and Collections](https://github.com/thomcz/coding-collection/wiki/Generics)
- [Streams](https://github.com/thomcz/coding-collection/wiki/Streams)
- [Java Operator Precedence](https://introcs.cs.princeton.edu/java/11precedence/)
- [Projekt Lombok boilerplate code reduction](https://blog.codecentric.de/2015/11/ausdrucksstarker-code-project-lombok/)

# Coding
- [how to implement singelton pattern in Java?](http://www.drdobbs.com/jvm/creating-and-destroying-java-objects-par/208403883?pgno=3)
- [Class Builder pattern](https://jlordiales.me/2012/12/13/the-builder-pattern-in-practice/)
- [Remove boilerplate code with Lombok](https://projectlombok.org/)
- [Why use Stringbuilder](https://stackoverflow.com/a/5234160)
- [JavaBean](https://stackoverflow.com/a/3295517) is just a standard

  - All properties private (use getters/setters)
  - A public no-argument constructor
  - Implements Serializable.

- [Difference between HashMap, LinkedHashMap and TreeMap](https://stackoverflow.com/a/2889800)
- [Infinite Streams](http://www.baeldung.com/java-inifinite-streams)

  - **HashMap** makes absolutely no guarantees about the iteration order. It can (and will) even change completely when new elements are added.
  - **TreeMap** will iterate according to the "natural ordering" of the keys according to their compareTo() method (or an externally supplied Comparator). Additionally, it implements the SortedMap interface, which contains methods that depend on this sort order.
  - **LinkedHashMap** will iterate in the order in which the entries were put into the map
- Adding duplicate to set:
  - In the case of **HashMap**, it replaces the old value with the new one.
  - In the case of **HashSet**, the item isn't inserted.
- [Java Date (java.time vs. java.util.date)](JavaDate)

- [Automating hashCode and equals with apache](https://www.oreilly.com/library/view/jakarta-commons-cookbook/059600706X/ch01s07.html)
## Static block vs. initializer block
```
static {
  System.out.println("static init block")
}

{
  System.out.println("init block")
}
```
  - static block is called once when class is loaded
    - used to init static variables
  - init block is always called on object creation
    - used for code that is shared among multiple constructors
    - is called before constructor
    - [is copied by compiler into constructor](https://stackoverflow.com/questions/2420389/static-initialization-blocks/2420404#comment22381342_2420466)





