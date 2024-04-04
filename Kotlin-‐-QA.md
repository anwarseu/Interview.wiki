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

:point_right: **refied:** কোড compile করার পর Type মুছে/Erase হয়ে যায় কখনো যদি আমাদের Type দরকার হয় compile এর পরে সে ক্ষেত্রে আমরা reified ব্যবহার করতে পারি। [**Retain the type of object.**]

:point_right: **runBlocking{}:** যদি আমরা ব্যবহার করি তাহলে Dispatcher Ideal অবস্থায় বসে থাকলেও অন্য কোন task করবে না। 

:point_right: **launch{} vs async{}:** **launch{}** returns a job and does not carry any resulting value wheres the **async{}** returns an instance of Deferred<T>, Which has an await function that return result.
* [**launch** fire and forget]
* [**async** perform a task and return a result]
* [**launch** এ Exception হলে app crash করবে।]
* [**async** এ Exception হলে async drop করে ফেলবে Exception টা অথবা Deferred এ রেখে দিবে আমরা চাইলে handle করতে পারি।]

:point_right: **internal:** internal modifier keyword use করলে অন্য কোন module থেকে access করা যাবে না। 

:point_right: **open:** open modifier আমরা ব্যবহার করতে পারি kotlin এর class, function, variable এ। kotlin এর সকল class by default final কেবল মাত্র open দিলেই সেই class কে আমরা extention/inherit করতে পারবো।**function** এর সাথে open দিলে আমরা সেই function কে override করতে পারবো। এবং **variable** এর সাথে open দিলে আমরা সেই variable কে override করতে পারবো।  

:point_right: **lateinit vs lazy:** 

**lateinit** মানে আমরা পরে initialize করতে পারবো। lateinit variable এ একটা property আছে isInitialized পরে আমরা এইটা check করে ঐ variable টা ব্যবহার করতে পারি। 1. lateinit only possible with var. 2. can only used with non-nullable variable. 3. কেবল ব্যবহারের পূর্বে আমাদের দেখে নিতে হবে যে variable টা initialized কিনা ?

**lazy** আমরা একটা class এর ভিতরে আরেকটা object create করলাম এখন parent class child object creation এর উপর dependent এখন যদি আমরা child object কে lazy declare করি তাহলে parent object create এর সময় child object create করবে না। এবং parent free to create object. 
1. only go with val.
2. only initialize যখন আমরা first time access করতে যায়। 
3. subsequent টাইম এইটা প্রথমবার create করা object টা return করে। 

:point_right: **Dex File** classes.dex one dex file can have maximum of 64k->65536 methods. minimum 21 SDK হলে default ই enabled থাকে multidex.

**Dis Advantage** 1. First time app launching 2. Some time found no class depth found error throw করে। 3. এর মানে হচ্ছে আমাদের দরকারী class first or primary dex file এ নাই।  

:point_right: **Multiplatform Work:** 

> Shared Business Logic Kotlin 
> > .jar (android)
> > .framework (iOS)
iOS don't have JVM in that case kotlin code must be converted to the source code [source code works on iOS] that goes inside the framework.
**How convert kotlin code to source code?**
* **Frontend: ** It convert the kotlin code into the IR (Intermediate Representation)
* **Backend: ** It convert IR to native code because kotlin/native infrastructure build by jet brain.
* **LLVM: ** এর কাজ হচ্ছে IR (Intermediate Representation) থেকে native on executable code এ convert করা। 
* ** Kotlin Code ----(Done by Frontend)----> IR ----(Done by Backend)----> Machine Executable Native Code ** 

:point_right: **What is ViewModel:** ViewModel is that holds the state of UI and it expose the state to the UI. also the ViewModel class encapsulate business logic.সাধারণত আমরা business logic লেখি data layer এ তবে যদি দুইটা Data Source থাকে যেমন: remote, local সেক্ষেত্রে business logic আমরা ViewModel এ লেখি। 
1. ViewModel persists the state during the configuration.
2. Configuration changes.
3. lifecycle awareness.
4. ViewModel তখনই destroy হবে যখন তার owner destroy হবে।

:point_right: **Is it possible to force garbage collection in Android?** **No,** We can ask but it's not grantee to do it.

:point_right: **init block:** primary constructor don't have anything to run the code block. init block called immediately after the primary constructor called and then called secondary constructor.

:point_right: **@JvmField** Actually, Give to java field instead of field get/set.

:point_right: **launchMode="SingleTask"** এর মানে হচ্ছে একবার instance create করে থাকলে পরবর্তীতে আবার যদি একই instance create করতে চাই তাহলে previous এর top গুলো clear হয়ে যাবে।   
* A --> B --> C --> D --> E --> C 
* A --> B --> C

:point_right: ** Different Between == vs ===**
* == check the **equals** that internally implemented.
* === check both object is same object reference or not?

:point_right: **@JvmOverloads** Kotlin এ default parameter support করে কিন্তু তা java তে support করে না। সেক্ষেত্রে kotlin এ default object create করতে চাইলে এবং তা java তে ব্যবহার করতে চাইলে @JvmOverloads ব্যবহার করতে পারি। 

:point_right: onDestroy() method we can called directly when we call finish() in onCreate().

:point_right: **Background:** এইটা ততক্ষন চলবে যতক্ষন app চলবে। এইটা তখনই terminate হয়ে যাবে যখন app terminate হয়ে যাবে। 

:point_right: **Forground:** এইটা app terminate হয়ে গেলেও service টা চলবে। 

:point_right: **Bound:** এইটা ততক্ষন চলবে যখন তার সাথে bind component টা alive থাকবে। 
