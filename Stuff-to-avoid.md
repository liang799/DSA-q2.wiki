# Stuff avoid when coding
Will mainly be referencing C++ Primer 5th edition

## Mixing unsigned and singed types
Expression that mix signed and unsigned values can yield surprising results when the signed value is negative. It is essential to remember that **signed values are automatically converted to unsigned**. 
### What is unsigned?
```cpp
unsigned int a = 123; //unsigned numbers are positive numbers, do u recall what u learn in DE?
```

## Not initializing all pointers
**Uninitialized pointers are a common source of run-time errors.** 

As with any other uninitialized variable, what happens when we use an uninitialized pointer is **undefined**. Using an uninitialized pointer almost always results in run-time crash. However, debugging the resulting crashes can be surprisingly hard.
  
**There is no way to distinguish a valid address from an invalid one formed from the bits that happen to be in the memory in which the pointer was allocated.**
### Example of an uninitialized pointer
```cpp
int *p3;
```