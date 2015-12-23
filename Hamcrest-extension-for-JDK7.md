# Hamcrest extension for JDK7
This page describes the Hamcrest extension for JDK7.
 
## How to start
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
