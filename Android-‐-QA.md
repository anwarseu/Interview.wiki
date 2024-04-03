![Android-system-architecture](https://github.com/anwarseu/Interview/assets/16984558/831b49ab-a0a1-40ca-b618-9bf543e31fdd)

![fragment-view-lifecycle](https://github.com/anwarseu/Interview/assets/16984558/0cc00b80-22b5-4b9a-a0fc-9b3cf7a600fe)


:point_right: **ViewModel:** Part of Android Architectural Component.

:point_right: **TOML:** Tom's Obvious Minimal Language.

:point_right: Kotlin main goal writing concise.

:point_right: **Functional Interface:** যদি একটা Interface এ যদি একটা abstract method থাকে তাহলে এইটাকে Functional Interface কে বলে। 

:point_right: **SAM:** Single Abstract Method.

:point_right: **Sealed Class:** itself abstract class as a result can't be instantiated directly.

:point_right: **Navigation in Compose:** NavHost, NavGraph, NavController

:point_right: **Scope Function: let, run, with, also, apply** 
* Sole purpose is to execute a block of code within the content of an object.
* Give us more concise and readable consent.

```kotlin
   Object.scopeFunction{ this -> //mean context of the object
          
   }
   let, run, with = return result
   also, apply = return object
   let, also { it ->

   }
   run, with, apply { this ->

   }  
   // Kotlin Reflection:
   // Function and Property First Class citizen in kotlin.

   //invoke() mean explicitly call method

   val c = MyClass::class //Class literal.
```