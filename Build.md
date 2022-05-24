1. Ensure Java 13 or higher is installed locally and the env var JAVA_HOME is properly set. [AdoptOpenJDK](https://adoptopenjdk.net/installation.html) provides binaries and installation guides for various operating systems.

2. Install Apache Maven. Distribution archive and installation guidelines are available at [maven.apache.org](https://maven.apache.org/index.html).

3. To check whether Java and Maven have been set up correctly, run

```mvn --version```

4. To build the project, run

```
cd Blockchain-Logging-Framework
mvn verify
```

### Validate

```
cd Blockchain-Logging-Framework/target
java -jar bld-cmd.jar validate path/to/manifest/file
```

### Extract

The output folder specified in the manifest, needs to be created manually. For instance,

```SET OUTPUT FOLDER "./output";```

requires the existence of the associated folder.

```
cd Blockchain-Logging-Framework/target
mkdir output
```

Then, run

```
cd Blockchain-Logging-Framework/target
java -jar bld-cmd.jar extract path/to/manifest/file
```