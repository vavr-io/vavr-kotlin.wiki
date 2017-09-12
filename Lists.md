An ad-hoc Vavr list can be created as follows:
```kotlin
val list = list(1, 2, 3)
```

A Vavr list can be converted to a Kotlin `MutableList`:
```kotlin
val mutableList = list(1, 2, 3).toMutableList()
```

A Kotlin `Iterable` can be converted to a Vavr `List`:
```kotlin
val vavrList = listOf(1, 2, 3).toVavrList()
```
