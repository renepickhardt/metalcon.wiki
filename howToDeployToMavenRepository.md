To deploy to our Maven repository at Sonatype.org you need to follow some simple steps mentioned at https://docs.sonatype.org/display/Repository/Sonatype+OSS+Maven+Repository+Usage+Guide

This HowTo is a summary to spare you reading the document.

## pom.xml
At first you have to make a few changed to the pom file to match the pattern below.

```
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
  <parent>
    <groupId>org.sonatype.oss</groupId>
    <artifactId>oss-parent</artifactId>
    <version>7</version>
  </parent>
  
  <modelVersion>4.0.0</modelVersion>
  <groupId>de.metalcon.utils</groupId>
  <artifactId>form-item-list</artifactId>
  <version>1.0</version>
  <packaging>jar</packaging>
  
  <name>FormItemList</name>
  <description>Helper to extract form items from multi-part requests in Tomcat servlets.</description>
  <url>https://github.com/renepickhardt/metalcon.git</url>
  
  <licenses>
    <license>
      <name>GNU General Public License 3.0</name>
      <url>http://www.gnu.org/licenses/gpl.html</url>
      <distribution>repo</distribution>
    </license>
  </licenses>
  
  <scm>
    <connection>scm:git:https://github.com/renepickhardt/metalcon</connection>
    <developerConnection>scm:git:https://github.com/renepickhardt/metalcon</developerConnection>
    <url>https://github.com/renepickhardt/metalcon.git</url>
  </scm>
  
  <developers>
    <developer>
      <id>sebschlicht</id>
      <name>Sebastian Schlicht</name>
      <email>sebschlicht@uni-koblenz.de</email>
      <roles>
        <role>developer</role>
      </roles>
    </developer>
  </developers>
  
  <dependencies>
  	...
  </dependencies>
  
  <build>
    ...
    <plugins>
      ...
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-gpg-plugin</artifactId>
        <executions>
          <execution>
            <id>sign-artifacts</id>
            <phase>verify</phase>
            <goals>
              <goal>sign</goal>
            </goals>
          </execution>
        </executions>
      </plugin>
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-javadoc-plugin</artifactId>
        <executions>
          <execution>
            <id>attach-javadocs</id>
            <goals>
              <goal>jar</goal>
            </goals>
          </execution>
        </executions>
      </plugin>
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
		<artifactId>maven-source-plugin</artifactId>
		<executions>
		  <execution>
		    <id>attach-sources</id>
			<goals>
			  <goal>jar</goal>
			</goals>
		  </execution>
		</executions>
	  </plugin>
    </plugins>
  </build>
</project>
```

### groupId
Root group id is "de.metalcon" but you may use a sub-package, e.g. "de.metalcon.utils" for utility projects.

### artifactId
Use a new unique artifact id matching to the project!

### version
Insert the project version here. Determines the repository you will deploy to.

### name and description
Type in the project's name and a short description.

### Developer
Add the developers contributed to the project.
Each developer tag has sub-tags:

**id**  
Unique developer identifier, e.g. GHRKO identifier from university

**name**  
Developer's real name

**email**  
E-Mail-Address, e.g. from university

## settings.xml