#Introducing the extension
This page describes the [Hamcrest](https://github.com/hamcrest/JavaHamcrest) for JDK8.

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
As stated in the home page, you don't need to import the marchers designed for JDK7. They are naturally shipped with the extension for JDK8.