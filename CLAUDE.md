# sshoogr

## Build

Plain Gradle 9.9.2 (wrapper). Keep the build minimal: the owner dislikes Gradle.

- The JDK version is set once, as `javaRelease` in `gradle.properties` (11). `subprojects/sshoogr/sshoogr.gradle` turns it into a `java.toolchain`. To bump the JDK, change `javaRelease`; don't reintroduce `sourceCompatibility` or `options.release`.
- The toolchain is needed because Gradle itself may run on a much newer JVM (e.g. Homebrew openjdk 27), and Groovy 3.0.x's ASM can't read those class files ("Unsupported class file major version 71").
- If JDK 11 isn't installed, the foojay resolver plugin in `settings.gradle` downloads it. CI installs 11 (toolchain) and 21 (runs Gradle) via setup-java.
- Lockfiles exist mainly for Aikido scanning. Regenerate with `./gradlew resolveAndLockAll --write-locks`.
- Tests: `./gradlew test`.
