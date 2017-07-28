
 ## Write Kotlin class
   Writing class in kotlin quite different from the Java. We have explained with below code example.       

  **Java class** 
   SpringBootBatchApp.java
   ```java 
public class SpringBootBatchApp {

  public static void main(String[] args) {
    SpringApplication.run(SpringBootApp.class, args);
     }

}
  ```   

  **Kotlin class** 
   SpringBootBatchApp.kt

```kotlin
open class SpringBootBatchApp 
    fun main(args: Array<String>) {

        SpringApplication.run(SpringBootApp::class.java, *args)
    }
  ```
 We can see diffence in java and kotlin class in above code.  
  - In kotlin class , no need close the class
  - kotlin class is final by default , use open keyword to use as non-final class
  - main function is define as entry point to run any program . fun keyword use for function and args array of string for the input to command line arguments.    
  
 


 