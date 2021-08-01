# Stuff to keep in mind when coding
Will mainly be referencing C++ Primer 5th edition

## Mixing unsigned and singed types
Expression that mix signed and unsigned values can yield surprising results when the signed value is negative. It is essential to remember that **signed values are automatically converted to unsigned**. 
### What is unsigned?
```cpp
unsigned int a = 123; //unsigned numbers are positive numbers, do u recall what u learn in DE?
```

## Initialize all pointers
**Uninitialized pointers are a common source of run-time errors.**
