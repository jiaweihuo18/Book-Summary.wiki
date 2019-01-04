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
    if (((value > _highScore) && (value != _highScore)) && (value < _maxScore)) {…} 
    // Good! 
    isHighScore = (value >= _highScore); 
    isTiedHigh = (value == _highScore); 
    isValid = (value < _maxValue); if ((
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