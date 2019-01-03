Coding Standard 
```csharp

```

**Naming Conventions**
#### 1. Do use PascalCasing for class names and method names:

```csharp
public class ClientActivity
{
  public void ClearStatistics()
  {
    //...
  }
  public void CalculateStatistics()
  {
    //...
  }
}
```
#### 2. Do use camelCasing for method arguments and local variables:
```csharp
public class UserLog
{
  public void Add(LogEvent logEvent)
  {
    int itemCount = logEvent.Items.Count;
    // ...
  }
}
```
#### 3. Do not use Hungarian notation or any other type identification in identifiers
```csharp
// Correct
int counter;
string name;    
// Avoid
int iCounter;
string strName;
```
#### 4. Do not use Screaming Caps for constants or readonly variables:
```csharp
// Correct
public static const string ShippingType = "DropShip";    
// Avoid
public static const string SHIPPINGTYPE = "DropShip";
```
#### 5. Use meaningful names for variables. The following example uses seattleCustomers for customers who are located in Seattle:
```csharp
var seattleCustomers = from cust in customers
  where cust.City == "Seattle" 
  select cust.Name;
```
#### 6. Avoid using Abbreviations. Exceptions: abbreviations commonly used as names, such as Id, Xml, Ftp, Uri:
```csharp
// Correct
UserGroup userGroup;
Assignment employeeAssignment;     
// Avoid
UserGroup usrGrp;
Assignment empAssignment; 
// Exceptions
CustomerId customerId;
XmlDocument xmlDocument;
FtpHelper ftpHelper;
UriPart uriPart;
```
#### 7. Do use PascalCasing for abbreviations 3 characters or more (2 chars are both uppercase):
```csharp
HtmlHelper htmlHelper;
FtpTransfer ftpTransfer;
UIControl uiControl;
```
#### 8. Do not use Underscores in identifiers. Exception: you can prefix private static variables with an underscore:
```csharp
// Correct
public DateTime clientAppointment;
public TimeSpan timeLeft;    
// Avoid
public DateTime client_Appointment;
public TimeSpan time_Left; 
// Exception (Class field)
private DateTime _registrationDate;
```
#### 9. Do use predefined type names instead of system type names like Int16, Single, UInt64, etc:
```csharp
// Correct
string firstName;
int lastIndex;
bool isSaved;
// Avoid
String firstName;
Int32 lastIndex;
Boolean isSaved;
```
#### 10. Do use implicit type var for local variable declarations. Exception: primitive types (int, string, double, etc) use predefined names:
```csharp
var stream = File.Create(path);
var customers = new Dictionary();
// Exceptions
int index = 100;
string timeSheet;
bool isCompleted;
```
#### 11. Do use noun or noun phrases to name a class:
```csharp
public class Employee
{
}
public class BusinessLocation
{
}
public class DocumentCollection
{
}
```
#### 12. Do prefix interfaces with the letter I. Interface names are noun (phrases) or adjectives:
```csharp
public interface IShape
{
}
public interface IShapeCollection
{
}
public interface IGroupable
{
}
```
#### 13. Do organize namespaces with a clearly defined structure:
```csharp
// Examples
namespace Company.Product.Module.SubModule
{
}
namespace Product.Module.Component
{
}
namespace Product.Layer.Module.Group
{
}
```
#### 14. Do declare all member variables at the top of a class, with static variables at the very top:
```csharp
// Correct
public class Account
{
  public static string BankName;
  public static decimal Reserves;      
  public string Number { get; set; }
  public DateTime DateOpened { get; set; }
  public DateTime DateClosed { get; set; }
  public decimal Balance { get; set; }     
  // Constructor
  public Account()
  {
    // ...
  }
}
```
#### 15. Do use singular names for enums:
```csharp
public enum Color
{
  Red,
  Green,
  Blue,
  Yellow,
  Magenta,
  Cyan
}
```
#### 16. Do not explicitly specify a type of an enum or values of enums:
```csharp
public enum Direction
{
  North,
  East,
  South,
  West
}
```
#### 17. Do not use an "Enum" suffix in enum type names:
```csharp
// Don't
public enum CoinEnum
{
  Penny,
  Nickel,
  Dime,
  Quarter,
  Dollar
} 
// Correct
public enum Coin
{
  Penny,
  Nickel,
  Dime,
  Quarter,
  Dollar
}
```
#### 18. Do use suffix Exception at creation of the new classes comprising the information on exception:
```csharp
// Correct
public class BarcodeReadException : System.Exception
{
}
```

**Coding Style**
1. Formatting:
1.1 Never declare more than 1 namespace per file.
1.2 Avoid putting multiple classes in a single file.
1.3 Always place curly braces ({ and }) on a new line.
1.4 Declare each variable independently – not in the same statement.
1.5 Group internal class implementation by type in the following order: a. Member variables. b. Constructors & Finalizers. c. Nested Enums, Structs, and Classes. d. Properties e. Methods
1.6 Sequence declarations within type groups based upon access modifier and visibility: a. Public b. Protected c. Internal d. Private
1.7 Only declare related attribute declarations on a single line, otherwise stack each attribute as a separate declaration:
```csharp
// Bad! 
[Attrbute1, Attrbute2, Attrbute3] public class MyClass {…} 
// Good! 
[Attrbute1, RelatedAttribute2] [Attrbute3] [Attrbute4] public class MyClass {…}
```
2. Code Commenting 
2.1 Use inline-comments to explain assumptions, known issues, and algorithm insights.
2.2 Do not use inline-comments to explain obvious code. Well written code is self documenting.
2.3 Only use comments for bad code to say “fix this code” – otherwise remove, or rewrite the code!
3. Language usage
3.1 Generics: Prefer Generic Types over standard or strong-typed classes.
3.2 Methods: Use a maximum of 7 parameters.
3.3 Ternary conditions: Avoid complex conditions.
3.4 Foreach Statements: Do not modify enumerated items within a foreach statement.
3.5 Exceptions: Do not use exceptions for flow control. Use throw; not throw e; when re-throwing. Only catch what you can handle. Use validation to avoid exceptions.
3.6 Events: Always check for null before invoking.
3.7 Avoid mutual references between assemblies.
3.8 Do not omit access modifiers. Explicitly declare all identifiers with the appropriate access modifier instead of allowing the default.
```csharp
// Bad! 
Void WriteEvent(string message) {…} 
// Good! 
private Void WriteEvent(string message) {…}
```
4. Variables & Types
4.1 Try to initialize variables where you declare them.
4.2 Always choose the simplest data type, list, or object required.
4.3 Only declare member variables as private. Use properties to provide access to them with public, protected, or internal access modifiers.
4.4 Only use long for variables potentially containing values too large for an int.
4.5 Try to use double for fractional numbers to ensure decimal precision in calculations.
4.6 Try to use decimal when fractional numbers must be rounded to a fixed precision for calculations. Typically this will involve money.
4.7 Only use float for fractional numbers that will not fit double or decimal.
4.8 Avoid using float unless you fully understand the implications upon any calculations.
4.9 Avoid using inline numeric literals (magic numbers). Instead, use a Constant or Enum.
4.10 Declare readonly or static readonly variables instead of constants for complex types.
4.11 Avoid direct casts. Instead, use the “as” operator and check for null.
```csharp
object dataObject = LoadData(); DataSet ds = dataObject as DataSet; if(ds != null) {…}
```
4.12 Prefer String.Format() or StringBuilder over string concatenation.
4.13 Do not compare strings to String.Empty or “” to check for empty strings. Instead, compare by using String.Length == 0.

5. Flow Control
5.1 Avoid creating recursive methods. Use loops or nested loops instead.
5.2 Do not modify enumerated items within a foreach statement.
5.3 Avoid evaluating Boolean conditions against true or false.
```csharp
// Bad! 
if (isValid == true) {…} 
// Good! 
if (isValid) {…}
```
5.4 Avoid compound conditional expressions – use Boolean variables to split parts into multiple manageable expressions.
```csharp
// Bad! 
if (((value > _highScore) && (value != _highScore)) && (value < _maxScore)) {…} // Good! 
isHighScore = (value >= _highScore); isTiedHigh = (value == _highScore); isValid = (value < _maxValue); if ((
```
5.5 Only use switch/case statements for simple operations with parallel conditional logic.
5.6 Prefer nested if/else over switch/case for short conditional sequences and complex conditions.
5.7 Prefer polymorphism over switch/case to encapsulate and delegate complex operations.

6. Exceptions 
6.1 Do not use try/catch blocks for flow-control.
6.2 Avoid nesting a try/catch within a catch block.
6.3 Order exception filters from most to least derived exception type.
6.4 Always use validation to avoid exceptions.
6.5 Avoid defining custom exception classes. Use existing exception classes instead.

7. Events, Delegates & Threading 
7.1 Always check Event & Delegate instances for null before invoking.

8. Object Composition
8.1 Avoid overuse of the public access modifier. Typically fewer than 10% of your types and members will be part of a public API, unless you are writing a class library.
8.2 Consider using internal or private access modifiers for types and members unless you intend to support them as part of a public API.
8.3 Try to replace large parameter-sets (> than 5 parameters) with one or more class or struct parameters – especially when used in multiple method signatures.
8.4 Always validate an enumeration variable or parameter value before consuming it. They may contain any value that the underlying Enum type (default int) supports.
```csharp
public static bool TryParseEnum<TEnum>(this int enumValue, out TEnum retVal)
{
 retVal = default(TEnum);
 bool success = Enum.IsDefined(typeof(TEnum), enumValue);
 if (success)
 {
  retVal = (TEnum)Enum.ToObject(typeof(TEnum), enumValue);
 }
 return success;
}
```
9. Object Model & API Design
9.1 Do the simplest thing that works, then refactor when necessary.
9.2 Avoid unexpected side-affects when properties, methods, and constructors are invoked.
9.3 Always separate presentation layer from business logic.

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
[InlineData("a")] public void Add_InputNullOrAlphabetic_ThrowsArgumentException(string input) { 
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

**Definition of Done** 
Definition of done is crucial to an [agile team](https://apiumhub.com/tech-blog-barcelona/building-agile-team/). It is key to delivering high quality product and satisfying your management or client in terms of project management and results. To achieve this, you need to ensure that you are delivering features that are truly done, not only in terms of functionality but in terms of quality as well. Also, what is important to mention here is that sometimes features are iterative, there is always something to add or to check, so this definition of “done” is extremely important to understand to be on the same wave with your team. As it is easy to say but difficult to do, our agile team prepared definition of done examples, which will probably help you with your current project.

DoD is a checklist of features and activities, for example, writing code, coding comments, unit testing, integration testing, release notes, design documents, etc. that adds or demonstrates value to the product. Focusing on value-added steps allows the team to focus on what must be completed in order to build working software while eliminating wasteful activities that only complicate software development efforts.

Let’s look at different types of DoD, according to Scrum Alliance, there are three main types:

-   Definition of Done for a feature ( user story or product backlog item)
-   Definition of Done for a sprint (collection of features developed within a sprint)
-   Definition of Done for a release (potentially shippable state)

1. **Definition of Done checklist for User Story**
-   Produced code for presumed functionalities
-   User Acceptance Criteria of User Story met
-   Project builds without errors
-   Unit tests written and passing
-   Peer Code Review performed
-   Project deployed on the UAT environment identical to production platform
-   Tests on devices/browsers passed
-   QA performed & issues resolved
-   Feature ok-ed by UX designer
-   Feature ok-ed by Product Owner
-   Documentation updated

2. **Definition of Done checklist for Sprint**
-   DoD of each single User story, included in the Sprint are met
-   “to do’s” are completed
-   All unit tests passing
-   Product backlog updated
-   Project deployed on the test environment identical to production platform
-   Tests on devices/browsers listed in documentation passed
-   Tests of backward compatibility passed
-   The performance tests passed
-   All bugs fixed
-   Sprint marked as ready for the production deployment by the Product Owner

3. **Definition of Done checklist for Release**
-   Code Complete
-   Environments are prepared for release
-   All  unit & functional tests are green
-   All the acceptance criterias are met
-   QA is done & all issues resolved
-   All “To Do” annotations must have been resolved
-   OK from the team: UX designer, developer, software architect, project manager, product owner, QA, etc.
-   Check that no unintegrated work in progress has been left in any development or staging environment.
-   Check that continuous integration is verified and working




