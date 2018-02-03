The project contains shared code style [code-style.xml](code-style.xml) with definitions that allow beneficial use of auto formatting. This decreases the amount of changes, mitigates the chance of mundane conflicts and standardizes the code base.
  - Kotlin: follow [official style giude](https://kotlinlang.org/docs/reference/coding-conventions.html)
  - Java: It is encouraged to write any new code on Kotlin
      
#### Logging

- Mechanism
  - java: [sl4j](https://github.com/qos-ch/slf4j) + [logback](https://github.com/qos-ch/logback)
  - kotlin: [sl4j](https://github.com/qos-ch/slf4j) + [kotlin-logging](https://github.com/MicroUtils/kotlin-logging)

- Obtain logger instance
  - java:<br>
      old school: `private static final org.slf4j.Logger LOGGER = org.slf4j.LoggerFactory.getLogger(This.class);`<br>
      convenience method: `util.dev.UtilKt.log(this)`, `util.dev.UtilKt.log(this.getClass())`, `util.dev.UtilKt.log(This.class)`
  - kotlin:<br>
      classes: companion object: `mu.internal.KLoggerFactory.KLogging()`<br>
      top level functions: `private val logger = mu.internal.KLoggerFactory.KotlinLogging.logger {}`
  
- Configuration
    - log_configuration.xml in /working dir/log, where the log output is also located
    - the logger appends WARN, ERROR to file and everything to console (this can be changed at runtime in the settings)

#### Imports
  - use static imports where possible (enum types, utility methods, etc.)
  - no empty lines, just alphabetical sort
  - separate imports and static imports
  - never use package imports

#### Assertions
  - always try to avoid implicit conditions with proper design and typesafety
  - always check method parameters for all required conditions, always document these in @param tags
  - do not use java assertions
  - use runtime exceptions (e.g. AssertionError) or methods like Objects.requireNonNull(), util.dev.throwIf, kotlin.test.fail and never document them in @throw (to avoid anyone catching them)

#### Comments
  - always write javadoc for public elements, be as concise as possible, but describe and define full contract
  - use simple comments (//) to provide code intention
  - avoid using comments by using proper names, proper code structure and avoiding arbitrary/exceptional/edge cases 