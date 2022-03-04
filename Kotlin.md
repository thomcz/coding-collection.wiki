# Kotlin
## Literature
[Head First Kotlin](https://www.oreilly.com/library/view/head-first-kotlin/9781491996683/)
## Variables

```var x = 5```
- Compiler creates Int object with value 5
- Compiler assignes reference to Int object to variable x
- compiler can infer variable type

### Basic Types

#### Integers
- Int, Byte, Short, Long
- ```var x = 1``` creates Int
- ```var x = 1L``` creates Long
- ```var x: Byte = 1``` creates Byte

#### Floating points
- Float, Double
- ```var x = 1.0``` creates Double
- ```var x = 1.0F``` create Float

#### Boleans
```var isBarking = true```

#### Characters and String

- ```var letter = 'c'```
- ```var name = "frodo"```
- String Templates
  - ```var x = 42;   var value = "Value of x is $x"```
  - use properties: ```var value ="my array has the size ${myArray.size}"```

#### Arrays

- ```var myArray = arrayOf(1,2,3,4)```
- each item contains reference to object
- ```myArray[0]```
- ```myArray.size```
- compile infer type of array from its content
- explicit array type: 
  - ```var myArray:Array<Byte> = arrayOf(1,2,3)```
- var vs val: variable points to a different array vs the same array forever
  - still modify content using val array

## Functions
Java void == Kotlin Unit
- Unit is optional
```fun foo(arg:String):Unit```
- call by reference

### Loops
- ```while(condition) {}```
- ```for (x in 1..10) {} // including 10```
- ```for (x in 1 until 10) {} // excluding 10```
- ```for (x in 10 downTo 1) {} // reverse order```
- ```for (x in 1..10 step 2) {} // increase step size```
- ```for (x in someArray) {} // loop through array elements```

## Classes
- ```class Dog(val name: String){} // primary constructor```
  - shortcut for
    ``` 
    class Dog(name_param: String){
      val name = name_param
    } 
    ```
- mix is also possible
  ```
  class Dog(val name: String){
    val age = 10
  } 
  ```
- initializer block are called when object is created. immediately after constructor was called
  ```
  class Dog(val name: String){
    init {
      println("Dog $name was created")
    }
  }
  ```
- multiple initializer block are possible. Run in order of definition
- custom getter
  ```
  class Dog(val weight: String){
    val weightInKg: Double
      get() = weight / 2.2
  }

  val dog = Dog(2.2)
  println(dog.weightInKg) // 1
  ```
- custom setter
  ```
  class Dog(weightParam: String){
    var weight = weightParam
      set(value) {
        if (value > 0) field = value
      }
  }

  val dog = Dog(2.2)
  dog.weight = -1
  println(dog.weightInKg) // 2.2
  dog.weight = 10
  println(dog.weightInKg) // 10
  ```
### Inheritance
- explicitly mark classes and functions ```open``` for inheritance. otherwise subclasses cannot override member
- ':' === Java ```extends```
- call super class primary constructor in subclass header
- override members with ```override``` keyword
- override val property with var (the other way is forbidden)
  - val property creates getter, if overriden with var, compiler adds a setter
- override property type with subtype
- class can inherit only one other class
```
open class Animal(val habitat:String) {
  open val food = ""
  open fun makeNoise() {}
}
class Hippo(habitat: String) : Animal(habitat) {
  override var food = ""
  override fun makeNoise() {}
}
```
### abstract classes
- cannot be instatiated
- mark members with ```abstract``` keyword
  - abstract member do not need to be ```open```

```
abstract class Animal {
  abstract val food: String
  abstract fun eat()
}

val animal = Animal() // compile error
```
### interfaces
- class can implement multiple interfaces
- can have default implementation
- can have properties
```
interface Roamable {
  fun roam() {
    ...
  }
}
class Animal : Roamable {
  override fun roam() {...}
}
```
