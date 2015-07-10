## auto

```C++
int x; // valid
auto x; // error! initializer required
auto x = 0; // fine
```
The type "auto" must be initialized when it is declared.

## { } and ( ) , bracelets and parentheses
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

## Prefer nullptr to 0 and NULL
c++'s primary policy is that 0 is int, not a pointer.

```c++
void f(int);
void f(bool);
void f(void*);

f(0); // calls f(int) overload, not f(void*)
f(NULL); // typically calls f(int) overload. Never calls f(void*)
f(nullptr); // calls f(void*) overload. No ambiguity
```

## lvalue vs. rvalue
* lvalue : 단일 식을 넘어 지속되는 객체를 참조. 이름이 있는 객체.
* rvalue : 사용하는 식 이외에는 유지되지 않는 임시 값.

## functions' reference qualifiers
```c++
class Widget {
public:
    …
    void doWork() &; // applies only when *this is an lvalue
    void doWork() &&; // aplies only when *this is an rvalue
};

Widget makeWidget(); // factory function (returns rvalue)
Widget w; // normal object (an lvalue)
…
w.doWork(); // calls Widget::doWork &
makeWidget().doWork(); // calls Widget::doWork &&
```
Currently, usage is not clear for me.
a link that might be helpful.
http://stackoverflow.com/questions/28026352/is-there-any-real-use-case-for-functions-reference-qualifiers#_=_

## std::mutex
std::mutex is a synchronization primitive that can be used to protect shared data from being simultaneously accessed by multiple threads.
```c++
std::mutex::lock(); // locks the mutex, blocks if the mutex is not available.
std::mutex::try_lock(); // tries to lock the mutex, returns if the mutex is not available.
std::mutex::unlock(); // unlocks the mutex.
```

## mutable

## Declare functions noexcept whenever possible.
```c++
int f(int x) throw(); // no exceptions from f: c++98 style
int f(int x) noexcept; // no exceptions from f: c++11 style
```
runtime시 exception이 f를 남겨둔다면 f의 exception specification은 violated된다.
With the c++98 approach, the call stack is unwound to to f's caller, and program execution is terminated.
With the C++11 approach, the stack is only possibly unwound before program execution is terminated.(?)

noexcept function에서는, optimizers가 runtime stack을 unwindable state으로 유지할 필요도 없다.(?)

```C++
RetType function(params) noexcept; // most optimizable
RetType function(params) throw(); // less optimizable
RetType function(params) // less optimizable
```

## std::unique_ptr
use for exclusive-ownership resource management
Same size as a raw pointer.
Copying std::unique_ptr is not allowed, thus is a move-only type.

## std::shared_ptr
use std::weak_ptr for std::shared_ptr-like that can dangle. (dangling pointer problem)
By just using raw pointers, it is impossible to know if the referenced data has been de-allocated or not.
However, by letting a shared_ptr manage the data, and supplying weak_ptr to users of data, the users can check validity of the data by calling expired() or lock(). This is especially useful for implementing cache function.

And you could not do this with shared_ptr alone, because all shared_ptr<_> instances shares the ownership of the data which is not removed before all instances of smart_ptr<_> is removed.(?)

good example from Stackoverflow 
http://stackoverflow.com/questions/12030650/when-is-stdweak-ptr-useful
```c++
#include <iostream>
#include <memory>


int main( void )
{
    // OLD, problem with dangling pointer
    //
    // PROBLEM: ref will point to undefined data!
    //
    int* ptr = new int(10);
    int* ref = ptr;
    delete ptr;


    // NEW, 
    //
    // SOLUTION: check expired() or lock() to determine if pointer is valid
    //

    // empty definition
    std::shared_ptr<int> sptr;

    // takes ownership of pointer
    sptr.reset( new int );
    *sptr = 10;

    // get pointer to data without taking ownership
    std::weak_ptr<int> weak1 = sptr;

    // deletes managed object, acquires new pointer
    sptr.reset( new int );
    *sptr = 5;

    // get pointer to new data without taking ownership
    std::weak_ptr<int> weak2 = sptr;


    //
    // weak1 is expired!
    //
    if ( auto tmp = weak1.lock() )
    {
        std::cout << *tmp << '\n';
    }
    else
    {
        std::cout << "weak1 is expired\n";
    }


    //
    // weak2 points to new data (5)
    //
    if ( auto tmp = weak2.lock() )
    {
        std::cout << *tmp << '\n';
    }
    else
    {
        std::cout << "weak2 is expired\n";
    }

}
```

## std::move
The std::move is the c++11 way to use move semantics.
It converts its argument to a type of rvalue.

It's a new C++ way to avoid copies. For example, using a move constructor, a std::vector could just copy its internal pointer to data to the new object, leaving the moved object in an incorrect state, avoiding to copy all data. This would be C++-valid.

## std::forward
http://stackoverflow.com/questions/28828159/usage-of-stdforward-vs-stdmove
std::move requires only a function argument , while std::forward requires both a function argument and a template type argument.


## Bitfields
```c++
struct IPv4Header {
    std::uint32_t version:4,
                  IHL:4,
                  DSCP:6,
                  ECN:2,
                  totalLength:16;
    …
};
```

>block quotes
// Reference qualifiers -> what in Korean?
// Primitive -> ?