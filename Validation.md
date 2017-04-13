An ad-hoc validation can be created the usual way:
```kotlin
    val invalid: Validation<Tuple2<Int, Int>, String> = invalid("your value sucks")
    val valid: Validation<Tuple2<Int, Int>, String> = valid(tuple(7, 11))
```

A Kotlin `Iterable` of `Validation`s can be sequenced as follows:
```kotlin
    val validOfSeq: Validation<List<Int>, Seq<String>> = 
        listOf(valid(1), invalid("not one at all")).sequence()
```
