## Build

1. Ensure Java 13 or higher is installed locally and the env var JAVA_HOME is properly set. [AdoptOpenJDK](https://adoptopenjdk.net/installation.html) provides binaries and installation guides for various operating systems.

2. Install Apache Maven. Distribution archive and installation guidelines are available at [maven.apache.org](https://maven.apache.org/index.html).

3. To check whether Java and Maven have been set up correctly, run

```mvn --version```

4. To build the project, run

```cd Blockchain-Logging-Framework
mvn verify```

## Validate and Extract

1. Validate

```cd Blockchain-Logging-Framework/target
java -jar bld-cmd.jar validate path/to/manifest/file```

2. Extract

```cd Blockchain-Logging-Framework/target
java -jar bld-cmd.jar extract path/to/manifest/file```