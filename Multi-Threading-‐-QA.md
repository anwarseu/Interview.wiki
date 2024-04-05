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


:point_right: **Cold Flow:**

* A cold flow is a type of Kotlin coroutine flow where the data stream is generated for each individual collector.
* Each time a new collector starts to collect data from a cold flow, it triggers the data source to produce values.
* Cold flows are typically used for **one-to-one communication, where each collector receives its own independent sequence of values.**
* Examples of cold flows include flows generated from sequences, lists, or other sources where data is produced anew for each collector.

:point_right: **Hot Flow:**
* A hot flow, on the other hand, is a type of coroutine flow where the data stream is shared among multiple collectors.
* Hot flows emit data independently of collectors. Collectors can join the flow at any time and receive values emitted after they start observing.
* Hot flows are useful for scenarios where multiple components need to observe the same data stream concurrently.
* Examples of hot flows include SharedFlow and StateFlow, which allow multiple collectors to receive values concurrently, even if they start observing the flow after values have been emitted.

:point_right: **LiveData:** LiveData is an observable data holder class in Android's Jetpack library. It is used for holding and propagating UI-related data within an Android app. LiveData is lifecycle-aware, meaning it only updates active observers when the lifecycle state of the component owning the LiveData is in the active state. This ensures that UI components only update when they are visible to the user, helping to prevent memory leaks and unnecessary UI updates. LiveData simplifies the communication between components in an Android app and helps developers build more robust and efficient applications.

:point_right: **SharedFlow:** SharedFlow is a hot, reactive stream provided by Kotlin's coroutines library. Unlike cold flows, which produce values for each individual collector, shared flows can have multiple collectors that receive emitted values concurrently. SharedFlow doesn't have a replay feature; subscribers only receive values emitted after they start observing the flow. It's particularly useful in scenarios where multiple components need to react to the same stream of data concurrently, such as event buses or reactive UI updates.

:point_right: **StateFlow:** StateFlow is a hot, reactive stream provided by Kotlin's coroutines library. It's designed to represent and observe state changes within an application. Similar to SharedFlow, StateFlow is a hot flow, meaning it can have multiple collectors receiving emitted values concurrently. However, StateFlow differs in that it retains and emits the most recent value to new subscribers, even if they start observing the flow after the value has been emitted. This makes StateFlow particularly useful for representing and observing state changes in applications, such as UI state changes, user authentication state, or any other type of stateful data that needs to be observed by multiple components.

:point_right: **Flow:** Flow is a cold, asynchronous stream provided by Kotlin's coroutines library. It represents a sequence of values that are asynchronously produced and can be consumed sequentially. Flows are designed for asynchronous data processing and interoperation with other asynchronous APIs. They provide a powerful tool for reactive programming in Kotlin. Flows can emit multiple values and can be transformed, combined, and collected upon using a variety of operators provided by the Kotlin coroutines library. Since flows are cold, they only start emitting values when they are collected by a collector. This makes flows suitable for scenarios where the data is produced asynchronously, such as fetching data from a network, reading from a database, or processing large datasets.

![thread_pool_diagram](https://github.com/anwarseu/Interview/assets/16984558/c9350e7d-0035-467a-a4d4-8d683f3e1e1e)

![thread_pool](https://github.com/anwarseu/Interview/assets/16984558/f2072e57-128b-44f4-b3b1-cc5f75010ccc)
