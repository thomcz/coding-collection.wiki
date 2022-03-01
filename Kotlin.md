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

- 
  

