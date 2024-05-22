# Singletone - Java

# Thread Safe Singletone - Java

# Singletone - Kotlin
```kotlin
object Singletone {
    init {
        println("Singleton created")
    }

    fun getCreate(){
        print("Hello World!")
    }
}
```

# Thread Safe Singletone - Kotlin
```kotlin
class ThreadSafeSingleton private constructor(){

    companion object{
        private var instance: ThreadSafeSingleton? = null

        fun getInstance(): ThreadSafeSingleton{
            return instance ?: ThreadSafeSingleton().also { instance = it }
        }
    }
}
```