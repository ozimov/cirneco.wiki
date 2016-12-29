# Introducing the Mockito helpers

Module `it.ozimov:mockito-helpers` provides helpers for Mockito. 

## Capturing method's returned value

Mockito does not provide out-of-the-box any class that captures the output of methods. We added the class `ResultCaptor` that does this for you. 

```java
  @Test
  public void shouldTestSomething() {
    //Arrange
    MyObject spy = Mockito.spy(new MyObject());
    ResultCaptor<String> resultCaptor = new ResultCaptor<>();
    Mockito.doAnswer(resultCaptor).when(spy).callMethodOnSpy();
 
    //Act
    spy.callMethodOnSpy();
 
    //Assert
   String capturedResult = resultCaptor.result();
   //do any assertion on the captured result
   }
```

Unfortunately, currently there is no annotation to construct the captor for you as done by mockito for the argument captors. Not a big deals, but in the future would be nice to extend the Mockito runner to have it.