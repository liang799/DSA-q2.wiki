# Understanding Jargons used in C++
Referenced from C++ Primer 5th edition

## Objects
C++ programmers tend to be cavalier in the use of the term *object*. Most generally **an object is a region of memory that can contain data and has a type**. So by definition, we will freely use the term *object* regardless of whether the object has built-in or class types, is named or unnamed or can be read or written.

## Class
In C++ we use classes to define our own data types. By defining types that mirror concepts in the problems we are trying to solve, we can make our programs easier to write, debug and modify.

## Initialize and assignment
An object that gets *initialized* gets the specified value at the moment it is created. Note that initialization and assignment are different in C++:
- Initialization happens when an object is given value when it is created. 
- Assignment obliterates an object's current values and replaces that values with a **new** one.

## Vector
- Vector is a collection of objects, all of which have the same type.
- Vector is a template, not a type. Types generated from vector must include the element type. For eg, `vector<int>`.


## Declaration and definition 
### Declaration: makes a name known to program
* A variable declaration specifies the types and name of a variable
### Definition: Creates the associated entity
* A variable definition is a declaration. 
* In addition to specifying the name and type, the definition also allocates storage and may provide the variable with an initial value
