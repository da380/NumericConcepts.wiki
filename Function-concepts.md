# Concepts for Numeric Functions

The `Functions.hpp` header provides C++20 concepts for constraining callable entities (like lambdas, function pointers, or functors) based on the numeric type of their return value. These concepts, located in the `NumericConcepts` namespace, are essential for writing higher-order functions that operate on or accept other functions as arguments in a type-safe manner.

---

## Function Concepts

These concepts check if a type `F` can be invoked with a given set of arguments `Args...` and whether its return value meets certain criteria.

* **`Function<F, Value, Args...>`**: The most generic concept in this file. It checks if `F` is invocable with `Args...` and if the result is convertible to a specific `Value` type.

* **`IntegralFunction<F, Args...>`**: A concept for a function that returns an `Integral` value when called with `Args...`.

* **`RealFunction<F, Args...>`**: A concept for a function that returns a `Real` (floating-point) value.

* **`ComplexFunction<F, Args...>`**: A concept for a function that returns a `Complex` value.

* **`RealOrComplexFunction<F, Args...>`**: A concept for a function that returns either a `Real` or a `Complex` value.

* **`NumericFunction<F, Args...>`**: A broad concept for a function that returns any `Numeric` value (`Integral`, `Real`, or `Complex`).

---

## Usage Examples

### 1. A Higher-Order Function for any Numeric Function

This example shows how to write a function that takes another `NumericFunction` as an argument and applies it.

```cpp
#include "Functions.hpp"
#include <iostream>
#include <cmath>

using namespace NumericConcepts;

// This function takes any function that accepts a double and returns a numeric type.
void apply_and_print(NumericFunction<double> auto&& func, double value) {
    auto result = func(value);
    std::cout << "Function applied to " << value << " yields: " << result << std::endl;
}

void usage_example() {
    // OK: std::sin takes a double and returns a double (Numeric)
    apply_and_print(std::sin, 3.14159);

    // OK: A lambda returning an int (Numeric)
    apply_and_print([](double x){ return static_cast<int>(x * 2); }, 4.5);
    
    // OK: A lambda returning a complex number (Numeric)
    apply_and_print([](double x){ return std::complex(x, -x); }, 10.0);
}
```

### 2. Numerical Integration of a Real Function

Here, ```RealFunction``` is used to ensure that a numerical integration algorithm is only passed functions that return floating-point values, which is mathematically necessary for the algorithm to work.

```cpp
#include "Functions.hpp"
#include <iostream>

using namespace NumericConcepts;

// A simple numerical integration using the rectangle method.
// It requires the function 'f' to accept a double and return a Real value.
double integrate(RealFunction<double> auto&& f, double a, double b, int n_steps) {
    double step_size = (b - a) / n_steps;
    double area = 0.0;
    for (int i = 0; i < n_steps; ++i) {
        area += f(a + (i + 0.5) * step_size) * step_size;
    }
    return area;
}

void usage_example() {
    // OK: x^2 is a RealFunction
    auto square = [](double x){ return x * x; };
    double result = integrate(square, 0.0, 1.0, 1000);
    std::cout << "Integral of x^2 from 0 to 1 is approx: " << result << std::endl;

    // Fails to compile: returns an int, not a Real value
    // auto bad_func = [](double x){ return static_cast<int>(x); };
    // integrate(bad_func, 0.0, 1.0, 1000);
}
```