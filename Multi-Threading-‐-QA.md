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
/**
 * In Kotlin, a suspend function is a function that is capable of being paused and resumed at a later time. 
 * It's an essential part of Kotlin's coroutine feature, which provides a way to write asynchronous, 
 * non-blocking code in a more sequential and readable style.
 */
suspend fun functionName(parameters: Type): ReturnType {
    // Function body
}
```