#Introducing the extension
This page describes the [Hamcrest](https://github.com/hamcrest/JavaHamcrest) for JDK8. 
As stated in the home, we remark that **the Hamcrest extension for JDK8 embeds all the matchers provided for JDK7**. Please, refer to  the [Hamcrest Extension for JDK7](https://github.com/ozimov/cirneco/wiki/Hamcrest-extension-for-JDK7) wiki page for details on the embedded matchers.

### JDK8
#### How to start
To start using the Hamcrest extension for JDK8 you must import the following dependency in your `pom.xml`.
```xml
<dependency>
  <artifactId>it.ozimov</artifactId>
  <artifactId>cirneco-hamcrest-jdk8</artifactId>
  <version>0.2</version>
  <scope>test</scope>
</dependency>
```
If you don't use _Maven_, go [here](http://mvnrepository.com/artifact/it.ozimov/cirneco-hamcrest-jdk8/0.2) to see how to import using another build automation tool (e.g. _Gradle_, _Grape_, etc.).

If you prefer, you can directly import the _jar_ from here:

[`http://search.maven.org/remotecontent?filepath=it/ozimov/cirneco-hamcrest-jdk8/0.2/cirneco-hamcrest-jdk8-0.2.jar`](http://search.maven.org/remotecontent?filepath=it/ozimov/cirneco-hamcrest-jdk8/0.2/cirneco-hamcrest-jdk8-0.2.jar)

Once that you have the jar available, in your unit test class you should import all the new matchers as follows:

```java
import static it.ozimov.cirneco.assertions.hamcrest.CirnecoMatchersJ8.*;
```
As stated in the home page, you don't need to import the marchers designed for JDK7. They are naturally shipped with the extension for JDK8.