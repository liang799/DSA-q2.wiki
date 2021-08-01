# List of best practices for C++
Mainly referencing C++ primer book.

## Deciding which Type to Use
- Use an `unsigned` type when you know that the values **cannot be negative**.
- Use `int` for integer arithmetic. `short` is usually too small and, in practice, `long` often has the same size as `int`. If your data values are larger than the minimum guaranteed size of an `int`, then use `long long`.
- Don't use plain `char` or `bool` in arithmetic expressions. Use them only to hold characters or truth values. Computations using `char` are especially problematic because `char` is `signed` on some machines and `unsigned` on others. If you need a tiny integer, **explicitly** specify either `signed char` or `unsigned char`.
- Use `double` for floating-point computations; `float` usually does not have enough precision, and the cost of double-precision calculations vs single-precision is negligible. In fact, on some machines, double-precision operations are faster than single. The precision offered by `long double` usually is unnecessary and often entails considerable run-time cost. 

## Conventions for Variable Names
- An identifer should give some indication of its meaning.
- Variable names normally are lowercase - `index`, not `Index` or `INDEX`.
- Like `Sales_item`, classes we define usually begin with an uppercase letter.
- Identifiers with multiple words should visually distinguish each word, for eg, `student_loan` or `studentLoan`, not `studentloan`

## Define Variables where you first use them
It is usually a good idea to define the variable/object near the point at which the var/obj is first used. Doing so improves readability by making it easy to find the definition of the variable. More importantly, it is often easier to give the variable a useful initial value when variable is defined close to where it is first used.

## Jargons
### Objects
C++ programmers tend to be cavalier in the use of the term *object*. Most generally **an object is a region of memory that can contain data and has a type**. 
### Initialize and assignment
An object that gets *initialized* gets the specified value at the moment it is created. Note that initialization and assignment are different in C++:
- Initialization happens when an object is given value when it is created. 
- Assignment obliterates an object's current values and replaces that values with a **new** one.
### Declaration and definition 
#### Declaration: makes a name known to program
* A variable declaration specifies the types and name of a variable
#### Definition: Creates the associated entity
* A variable definition is a declaration. 
* In addition to specifying the name and type, the definition also allocates storage and may provide the variable with an initial value
