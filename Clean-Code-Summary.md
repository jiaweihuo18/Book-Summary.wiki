### Use meaningful names:
* The names should reveal intent. 
* The name should tell you why it exists, what it does and how it is used.
* Be aware of using names which vary in small ways. It longer to spot the difference.
* Avoid noisy words like a and the to just make the variable name special.
* Use pronounceable names. You should be able to read it out comfortably to discuss it with other people.
* A class and object should have noun or noun phrase names. A class name should not be a verb.
* A method should have a verb or verb phrase. (get, set, is, post, save, delete)
* Pick one word per concept and stick with it. Get, retrieve, and fetch all mean the same thing.
* Use solution domain names like design pattern names.
* Use problem domain names.
* If variable names only belong to a function and the function is big, converting the function into a class to give clearer content meaning and further broke downs.
* Code should read like paragraphs and sentences.
* Replace magic numbers with named constant. It is a bad idea to have raw numbers in your code. You should hide them behind well-named constants.
* Choose names which reflect the level of abstraction.
* Use long names for long scopes.
* A name should describe side effects.

### Functions:
* Functions should be small. Functions should hardly ever be 20 lines long.
* Functions should not hold nested structures. The indent level of the function should not be greater than one or two.
* A function should do one thing.
* Every function should be followed by those at the next level of abstraction.
* Switch by definition will do many things but it should be buried in a low-level class and never repeat. It could be used to create polymorphic objects and is hidden behind an interface relationship.
* More than three arguments should be avoided where possible.
* Passing a boolean into a function is a bad practice
* When a function seems to need more than two or three arguments, it is likely that some of those arguments should be wrapped into a class of its own.
* Functions could have side effects of changing a variable. If it does so, it should reflect in the function name.
* In general output arguments should be avoided. If your function must change the state of something, have it change the state of its owning objects.
* Functions should either do something or return something but not both.
* Use exceptions instead of returned error codes, then the error processing code could be separated from the happy path code. Also, try-catch block should be extracted to a function which focuses on error processing and nothing else.
* The method of a class should be interested in the variables and functions of the class they belong to, and not the variables and functions of other classes. If it happens, it envies the scope of other classes and wishes it could be inside other classes.
* Selector arguments are just a lazy way to avoid splitting a large function into several small functions.
* Generally, you should prefer non-static method to static method. If you have to that, make sure that there is no chance that you will want it to behave polymorphically.
* Temporal couplings are often necessary but it should not be hidden. Exposing the temporal coupling by creating bucket brigade. Each function produces a result that the next function needs, so there is no reasonable way to call them out of order.
* The statement within a function should all be written at the same level of abstraction, which should be one level below the operation described by the name of the function. 

### Classes:
* Classes should be small. The count of responsibilities is used as guidance.
* The single responsibility principle states that a class or module should have one, and only one reason to change.
* The more variables a method manipulates the more cohesive that method is to its class. When classes lose cohesion, split them.
* Keep the class isolated from change. Initializing the dependent variables in a class in an init method to be able to mock it in the test.
* The base class should know nothing about their derivatives.

### Comments:
* One of the more common motivations for writing comments is bad code.  Try to explain yourself in the code.
* If you decide to write a comment, then spend the time necessary to make sure that is the best comment you could write.
* Avoid noise comments which restate the obvious and provide no new information. 
* Do not leave the commented code behind.
* If you find an obsolete comment, it is best to update it or get rid of it as soon as possible.
* Comments should say things that the code cannot say for itself. 

### Formatting;
* The vertical size of the file should hardly be more than 200 lines with an upper limit of 500 lines.
* Each line represents an expression or clause, and each group of lines represents a complete thought.
* Instance variables should be declared at the top of the class. Local variables should appear at the top of each function.
* If one function calls another, they should be vertically close, and the caller should be above the callee.

### Objects and data structures:
* The procedural code makes it easy to add new functions without changing the existing data structure. OO code makes it easy to add new classes without changing existing functions.

### Error handling:
* To make the calling cleaner, it is better to throw an exception when you encounter an error. Each exception that you throw should provide enough context to determine the source and location of the error.
* It is a good practice to wrap the third-party API and throw your own exception.
* If you are tempted to return nil from a method, consider throwing an exception or returning a special case object instead.

### Unit tests:
* Three laws of TDD: 1. You may not write production code until you have written a failing unit test. 2. You may not write more of a unit test than is sufficient to fail. 3. You may not write more production code than is sufficient to pass the current failing test.
* Test code is just as important as production code.
* It is unit tests that keep our code flexible, maintainable and reusable. 
* Readability makes the tests clean.
* Use build-operate-check pattern to split the test into three sections. The first part builds up the test data, the second part operates on that test data, and the third part checks that the operation yielded the expected results. 
* Each test should only test a single concept.
* F.I.R.S.T: 1. Tests should be fast. 2. Tests should be independent of each other. One test should not set up the conditions for the next test. 3. Tests should be repeatable in any environment. 4. Tests should be self-validating. 5. The tests should be written in a timely fashion. Unit tests should be written just before the production code.
* Test boundary conditions.

### Concurrency:
* Concurrency is a decoupling strategy. It helps us decouple what gets done from when it gets done. 
* Keep your concurrency-related code separate from other code.
* Take data encapsulation to heart: severely limit the access of any data that may be shared.
* Try to avoid synchronization and make threads be as independent as possible.
* Bugs in threaded code might exhibit their symptoms once in a thousand, or a million executions. Do not ignore system failure as one-offs.