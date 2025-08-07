# The Evolution of a C++ Developer 

Inspired by the Go version in [“The Evolution of a Programmer”](https://github.com/SuperPaintman/the-evolution-of-a-go-programmer/tree/master). 

```quote
If it works, is simple, readable, and doesn’t try to solve all problems for all people — you have reached C++ Nirvana.
```

## 🧑‍🎓 Junior C++ Developer
```cpp
int factorial(int n) {
    int res = 1;
    for (int i = 1; i <= n; ++i) {
        res *= i;
    }
    return res;
}
```


## 🧠 Functional C++ Developer
```cpp
int factorial(int n) {
    return (n == 0) ? 1 : n * factorial(n - 1);
}
```


## 🧰 Template C++ Developer (The Classy Dev)

```cpp
template <typename T>
T factorial(T n) {
    T res = 1;
    for (T i = 1; i <= n; ++i) {
        res *= i;
    }
    return res;
}
```

## 🧵 Multithreaded C++ (The Optimistic Dev)
```cpp
#include <thread>

int partial_factorial(int start, int end) {
    int res = 1;
    for (int i = start; i <= end; ++i) {
        res *= i;
    }
    return res;
}

int factorial(int n) {
    int mid = n / 2, res1 = 1, res2 = 1;

    std::thread t1([&]() { res1 = partial_factorial(1, mid); });
    std::thread t2([&]() { res2 = partial_factorial(mid + 1, n); });

    t1.join();
    t2.join();

    return res1 * res2;
}
```


## 🧵🔁 Coroutine C++20 (The Fancy Dev)
```cpp
#include <coroutine>
#include <iostream>

struct Generator {
    struct promise_type;
    using handle_type = std::coroutine_handle<promise_type>;

    struct promise_type {
        int current;
        std::suspend_always yield_value(int value) {
            current = value;
            return {};
        }
        std::suspend_always initial_suspend() { return {}; }
        std::suspend_always final_suspend() noexcept { return {}; }
        Generator get_return_object() { return Generator{handle_type::from_promise(*this)}; }
        void return_void() {}
        void unhandled_exception() {}
    };

    handle_type coro;

    Generator(handle_type h) : coro(h) {}
    ~Generator() { coro.destroy(); }

    bool next() {
        coro.resume();
        return !coro.done();
    }

    int value() const {
        return coro.promise().current;
    }
};

Generator factorial_stream(int n) {
    int result = 1;
    for (int i = 1; i <= n; ++i) {
        result *= i;
        co_yield result;
    }
}
```

## 🏗️ OOP & Design Pattern Enthusiast (The Old-School Dev)
```cpp
class IFactorial {
public:
    virtual int calculate() = 0;
    virtual ~IFactorial() = default;
};

class FactorialImpl : public IFactorial {
    int n;
public:
    FactorialImpl(int n) : n(n) {}
    int calculate() override {
        return (n == 0) ? 1 : n * FactorialImpl(n - 1).calculate();
    }
};
```

## 🧙‍♂️ Senior C++ Developer
```cpp
int factorial(int n) {
    int res = 1;
    for (int i = 2; i <= n; ++i)
        res *= i;
    return res;
}
```
