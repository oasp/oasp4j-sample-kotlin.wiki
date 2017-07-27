 Kotlin POjO class is quite different from Java POJO class. To make class as POJO  , data keyword used. There is no getter and setter in it. The compiler automatically implement the equals and hashcode method from all properties declared in the primary constructor

```kotlin
data class User(val usrname: String, val password: String)
  ``` 

Java class UserDetailsClientTo.java

```java
open class UserDetailsClientTo() : AbstractTo(), UserProfile {

  override var id: Long? = null

  private var name: String = ""

  override var lastName: String = ""
  override var firstName: String = ""
  override var role: Role = Role.CHIEF

  override fun getName(): String {
    return this.name
  }

  fun setName(name:String) {
    this.name = name
  }

  companion object {

    /** UID for serialization.  */
    private val serialVersionUID = 1L
  }

}

  ``` 


