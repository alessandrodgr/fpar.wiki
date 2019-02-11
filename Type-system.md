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
Of course these statement just define aliases for their right hand side, therefore they are not really necessary even though they make code cleaner.

Each instantiation always has `size_t` and `bool` as base types, so you don't have to specify them.

## Usage
Once the types have been defined, you can declare variable in the expected way. For example, given that we have the above definition for numeric types, we can do:
```cpp
Number x = 42;
Number y = 3.14;
Number z; // Bottom
auto s = Sequence<Number>({x, y, z});
```
### Bottom type
Variable `z` doesn't have a value. In general, every non initialised variable is bottom. One equivalent way to declare a variable that has no value is to assign `Bottom` to it:
```
Number z = Bottom;
```
`Bottom` is a special constant and it is always part of the type system. You can assign it, but also pass it as an argument or return it from functions.

### Sequence type