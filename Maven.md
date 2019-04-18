# [Maven](https://maven.apache.org/)
## Install
1. Unpack the archive where you would like to store the binaries, e.g.:
```
tar zxvf apache-maven-3.x.y.tar.gz -C /usr/local/
```
2. A directory called "apache-maven-3.x.y" will be created in /usr/local/
3. Add the bin directory to your PATH, e.g.:
```
//if unpacked in another directory change /usr/local/ to actual path
export PATH=/usr/local/apache-maven-3.x.y/bin:$PATH

//Windows Powershell
$env:PATH="C:\apache-maven-3.x.y\bin;$($env:Path)"
```
4. Run "mvn --version" to verify that it is correctly installed.

## [Tutorial](http://www.vogella.com/tutorials/ApacheMaven/article.html)

## Terminology
- Archtype: Set Project Structure
```
//generates project structure
mvn archetype:generate
```

- GroupID: unique id for project

- Artifact: name of the jar

- Dependencies: are first searched in local repository and online afterwards 

## Build Phases
- validate: checks structure

- compile: compiles project (calls validate)

- test: runs all tests in test folder (calls compile)

- package: generates output artefact (calls test)

- install: installs package into local repostitory

- deploy: deploys package into remote repository

## [Scope](https://stackoverflow.com/a/29230903)
is used to limit the transitivity of a dependency, and also to affect the classpath used for various build tasks

### compile
This is the default scope, used if none is specified. Compile dependencies are available in all classpaths of a project. Furthermore, those dependencies are propagated to dependent projects.

### provided
This is much like compile, but indicates you expect the JDK or a container to provide the dependency at runtime. For example, when building a web application for the Java Enterprise Edition, you would set the dependency on the Servlet API and related Java EE APIs to scope provided because the web container provides those classes. This scope is only available on the compilation and test classpath, and is not transitive.

### runtime
dependency is not required for compilation, but is for execution. It is in the runtime and test classpaths, but not the compile classpath.

### test
dependency is not required for normal use of the application, and is only available for the test compilation and execution phases.

### system
similar to provided except that you have to provide the JAR which contains it explicitly. The artifact is always available and is not looked up in a repository.

### import (only available in Maven 2.0.9 or later)
This scope is only used on a dependency of type pom in the section. It indicates that the specified POM should be replaced with the dependencies in that POM's section. Since they are replaced, dependencies with a scope of import do not actually participate in limiting the transitivity of a dependency.
