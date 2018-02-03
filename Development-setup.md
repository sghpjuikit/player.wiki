### Environment
- Language
  - Java jdk-9
  - Kotlin (latest version)
- IDE: due to use of Kotlin, Intellij Idea is strongly recommended, although not required

### Clone with git
`git clone https://github.com/sghpjuikit/player PlayerFX`

### Intellij IDEA
Import Project -> Select PlayerFX directory<br>
Import from external model - Gradle 
- "Use auto-import"
- disable "Create separate module per source set"
- don't worry if Gradle buildscripts (*.kts) are not recognised, that's a known issue and does not affect the build process

### Further preparations
- To enable audio playback, VLC must be installed on your system or placed in working dir/vlc directory. Obtain latest [here](https://www.videolan.org/vlc/)
- To use widgets written in Kotlin (which includes the the Settings!) kotlinc must be placed in working dir/kotlinc directory. Obtain latest [here](https://github.com/JetBrains/kotlin/releases) - **This can be done by gradle via `./gradlew kotlinc`**
- To use a jdk other than your default system one, create a `gradle.properties` file at project root with the following content: `org.gradle.java.home=/path/to/jdk`
