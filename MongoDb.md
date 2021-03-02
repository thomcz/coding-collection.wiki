# Queries
## find
- find({field:value}) // finde Objekt mit field === value)
- find({field: {$exists: true/false} }) // finde Objekt, dass Feld (nicht) hat
- pattern: 
  - find({value: /pattern/})
- { $and: [ { expression1 }, { expression2 } , ... , { expressionN } ] }

## [update](https://docs.mongodb.com/manual/reference/method/db.collection.update/)
- update({field:value}, {$set:{somefield:someValue}})
- update({field:value}, {$set:{somefield:someValue}}, false, true) // multiupdate
```
db.collection.update(
   <query>,
   <update>,
   {
     upsert: <boolean>,
     multi: <boolean>,
     writeConcern: <document>,
     collation: <document>,
     arrayFilters: [ <filterdocument1>, ... ],
     hint:  <document|string>        // Available starting in MongoDB 4.2
   }
)
```

## Field comparsion
```
({$where:"this.fieldA == this.fieldB"})
({$where:"this.fieldA != this.fieldB"})
({$where:"this.fieldA >= this.fieldB"})

```

## DateRange
```
{ 
  someDateField: {
    $gte:IsoDate(y-m-dTH:M:S),
    $lt:IsoDate(y-m-dTH:M:S)
  }
}
```
# Indexing
## [index key ordering](https://support.mongodb.com/article/000019004), [blog](https://www.alexbevi.com/blog/2020/05/16/optimizing-mongodb-compound-indexes-the-equality-sort-range-esr-rule/)
- Equality tests, in any order
- Sort fields, in the order requested by the query
- Range filters, in increasing order of cardinality

# Java
## Testing
- [Mock mongoDb driver](https://jaihirsch.github.io/straw-in-a-haystack/mongodb/2016/07/25/mocking-the-mongodb-java-driver/)

- [Query Unit tests](https://github.com/spring-projects/spring-data-mongodb/blob/master/spring-data-mongodb/src/test/java/org/springframework/data/mongodb/core/query/QueryTests.java)