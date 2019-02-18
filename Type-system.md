#### Table of Contents  
* [Instantiation](#instantiation)
* [Usage](#usage)
  * [Bottom type](#bottom-type)
  * [Sequence type](#sequence-type)
  * [Signatures](#signatures)
* [Type safety](#type-safety)

***

**fpar** provides an implementation of FP type system as described by Backus, meaning that there is a single polymorphic and recursive type `Object` that can be:
* an atom (base type such as integer, floats, strings, user-defined classes...)
* `Bottom` (type with no values)
* a `Sequence` of objects

## Instantiation
Before writing a program in fpar you have to _instantiate_ the type system, meaning that you have to specify which are the base types. A clean way to do so is to write global statements like these:
```cpp
using Number = Object<int, float, double>; // support numeric types

using Basic = Object<int, float, char, std::string>; // support basic types

using Animal = Object<Dog, Zebra, Ant>; // support for custom classes 
```
Of course these statements just define aliases for their right hand side, therefore they are not really necessary even though they make code cleaner.

Each instantiation always has `size_t` and `bool` as base types, so you don't have to specify them.

## Usage
Once the types have been defined, you can declare variable in the expected way. For example, given that we have the above definition for numeric types, we can do:
```cpp
Number x = 42;
Number y = 3.14;
Number z; // Bottom
auto s = Sequence<Number>({x, y, z});
```
To use atomic values you can cast, assign or pass objects to functions/operators that accept the value encapsulated in them:
```cpp
Number x = 40;
std::cout << (x + 2) << std::endl; // prints 42
```
### Bottom type
Variable `z` doesn't have a value. In general, every non initialised variable is bottom. One equivalent way to declare a variable that has no value is to assign `Bottom` to it:
```
Number z = Bottom;
```
`Bottom` is a special constant and it is always part of the type system. You can assign it, but also pass it as an argument or return it from functions. It can be used to signals errors in a computation.

### Sequence type
Sequences are **immutable** data structures that store sequences of objects, and by the recursive definition of `Object` they also are objects themselves.
Being immutable implies that every update operation doesn't change the internal state of the structure but instead it returns an updated version (copy) of it.
```cpp
auto s = Sequence<Number>({x, y, z});
s.push_back(23); // the result is just lost
assert(s.size() == 3); // last push didn't change the internal state
s = s.push_back(9.99); // assignment makes the operation effectful
assert(s.size() == 4);
```
As you can see from the example, an update operation on a sequence changes its state only if the result is assigned back to it. Of course, in a batch update this could result in useless short-lived copies and for this reason, _move semantics_ comes to the rescue:
```cpp
Sequence<Number> s(); // empty 
for (int i = 0; i < n; i++) {
  std::move(s).push_back(i); // s as an rvalue can be mutably updated
}
assert(s.size() == n); // n elements added
```
Notice that, technically, sequences are homogenous: they can store only elements of a specific type (e.g. `Number`). Practically they are **heterogenous** since in fpar a single `Object` instantiation is a set of multiple types.

Finally, notice that operations on sequences are pretty idiomatic with respect to STL containers, meaning that most operation available on vectors, deques and so on are also available for sequences (in an immutable semantics). In particular, they are implemented as [flex vectors](https://sinusoid.es/immer/containers.html#flex-vector) from the immer library. To know more on how they work refer to immer documentation.

### Signatures
As a strongly typed programming language, types of course play a role also in functions signatures. Since fpar is implemented as a eDSL, function declaration is _borrowed_ by C++ so we can declare them in the expected way:
```cpp
Number add (Number x, Number y) {
  return (int)x + (int)y;
}
```

## Type safety
Type safety is assured by type checking both at runtime and compile time. For example, the compiler can tell if your using the instantiated type correctly or not:
```cpp
Number x = "hello";  // error at compile time
```
If something like this happens at runtime, then an exception is thrown:
```cpp
Number x = 5;
try {
  std::cout << (float)x;
} catch ( const std::bad_variant_access&) {
  // x is not a float, accessing to it as a float is illegal
}
```
In general, other than the exception mechanism, every object has three functions that perform type checking at runtime:
* `isBottom` checks if the object has no value (bottom)
* `isSequence` checks if the object represents a sequence
* `is<T>` checks if the object contains an atom of type `T`