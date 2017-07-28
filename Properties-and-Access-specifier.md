  Classes in Kotlin can have properties. These can be declared as mutable, using the **var** keyword or read-only using the **val** keyword.


** Java class with properties and fields:**
ApplicationPersistenceEntity.java
```java 
@MappedSuperclass
public abstract class ApplicationPersistenceEntity implements ApplicationEntity, MutablePersistenceEntity<Long> {

  private static final long serialVersionUID = 1L;

  /** @see #getId() */
  private Long id;

  /** @see #getModificationCounter() */
  private int modificationCounter;

  /** @see #getRevision() */
  private Number revision;

  /**
   * The constructor.
   */
  public ApplicationPersistenceEntity() {

    super();
  }

  @Override
  @Id
  @GeneratedValue(strategy = GenerationType.AUTO)
  public Long getId() {

    return this.id;
  }

  /**
   * {@inheritDoc}
   */
  @Override
  public void setId(Long id) {

    this.id = id;
  }

  @Override
  @Version
  public int getModificationCounter() {

    return this.modificationCounter;
  }

  @Override
  public void setModificationCounter(int version) {

    this.modificationCounter = version;
  }

  @Override
  @Transient
  public Number getRevision() {

    return this.revision;
  }

  /**
   * @param revision the revision to set
   */
  @Override
  public void setRevision(Number revision) {

    this.revision = revision;
  }

  @Override
  public String toString() {

    StringBuilder buffer = new StringBuilder();
    toString(buffer);
    return buffer.toString();
  }

  /**
   * Method to extend {@link #toString()} logic.
   *
   * @param buffer is the {@link StringBuilder} where to {@link StringBuilder#append(Object) append} the string
   *        representation.
   */
  protected void toString(StringBuilder buffer) {

    buffer.append(getClass().getSimpleName());
    if (this.id != null) {
      buffer.append("[id=");
      buffer.append(this.id);
      buffer.append("]");
    }
  }
}
  ```
**kotlin class** ApplicationPersistenceEntity.kt
```kotlin
@MappedSuperclass
abstract class ApplicationPersistenceEntity : ApplicationEntity, MutablePersistenceEntity<Long> {

    /** @see .getId
     */
    private var id: Long? = null

    /** @see .getModificationCounter
     */
    private var modificationCounter: Int = 0

    /** @see .getRevision
     */
    private var revision: Number = 0

    @Id
    @GeneratedValue(strategy = GenerationType.AUTO)
    override fun getId(): Long? {

        return this.id
    }

    /**
     * {@inheritDoc}
     */
    override fun setId(id: Long?) {

        this.id = id
    }

    @Version
    override fun getModificationCounter(): Int {

        return this.modificationCounter
    }

    override fun setModificationCounter(version: Int) {

        this.modificationCounter = version
    }

    @Transient
    override fun getRevision(): Number {

        return this.revision
    }

    /**
     * @param revision the revision to set
     */
    override fun setRevision(revision: Number) {

        this.revision = revision
    }

    override fun toString(): String {

        val buffer = StringBuilder()
        toString(buffer)
        return buffer.toString()
    }

    /**
     * Method to extend [.toString] logic.

     * @param buffer is the [StringBuilder] where to [append][StringBuilder.append] the string
     * *        representation.
     */
    protected fun toString(buffer: StringBuilder) {

        buffer.append(javaClass.simpleName)
        if (this.id != null) {
            buffer.append("[id=")
            buffer.append(""+this.id)
            buffer.append("]")
        }
    }


  ```
  To define property in class kotlin simply name it followed by Its type . It can be initialized with assignment operator.
  Example:
```kotlin
var id: Long? = null  
var modificationCounter: Int = 0 ,
var revision: Number = 0
```

  ## Access specifier in kotlin 

Kotlin also having the access specifier like Java,but some change in kotlin specifier as described below

  *  private means visible inside this class only (including all its members);
  * protected — same as private + visible in subclasses too;
* internal — any client inside this module who sees the declaring class sees its internal members;
* public — any client who sees the declaring class sees its public members.  
