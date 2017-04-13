An ad-hoc `Either` can be created the usual way:
```kotlin
    val left: Either<Int, String> = left("wrong")
    val right: Either<Int, String> = right(1)
```

An `Either` can be converted into a `Validation`:
```kotlin
    val valid: Validation<Int, String> = right(1).validation()
    val invalid: Validation<Int, String> = left("your value still sucks").validation()
```

A Kotlin `Iterable` of `Either`s can be sequenced as follows:
```kotlin
    val eitherOfSeq: Either<List<Int>, Seq<String>> = listOf(left("still does"), right(1)).sequence() 
```