**Jetpack Compose**

:point_right: Redraw mean recompose
```kotlin
MutableStateOf()
mutableIntStateOf()
```
* Jetpack Compose -> Declarative and Composable approach
* Redux/Flux -> Unidirectional Architecture Manage Store
* Clear Architecture -> Separation of Concern, UI & Business Logic Isolated

***
**Functional Programming**
```kotlin
 val coffeCount : MutableState<Int> = remember { mutableStateOf(0) }
 //OR
 var coffeCount by remember { mutableSateOf(0) }
```
* remember savable -> saved in Bundle
*

* Kotlin type **infer**

