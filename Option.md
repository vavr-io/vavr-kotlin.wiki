Kotlin has first-class nullables, so the `Option` constructor can be null-aware:
```kotlin
    val nada: None = option(null)
    val bonus: Some<Int> = option(1)
```

An ad-hoc `Option` can also be created in the usual way:
```kotlin
    val none = none()
    val some = some("well, there's that")
```

`Option`s can be predicated on a boolean value using a value or a factory method:
```kotlin
    val nada: None = false.option("Fabulous expression of beauty")
    val bonus: Some<String> = true.option("Bathroom poetry")
    
    val nadaFun: None = false.option { -> "Fabulous expression of beauty"}
    val bonusFun: Some<String> = true.option { -> "Bathroom poetry"}
```

A Kotlin `Iterable` of `Option`s can be sequenced as follows:
```kotlin
    val optionOfSeq: Option<Seq<Int>> = listOf(option(1), option(null)).sequence()
```