**Coroutines:** [kotlinx.coroutines]

:point_right: light-weight thread

:point_right: coroutines consuming very little memory

:point_right: asynchronous/non blocking programming

:point_right: async [wait for result and return **Deferred<T>**]

:point_right: launch [fire and forget return Job]

**Coroutines Building Block:** 

:point_right: **Coroutines Builders**: launch, async, runBlocking

:point_right: **Suspending Functions**:

```kotlin
suspend fun functionName(parameters: Type): ReturnType {
    // Function body
}
```