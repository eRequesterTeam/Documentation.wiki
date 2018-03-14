# Code Quality

## Code Metrics
- Run every month(?)
- Geoff to design/maintain reports

## Code Reviews
- Pair developers each developer discusses approach during ticket and code reviews when shelved
  - Dan / Sam
  - Binh / Tuni
  - Virgil / Adrian
- Final Code Review approval is done by Doug or Robert

## Code Review Checklist
1. Run ReSharper Cleanup
2. Run ReSharper Inpect->This; fix issues
3. Fix any .NET warnings 
4. Verify code follows eRequester coding standards
5. Follows eRequester Architecture:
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

Inline Refactoring
Developers will be expected to achieve a defined level of refactoring when checking in code. 
  automated
	- apply ReSharper suggestions for coding standards 
	- apply ReSharper cleanup where applicable
	
  manual
  - Reducing "Big If" statements
  - Creating enums for hard-coded integers
  - Renaming variables to accurately describe what they hold
  - determine if initial code was the correct choice to solve the problem
  - determine if the code could be updated with C# features that weren't available at time of original coding
