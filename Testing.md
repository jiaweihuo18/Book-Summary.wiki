**Testing** 
1. What is unit testing: a unit test is a method that instantiates a small portion of our application and verifies its behavior **independently from other parts**. A typical unit test contains 3 phases: First, it initializes a small piece of an application it wants to test (also known as the system under test, or SUT), then it applies some stimulus to the system under test (usually by calling a method on it), and finally, it observes the resulting behavior. If the observed behavior is consistent with the expectations, the unit test passes, otherwise, it fails, indicating that there is a problem somewhere in the system under test. These three unit test phases are also known as Arrange, Act and Assert, or simply AAA.

2. Unit Test VS Integration Test
The purpose of a unit test in software engineering is to verify the behavior of a relatively small piece of software, independently from other parts. Unit tests are narrow in scope, and allow us to cover all cases, ensuring that every single part works correctly.
On the other hand, integration tests demonstrate that different parts of a system **work together in the real-life environment**. They validate complex scenarios (we can think of integration tests as a user performing some high-level operation within our system), and usually require external resources, like databases or web servers, to be present.

3. What Makes a Good Unit Test?
    -   **Easy to write.**  Developers typically write lots of unit tests to cover different cases and aspects of the application’s behavior, so it should be easy to code all of those test routines without enormous effort.
    
    -   **Readable.**  The intent of a unit test should be clear. A good unit test tells a story about some behavioral aspect of our application, so it should be easy to understand which scenario is being tested and — if the test fails — easy to detect how to address the problem. With a good unit test, we can fix a bug without actually debugging the code!
    
    -   **Reliable.**  Unit tests should fail only if there’s a bug in the system under test. That seems pretty obvious, but programmers often run into an issue when their tests fail even when no bugs were introduced. For example, tests may pass when running one-by-one, but fail when running the whole test suite, or pass on our development machine and fail on the continuous integration server. These situations are indicative of a design flaw. Good unit tests should be reproducible and independent from external factors such as the environment or running order.
    
    -   **Fast.**  Developers write unit tests so they can repeatedly run them and check that no bugs have been introduced. If unit tests are slow, developers are more likely to skip running them on their own machines. One slow test won’t make a significant difference; add one thousand more and we’re surely stuck waiting for a while. Slow unit tests may also indicate that either the system under test, or the test itself, interacts with external systems, making it environment-dependent.
    
   -   **Truly unit, not integration.**  As we already discussed, unit and integration tests have different purposes. Both the unit test and the system under test should not access the network resources, databases, file system, etc., to eliminate the influence of external factors.

4. Indication of possible untestable code
4.1 Static Properties and Fields:
Static properties and fields or, simply put, global state, can complicate code comprehension and testability, by hiding the information required for a method to get its job done, by introducing non-determinism, or by promoting extensive usage of side effects. Functions that read or modify mutable global state are inherently impure.
4.2 Singletons:
Essentially, the Singleton pattern is just another form of the global state. Singletons promote obscure APIs that lie about real dependencies and introduce unnecessarily tight coupling between components. They also violate the Single Responsibility Principle because, in addition to their primary duties, they control their own initialization and lifecycle.
Singletons can easily make unit tests order-dependent because they carry state around for the lifetime of the whole application or unit test suite.
4.3 Static Methods:
Static methods are another potential source of non-deterministic or side-effecting behavior. They can easily introduce tight coupling and make our code untestable.

5. Terminology 
_Mock_  - A mock object is a fake object in the system that decides whether or not a unit test has passed or failed. A mock starts out as a Fake until it is asserted against.
_Stub_  - A stub is a controllable replacement for an existing dependency (or collaborator) in the system. By using a stub, you can test your code without dealing with the dependency directly. By default, a fake starts out as a stub.

6. Best Practices:
6.1 Naming your tests: 
    -   The name of the method being tested.
    -   The scenario under which it's being tested.
   -   The expected behavior when the scenario is invoked.
    ```csharp
    //Bad
    public void Test_Single() { 
    var stringCalculator = new StringCalculator(); 
    var actual = stringCalculator.Add("0"); 
    Assert.Equal(0, actual); 
    }
    //Better
    public void Add_SingleNumber_ReturnsSameNumber() { //Arrange  
    var stringCalculator = new StringCalculator(); 
    //Act  
    var actual = stringCalculator.Add("0"); 
    //Assert 
    Assert.Equal(0, actual); 
    }
    ```
    6.2 Write minimally passing tests:
The input to be used in a unit test should be the simplest possible in order to verify the behavior that you are currently testing. Tests that include more information than required to pass the test have a higher chance of introducing errors into the test and can make the intent of the test less clear. When writing tests you want to focus on the behavior. Setting extra properties on models or using non-zero values when not required, only detracts from what you are trying to prove.
    ```csharp
    //Bad
    public void Add_SingleNumber_ReturnsSameNumber() { 
    var stringCalculator = new StringCalculator(); 
    var actual = stringCalculator.Add("42"); 
    Assert.Equal(42, actual); 
    }
    //Better
    public void Add_SingleNumber_ReturnsSameNumber() { 
    //Arrange  
    var stringCalculator = new StringCalculator(); 
    //Act  
    var actual = stringCalculator.Add("0"); 
    //Assert 
    Assert.Equal(0, actual); 
    }
    ```
    6.3 Avoid magic strings
Naming variables in unit tests is as important, if not more important, than naming variables in production code. Unit tests should not contain magic strings.
    ```csharp
    //Bad
    public void Add_BigNumber_ThrowsException() { 
    var stringCalculator = new StringCalculator(); 
    Action actual = () => stringCalculator.Add("1001"); 
    Assert.Throws<OverflowException>(actual); 
    }
    //Better
    void Add_MaximumSumResult_ThrowsOverflowException() { 
    //Arrange  
    var stringCalculator = new StringCalculator(); 
    const  string MAXIMUM_RESULT = "1001"; 
    //Act 
    Action actual = () => stringCalculator.Add(MAXIMUM_RESULT); 
    //Assert 
    Assert.Throws<OverflowException>(actual); 
    }
    ```
   6.4 Avoid logic in tests
When writing your unit tests avoid manual string concatenation and logical conditions such as `if`, `while`, `for`, `switch`, etc.
When you introduce logic into your test suite, the chance of introducing a bug into it increases dramatically. The last place that you want to find a bug is within your test suite.
   ```csharp
    //Bad
    public void Add_MultipleNumbers_ReturnsCorrectResults() { 
    var stringCalculator = new StringCalculator(); 
    var expected = 0; 
    var testCases = new[] { "0,0,0", "0,1,2", "1,2,3" }; 
    foreach (var test in testCases) { 
    Assert.Equal(expected, 
    stringCalculator.Add(test)); 
    expected += 3; 
    } 
    }
    //Better
    [InlineData("0,0,0", 0)] 
    [InlineData("0,1,2", 3)] 
    [InlineData("1,2,3", 6)] 
    public void Add_MultipleNumbers_ReturnsSumOfNumbers(string input, int expected) { 
    //Arrange  
    var stringCalculator = new StringCalculator(); 
    //Act 
    var actual = stringCalculator.Add(input); 
    //Assert 
    Assert.Equal(expected, actual); 
    }
    ```
   https://andrewlock.net/creating-parameterised-tests-in-xunit-with-inlinedata-classdata-and-memberdata/
6.5 Avoid multiple asserts
When writing your tests, try to only include one Assert per test. Common approaches to using only one assert include:
    -   Create a separate test for each assert.
    -   Use parameterized tests.

    In most unit testing frameworks, once an assertion fails in a unit test, the proceeding tests are automatically considered to be failing. This can be confusing as functionality that is actually working, will be shown as failing.
    ```csharp
    //Bad
    public void Add_EdgeCases_ThrowsArgumentExceptions() { 
    Assert.Throws<ArgumentException>(() => stringCalculator.Add(null)); 
    Assert.Throws<ArgumentException>(() => stringCalculator.Add("a")); 
    }
    //Better
    [Theory] 
    [InlineData(null)] 
    [InlineData("a")] 
    public void Add_InputNullOrAlphabetic_ThrowsArgumentException(string input) { 
    //Arrange  
    var stringCalculator = new StringCalculator(); 
    //Act 
    Action actual = () => stringCalculator.Add(input); 
    //Assert 
    Assert.Throws<ArgumentException>(actual); 
    }
    ```
    6.6 Validate private methods by unit testing public methods:
In most cases, there should not be a need to test a private method. Private methods are an implementation detail. You can think of it this way: private methods never exist in isolation. At some point, there is going to be a public facing method that calls the private method as part of its implementation. What you should care about is the end result of the public method that calls into the private one.
