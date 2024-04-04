**Jetpack Compose**

:point_right: Redraw mean recompose
```kotlin
MutableStateOf()
mutableIntStateOf()
```
:point_right: Jetpack Compose -> Declarative and Composable approach

:point_right: Redux/Flux -> Unidirectional Architecture Manage Store

:point_right: Clear Architecture -> Separation of Concern, UI & Business Logic Isolated

***
**Functional Programming**
```kotlin
 val coffeCount : MutableState<Int> = remember { mutableStateOf(0) }
 //OR
 var coffeCount by remember { mutableSateOf(0) }
```
:point_right: **remember** savable -> saved in Bundle

:point_right: Kotlin type **infer**

:point_right: Kotlin does't have ternary operator

:point_right: Elvis Operator
```kotlin
u ?:0
```

:point_right: Kotlin Higher Order Function
```kotlin
fun operationOnNumbers(a: Int, b: Int, operation: (Int, Int) -> Int): Int {
    return operation(a, b)
}

fun main() {
    val sum = operationOnNumbers(5, 3) { x, y -> x + y }
    println("Sum: $sum")

    val difference = operationOnNumbers(5, 3) { x, y -> x - y }
    println("Difference: $difference")

    val product = operationOnNumbers(5, 3) { x, y -> x * y }
    println("Product: $product")
}
```

:point_right: Kotlin Class Header
```kotlin
class Person(val name: String, var age: Int) {
    // Class members and methods go here
}
```

:point_right: **init** block run করে object creation এর সময়। 

:point_right: **Inline Function:** Function call overhead doesn't occur, less overhead and faster program execution.
* যদি function এ অল্প কোড থাকে তাহলে inline function is good.
* যদি function এ অনেক কোড থাকে এবং অনেক যায়গায় সে কোড ব্যবহার হয়ে থাকে তাহলে inline is not good.

:point_right: **Const (Advantage):** no overhead access the variable at runtime.

:point_right: **refied:** কোড compile করার পর Type মুছে/Erase হয়ে যায় কখনো যদি আমাদের Type দরকার হয় compile এর পরে সে ক্ষেত্রে আমরা reified ব্যবহার করতে পারি। [Retain the type of object.]

