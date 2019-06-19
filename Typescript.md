## Type Inference
```
let x = 3;
```
- variable is inferred to be number
### Best common type
```
let x = [0, 1, null];
```
- choices for the type of the array: number and null
- best common type has to be chosen from the provided candidate types
- because there is no object that is strictly of type Animal in the array, we make no inference about the array element type
- explicitly provide the type
```
let zoo: Animal[] = [new Rhino(), new Elephant(), new Snake()];
```
- When no best common type is found, the resulting inference is the union array type, `(Rhino | Elephant | Snake)[]`

## Get/Set

- getter and setter using ```get``` and ```set``` keyword
- method name needs to be the same as the property

```
interface Props {
    firstDay: Date
}

get firstDay(): Date {
    return this.firstDay;
};

set firstDay(date: Date) {
    this.firstDay = date;
}

```