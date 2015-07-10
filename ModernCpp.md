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
* std::mutex::lock()
* std::mutex::try_lock()
* std::mutex::unlock()

// Reference qualifiers -> what in Korean?
// Primitive -> ?

```c++
#include <iostream>
```
>block quotes

* unordered 1
* unorderd 2std::atomic
std::atomic
std::atomic