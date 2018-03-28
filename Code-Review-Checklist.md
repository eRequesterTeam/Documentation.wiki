# Code Review Checklist
1. Run **ReSharper** Cleanup
2. Run **ReSharper** Inpect->this; fix issues
3. Fix all .NET warnings 
4. Verify code follows eRequester [Coding Standards](https://github.com/eRequesterTeam/Documentation/wiki/Coding-Standards)
5. Follows **eRequester** Architecture:
    - Queries are in Implementation Layer
    - Custom logic is in Custom classes
    - Business Logic is in the Framework
6. Follows OOP/OOD principles
    - Encapsulation: 
    - Abstraction
    - Inheritance
    - Polymorphism
7. Follows SOLID Design principles 
    - Single-Responsiblity
    - Open-Closed 
    - Liskov Substitution
    - Interface Segregation
    - Dependency Inversion 
8. Javascript Specific
    - Do not use YUI events, use jQuery events
    - Do not use built-in DOM functions like 'getElementByID' instead use jQuery selectors
    - Do Not use Type Coercion when comparing variables in an expression, instead use 'Strict Equality Comparisons' and cast your variables.


  Automated Refactoring
  - apply ReSharper suggestions for coding standards 
  - apply ReSharper cleanup where applicable
	
  Manual Refactoring
  - Reducing "Big If" statements
  - Creating enums for hard-coded integers
  - Renaming variables to accurately describe what they hold
  - Determine if initial code was the correct choice to solve the problem
  - Determine if the code could be updated with C# features that weren't available at time of original coding
  - Loops should be replaced with LINQ where appropriate
  - String manipulations should be evaluated to see if there's a Framework class to do the transformation
  - Non OO code that is too large to be refactored into objects should be refactored in place by:
     - Breaking data into local variables that describe accurately what it is/does
     - Organize existing code into discreet work (ie don't do everything at once)
