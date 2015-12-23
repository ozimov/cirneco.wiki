# Cirneco-wiki
The *Cirneco-wiki* contains examples on how to use the Cirneco extensions for unit testing in a *Java project*.

## Hamcrest extensions
Since version *0.1*, Cirneco has an extension for [Hamcrest](https://github.com/hamcrest/JavaHamcrest) library. The extension is provided for JDK7 and JDK8 and provides new groups of matchers. The JDK8 extensions embeds also the matchers for JDK7. 

The Hamcrest extension relies on [Guava](https://github.com/google/guava) and (barely) on Joda Time.

### JDK7
#### How to start
To start using the extension for JDK7, simply import the following dependency in your `pom.xml`.
```xml
<dependency>
  <artifactId>org.cirneco</artifactId>
  <artifactId>hamcrest-extensions-jdk7</artifactId>
  <version>LATEST</version>
  <scope>test</scope>
</dependency>
```

Then, in your unit test class we suggest to import all the new matchers as follows:

```java
import static org.cirneco.assertions.hamcrest.CirnecoMatchersJ7.*;
```

### JDK8
#### How to start
To start using the Hamcrest extension for JDK8 you must import the following dependency in your `pom.xml`.
```xml
<dependency>
  <artifactId>org.cirneco</artifactId>
  <artifactId>hamcrest-extensions-jdk8</artifactId>
  <version>LATEST</version>
  <scope>test</scope>
</dependency>
```

Then, in your unit test class you should import all the new matchers as follows:

```java
import static org.cirneco.assertions.hamcrest.CirnecoMatchersJ8.*;
```
As stated before, you don't need to import the marchers designed for JDK7. They are naturally shipped with the extension for JDK8.