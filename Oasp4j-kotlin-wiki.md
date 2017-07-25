
# Introduction to Oasp4j kotlin
  
 Welcome to oasp4j kotlin. oasp4j sample application will be available on kotlin as part of Devcon product. As demand in the market rise for kotlin programming. I would be great to provide an oasp4j app to the client in kotlin. This will make Devcon as the more robust product.  

  Kotlin is statically typed programming language.This language has many advantages over Java language. It required very less code to program any application and its execution is fast as compared to other languages.

# Java to kotlin conversion 
 As we know oas4j is written in Java language.We have converted this application to kotlin with the help of oops concepts and kotlin language syntax. There are different approaches to write code in kotlin and apply oops concepts. We have explained the our approach to writing code in kotlin for oasp4j application, in the following below point. 

Kotlin oasp4j:

- Write kotlin class
- kotlin Main method
- Constructor in kotlin 
- Define variables and access specifier
- Data class (Pojo Class)
- Way to use getter and setter
- Declare static variable 
- Declare and access static method 
- Declare and implement interface
- Declare and extends the abstract class
- Final class and method 

### Write Kotlin class
 
[source,bash]
----
package com.carpool

import org.springframework.boot.SpringApplication
import org.springframework.boot.actuate.autoconfigure.EndpointAutoConfiguration
import org.springframework.boot.autoconfigure.SpringBootApplication
import org.springframework.boot.autoconfigure.domain.EntityScan
import org.springframework.security.config.annotation.method.configuration.EnableGlobalMethodSecurity

import io.oasp.module.jpa.dataaccess.api.AdvancedRevisionEntity

//@SpringBootApplication(exclude = { SecurityAutoConfiguration.class, SecurityFilterAutoConfiguration.class })
@SpringBootApplication(exclude = arrayOf(EndpointAutoConfiguration::class))
@EntityScan(basePackages = arrayOf("com.carpool"), basePackageClasses = arrayOf(AdvancedRevisionEntity::class))
@EnableGlobalMethodSecurity(jsr250Enabled = true)
open class SpringBootApp 

    /**
     * Entry point for spring-boot based app
     * @param args - arguments
     */
     fun main(args: Array<String>) {

        SpringApplication.run(SpringBootApp::class.java, *args)
    }


----

 