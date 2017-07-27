 Kotlin POjO class is quite different from Java POJO class. To make class as POJO  , data keyword used. There is no getter and setter in it. The compiler automatically implement the equals and hashcode method from all properties declared in the primary constructor

```kotlin
data class User(val usrname: String, val password: String)
  ``` 

