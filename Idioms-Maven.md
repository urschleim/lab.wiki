# Dependency mediation

Needed if dependencyies in Maven refer to the same library, but in different versions.
[See 'dependency mediation' ...](https://maven.apache.org/guides/introduction/introduction-to-dependency-mechanism.html)

# Skip tests:
`mvn install -DskipTests` : [See...](https://maven.apache.org/plugins-archives/maven-surefire-plugin-2.12.4/examples/skipping-test.html)

# Reference local jar file
```
<dependency>
    <groupId>com.sample</groupId>
    <artifactId>sample</artifactId>
    <version>1.0</version>
    <scope>system</scope>
    <systemPath>${project.basedir}/src/main/resources/Name_Your_JAR.jar</systemPath>
</dependency>`
``