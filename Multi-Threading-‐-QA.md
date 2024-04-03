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

:point_right: **Coroutines Scope** [Lifetime and Context of Coroutines]

:point_right: **Global Scope:** Independence and Lifetime of application.

:point_right: **Coroutines Scope:** is a custom scope that can be created to manage group of coroutines.

:point_right: **Main Scope:** is a predefined coroutine scope specially designed for Android application that associated with ViewModel/Activity/Fragment it automatically cancelled when ViewModel/Activity/Fragment lifecycle is destroyed.

:point_right: **Exception Handling**:

:point_right: **Cancellation and Timeouts**:

:point_right: **Context and Dispatcher**:

```kotlin
 val a = newSingleThreadContent("CustomeThread")
 launch(a){
  //run
 }
 val b = newFixedThreadPoolContent()
```
:point_right: **Dispatcher.Default, Dispatcher.IO, Dispatcher.Main, Dispatcher.Undefined** 

:point_right: **Job:** that represent a single unit of work that can be cancelled or completed. 

:point_right: **Job.cancel():** CancellationException

:point_right: **Job.join():** wait for a coroutine to complete.

:point_right: **Parent-Child Relation:** When parent job cancelled child automatically cancelled.


![thread_pool_diagram](https://github.com/anwarseu/Interview/assets/16984558/c9350e7d-0035-467a-a4d4-8d683f3e1e1e)

![thread_pool](https://github.com/anwarseu/Interview/assets/16984558/f2072e57-128b-44f4-b3b1-cc5f75010ccc)
