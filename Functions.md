#### Table of Contents  

* [Code style](#code-style)
* [Library functions](#library-functions)
  * [Logical/arithmetic operators](#logicalarithmetic-operators)
  * [Sequence manipulation](#sequence-manipulation)
  * [General purpose](#general-purpose)

***

**fpar** implements every primitive function described by Backus, from logical/arithmetic operators to sequences manipulation functions. 

## Code style

Usually a function takes (a constant reference to) an `Object` and returns an `Object`. These functions are somehow polymorphic, meaning that they can be used with every instantiation of the type system (see [here](../type-system#instantiation)).

Every function is **unary**, the only way to pass more than one argument is to pass a sequence of objects.

That said, a function in fpar usually would look like this:
```cpp
template <typename T>
T foo (const& T x) {
  // bottom check
  if (x.isBottom()) return Bottom;

  // body
  ...
}
```
From this skeleton we can rule out some guidelines:
* a function is usually a template because we want it to be compatible with every instantiation of the type system
* the first statement is a bottom check if we want our system to be _bottom preserving_ (see [Backus 11.2.3](https://github.com/alessandrodgr/fpar/blob/master/backus_turingaward_lecture.pdf))
* the only argument is a reference such that there is no overhead in parameter passing
* the only argument is a constant to enforce _const-correctness_ and immutability

## Library functions

### Logical/arithmetic operators

### Sequence manipulation

### General purpose