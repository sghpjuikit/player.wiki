### Running
Frequently needed tasks:
- `./gradlew run` compiles and runs the application
- `./gradlew clean` cleans temporary files

For more tasks: `./gradlew tasks`

### Widgets

Widgets don't need to be compiled by the IDE, the application will compile them itself. But for syntax highlighting and error reporting they should be included as separate module, depending on PlayerFX and all jars in the widgets directory. 
This should automatically be setup by Gradle and imported into your IDE.

### Debugging

Use 'block current thread only' for breakpoints. Due to mouse polling (using a native library), blocking all threads (like on a breakpoint) can cause freezes.