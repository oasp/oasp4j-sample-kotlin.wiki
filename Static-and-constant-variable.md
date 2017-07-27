   There is no static word in kotlin. To define static in kotlin use the companion object . const keyword is use to define constant variable. 


**Java file : BinaryObjectEto.java**
```java 

public class BinaryObjectEto extends AbstractEto implements BinaryObject {

  private static final long serialVersionUID = 1L;

  private String mimeType;

  private long size;

  /**
   * Constructor.
   */
  public BinaryObjectEto() {

    super();
  }

  @Override
  public void setMimeType(String mimeType) {

    this.mimeType = mimeType;

  }

  @Override
  public String getMimeType() {

    return this.mimeType;
  }

  @Override
  public long getSize() {

    return this.size;
  }

  @Override
  public void setSize(long size) {

    this.size = size;
  }

}

  ``` 
Converted BinaryObjectEto.kt kotlin file from java file.

```kotlin
class BinaryObjectEto : AbstractEto(), BinaryObject {

    override var mimeType: String = ""

    override var size: Long = 0

    companion object {

        private val serialVersionUID = 1L
    }

}
  ```  
