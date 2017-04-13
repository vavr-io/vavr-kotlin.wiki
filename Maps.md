Ad-hoc Javaslang maps can be created as follows:
```kotlin
    val hashSet = hashMap(1 to 1, 2 to 2, 3 to 3)
    val linkedHashMap = linkedHashMap(1 to "none", 2 to "a couple", 3 to "a lot")
    val treeMap = treeMap("this string" to 1, "is less than" to 2)
```
> NOTE: keys in a TreeMap must be Comparable

A Javaslang Map can be converted to a Kotlin `MutableMap`:
```kotlin
    val mutableMap = hashMap(1 to 1, 2 to 2, 3 to 3).toMutableMap()
```

A Kotlin `Map` can be converted to a Javaslang `Map`:
```kotlin
    val jsMap  = mapOf(1 to 1, 2 to 2, 3 to 3).toJsMap()
```
