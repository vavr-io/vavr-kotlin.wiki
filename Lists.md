An ad-hoc Javaslang list can be created as follows:
```kotlin
    val list = list(1, 2, 3)
```

A Javaslang list can be converted to a Kotlin `MutableList`:
```kotlin
    val mutableList = list(1, 2, 3).toMutableList()
```

A Kotlin `Iterable` can be converted to a Javaslang `List`:
```kotlin
    val jsList = listOf(1, 2, 3).toJsList()
```
