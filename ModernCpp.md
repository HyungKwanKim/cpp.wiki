## auto

```C++
int x; // valid
auto x; // error! initializer required
auto x = 0; // fine
```
The type "auto" must be initialized when it is declared.

## {} and () 
```c++
int x{0}; // fine
int y = 0; // fine
int z(0); // error
```

## std::atomic
```C++
std::atomic<int> ai1{0}; // fine
std::atomic<int> ai2(0); // fine
std::atomic<int> ai3 = 0; // error, atomic object is uncopyable
```
Objects of atomic type is free from data races. If one thread writes to an atomic object, while another thread reads from it, the behavior is well-defined. Also, accesses to atomic objects establish inter-thread synchronizations.

## about emacs

```c++
#include <iostream>
```
>block quotes

* unordered 1
* unorderd 2std::atomic
std::atomic
std::atomic
