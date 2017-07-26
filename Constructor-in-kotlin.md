## Introduction to constructor in kotlin

  A class in Kotlin can have a primary constructor and one or more secondary constructors.We can define a constructor in the class header as a primary constructor. Kotlin class have initializer blocks as well, which are prefixed with the init keyword.

**Java class:** NoActiveUserException.java
```java 
public class NoActiveUserException extends ApplicationBusinessException {

  /** UID for serialization. */
  private static final long serialVersionUID = 1L;

  /**
   * The constructor.
   */
  public NoActiveUserException() {

    this(null);
  }

  /**
   * The constructor.
   * 
   * @param cause The root cause of this exception.
   */
  public NoActiveUserException(Throwable cause) {

    super(cause, createBundle(NlsBundleApplicationRoot.class).errorNoActiveUser());
  }

}
  ```
 **kotlin class:** NoActiveUserException.kt
  ```kotlin
class NoActiveUserException
/**
 * The constructor.

 * @param cause The root cause of this exception.
 */
@JvmOverloads constructor(cause: Throwable) : ApplicationBusinessException(cause, createBundle(NlsBundleApplicationRoot::class.java).errorNoActiveUser()) {
    companion object {

        /** UID for serialization.  */
        private val serialVersionUID = 1L
    }

}
  ```
  Above Kotlin class show the example of primary constructor. There is a different way to define a constructor in kotlin, with constructor keyword we can see in above example. We can also define a constructor with the header of the class as use  ApplicationBusinessException class to pass a value to its super class. 

**Secondary constructor example in kotlin:** 
```kotlin 

abstract class ApplicationTechnicalException : ApplicationException {

    /**
     * @param message the error [message][.getNlsMessage].
     */
    constructor(message: NlsMessage) : super(message) {
    }

    /**
     * @param cause the error [cause][.getCause].
     * *
     * @param message the error [message][.getNlsMessage].
     */
    constructor(cause: Throwable, message: NlsMessage) : super(cause, message) {
    }

    companion object {

        private val serialVersionUID = 1L
    }

}
  ```
