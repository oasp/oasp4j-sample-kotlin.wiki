All classes in Kotlin have a common superclass Any, that is a default super for a class with no supertypes. if the class has no primary constructor, then each secondary constructor has to initialize the base type using the super keyword. 

##Overriding Methods##
   To override the method in kotlin  use the override keyword.Super class method and class should be non-final. 
  
**Java class: UsermanagementDummyImpl.java**

```java 
@Named
@Component
public class UsermanagementDummyImpl extends AbstractBeanMapperSupport implements Usermanagement {

  @Override
  public UserProfile findUserProfileByLogin(String login) {
    // this is only a dummy - please replace with a real implementation
    UserDetailsClientTo profile = new UserDetailsClientTo();
    profile.setName(login);
    profile.setFirstName("Peter");
    profile.setLastName(login);
    profile.setRole(Role.CHIEF);
    return profile;
  }

}
  ```   
**Converted UsermanagementDummyImpl.kt kotlin file from java**

```kotlin 
@Named
@Component
class UsermanagementDummyImpl : AbstractBeanMapperSupport(), Usermanagement {

    override fun findUserProfileByLogin(login: String): UserProfile {
        // this is only a dummy - please replace with a real implementation
        val profile = UserDetailsClientTo()
        profile.name = login
        profile.firstName = "Peter"
        profile.lastName = login
        profile.role = Role.CHIEF
      
        return profile
    }

}
  ```   
