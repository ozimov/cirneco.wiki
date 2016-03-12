# Introducing the fluent assertions

Since release _0.4.0_, in module `it.ozimov:java7-hamcrest-matchers` was added a class to 
create fluent assertions. The class `[it.ozimov.cirneco.hamcrest.java7.AssertFluently](http://ozimov.github.io/cirneco/it/ozimov/cirneco/hamcrest/java7/AssertFluently.html)` is essentially
a builder that wraps the common calls to the methods `assertThat` and `assumeThat` from _JUnit_.

## Fluent assertions in action

It is time to provide some examples

```java
import static it.ozimov.cirneco.hamcrest.java7.Given.given;
import static it.ozimov.cirneco.hamcrest.java7.J7Matchers.not;

import org.junit.Test;

public class UnitTest{

    @Test
    public void testSomething(){
        String actual = "Test"

        given(actual)
                .withReason("Actual object "\Test\" must not be equal to \"Something\"")
                .assertIs(not("Something"));
    }

}
```

The equivalent code using JUnit is:

```java
@Test
public void testSomething(){
  String actual = "Test"

  assertThat("Actual object "\Test\" must not be equal to \"Something\"")
    actual, not("Something"));
  }
```

When using no "actual" object, but just an expression, it can be used the {@linkplain #withReason(String)}, e.g.

```java
@Test
public void testSomething(){
        boolean expression = true;

        withReason("Expected the expression to be true")
        .assertIs(expression);
        }
```


Another option is to check a boolean expression directly like follows

```java
@Test
public void testSomething(){
        boolean expression = true;

        assertIs(expression);
        }
```