The fitnesse-bootstrap-4 build can be executed via Gradle and Maven. Gradle and Maven 
wrappers are distributed with code.

Produced build will be a jar named `fitensse-bootstrap-4-1.0.0.jar`, available under `target` directory for both Maven and Gradle mode.

*Note: version number in jar name may changes*

### Gradle
Execute `gradle build` (or `gradlew build` for Gradle wrapper)
### Maven
Execute `mvn package` (or `mvnw package` for Maven wrapper)
### Production
A production profile is available for building a lightweight archive. To perform a 
production build, just add `-Pproduction` at the end of the build command.

E.g.: `gradlew build -Pproduction` - `mvnw package -Pproduction`

*Note: size of the production build is the outcome of `.scss` and `.map` files deletion.*

## File Structure
...
### Standard File Structure
...
### Production File Structure


