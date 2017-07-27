 Kotlin POjO class is quite different from Java POJO class. To make the class as POJO, data keyword is used. There is no getter and setter in it. The compiler automatically implement the equals and hashcode method from all properties declared in the primary constructor

```kotlin
data class User(val usrname: String, val password: String)
  ``` 

Java class UserDetailsClientTo.java

```java 
public class UserDetailsClientTo extends AbstractTo implements UserProfile {

  /** UID for serialization. */
  private static final long serialVersionUID = 1L;

  private Long id;

  private String name;

  private String firstName;

  private String lastName;

  private Role role;

  /**
   * The constructor.
   */
  public UserDetailsClientTo() {

    super();
  }

  @Override
  public Long getId() {

    return this.id;
  }

  @Override
  public String getName() {

    return this.name;
  }

  @Override
  public String getFirstName() {

    return this.firstName;
  }

  @Override
  public String getLastName() {

    return this.lastName;
  }

  @Override
  public Role getRole() {

    return this.role;
  }

  /**
   * Sets the ID.
   *
   * @param id the ID to set
   */
  public void setId(Long id) {

    this.id = id;
  }

  /**
   * @param name the name to set
   */
  public void setName(String name) {

    this.name = name;
  }

  /**
   * @param firstName the firstName to set
   */
  public void setFirstName(String firstName) {

    this.firstName = firstName;
  }

  /**
   * @param lastName the lastName to set
   */
  public void setLastName(String lastName) {

    this.lastName = lastName;
  }

  /**
   * @param role the role to set
   */
  public void setRole(Role role) {

    this.role = role;
  }

}

  ``` 

**Converted UserDetailsClientTo.kt kotlin file from the Java file**

```kotlin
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


