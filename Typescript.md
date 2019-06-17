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