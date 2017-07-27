Interfaces in Kotlin are very similar to Java 8. They can contain declarations of abstract methods, as well as method implementations. What makes them different from abstract classes is that interfaces cannot store state. They can have properties but these need to be abstract or to provide accessor implementations.

**Java Interface:UserProfile.java**

```java 
public interface UserProfile extends Principal {
  /**
   * @return the technical ID of the user for calling REST services.
   */
  Long getId();

  /**
   * @return the unique login of the user for authentication and identification.
   */
  String getName();

  /**
   * @return the first name of the users real name.
   */
  String getFirstName();

  /**
   * @return the last name of the users real name.
   */
  String getLastName();

  /**
   * @return {@link Role} of this {@link UserProfile}.
   */
  Role getRole();
}

  ``` 

**Converted UserProfile.kt kotlin interface from java**
```kotlin
open interface UserProfile : Principal {
    /**
     * @return the technical ID of the user for calling REST services.
     */
    val id: Long?

    /**
     * @return the unique login of the user for authentication and identification.
     */
    override fun getName(): String

    /**x
     * @return the first name of the users real name.
     */
    val firstName: String

    /**
     * @return the last name of the users real name.
     */
    val lastName: String

    /**
     * @return [Role] of this [UserProfile].
     */
    val role: Role
}

  ``` 

