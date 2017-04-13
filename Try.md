An ad-hoc `Try` can be created the usual way:
```kotlin
    val succes = success(1)
    val failure = failure(UnsupportedOperationException())
```

A lambda can be `Try`'d as follows:
```kotlin
    val success = `try` { ->
        "the quick brown fox jumps over the lazy dog"
    }
    val fail = `try` {
       throw UnsupportedOperationException()
    }
```

A Kotlin `Iterable` of `Try`s can be sequenced as follows: 
```kotlin
   val tryOfSeqs: Try<Seq<Int>> = 
       listOf(success(1), failure(NumberFormatException())).sequence()
```
