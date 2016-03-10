#Introducing the extension
This page describes the [Hamcrest](https://github.com/hamcrest/JavaHamcrest) for JDK8. 
As stated in the home, we remark that **the Hamcrest extension for JDK8 embeds all the matchers provided for JDK7**. Please, refer to  the [Hamcrest Extension for JDK7](https://github.com/ozimov/cirneco/wiki/Hamcrest-extension-for-JDK7) wiki page for details on the embedded matchers.

### JDK8
#### How to start
To start using the Hamcrest extension for JDK8 you must import the following dependency in your `pom.xml`.
```xml
<dependency>
  <groupId>it.ozimov</groupId>
  <artifactId>java8-hamcrest-matchers</artifactId>
  <version>0.4.1</version>
  <scope>test</scope>
</dependency>
```
If you don't use _Maven_, go [here](http://mvnrepository.com/artifact/it/ozimov/java8-hamcrest-matchers/0.4.1) to see how to import using another build automation tool (e.g. _Gradle_, _Grape_, etc.).

If you prefer, you can directly import the _jar_ from here:

[`http://search.maven.org/remotecontent?filepath=it/ozimov/java8-hamcrest-matchers/0.4.1/java8-hamcrest-matchers-0.4.1.jar`](http://search.maven.org/remotecontent?filepath=it/ozimov/java8-hamcrest-matchers/0.4.1/java8-hamcrest-matchers-0.4.1.jar)

Once that you have the jar available, in your unit test class you should import all the new matchers as follows:

```java
import static it.ozimov.cirneco.assertions.hamcrest.java8.J8Matchers.*;
```
As stated in the home page, you don't need to import the marchers designed for JDK7. They are naturally shipped with the extension for JDK8.

## Matchers categories
The library provides matchers divided into the following categories
* [*Base*](https://github.com/ozimov/cirneco/wiki/Hamcrest-extension-for-JDK8#base-matchers) - Basic matchers for base classes.


## Base Matchers
### Optional matcher
The JDK8 introduced thw `Optional` class, so you may want to use the [`emptyOptional()`](http://ozimov.github.io/cirneco/it/ozimov/cirneco/hamcrest/java8/base/IsEmptyOptional.html#IsEmptyOptional--) matcher. Every time that a method returns an [`java.util.Optional`](https://docs.oracle.com/javase/8/docs/api/java/util/Optional.html), it is convenient to check that the returned `Optional` is or is not empty as follows:

```java
//Act
Optional optional = methodThatReturnsOptional();
//Assert
assertThat("Expected the returned optional not to be empty",
  optional, not(is(emptyOptional()));
```
