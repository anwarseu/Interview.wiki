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
u? ?:0
```