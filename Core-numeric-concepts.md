# Core numeric concepts

The `Numeric.hpp` header provides a set of C++20 concepts within the `NumericConcepts` namespace. These concepts are designed to constrain template parameters to various numeric types, helping to write more robust, readable, and type-safe generic code.

---

## Core Type Concepts

These concepts categorize types into fundamental numeric groups.

* **`Integral<T>`**: Checks if a type `T` is an integral type (e.g., `int`, `char`, `bool`, `long long`). It is an alias for `std::integral<T>`.

* **`Real<T>`**: Confirms if `T` is a floating-point type (`float`, `double`, `long double`). It is an alias for `std::floating_point<T>`.
    * **`Float<T>`**: A more specific concept that checks if `T` is exactly `float`.
    * **`Double<T>`**: Checks if `T` is exactly `double`.
    * **`LongDouble<T>`**: Checks if `T` is exactly `long double`.

* **`Complex<T>`**: Verifies if `T` is a specialization of `std::complex`, such as `std::complex<float>` or `std::complex<double>`.

---

## Composite Concepts

These concepts combine the basic type traits to create more expressive and broader constraints.

* **`RealOrComplex<T>`**: A broader concept that is satisfied if `T` is either a `Real` or a `Complex` type.

* **`Numeric<T>`**: The most general concept in this file. It is satisfied if a type `T` is `Integral`, `Real`, or `Complex`.

---

## Utility and Meta-Concepts

This header also defines utilities for working with numeric types, particularly for handling mixed real/complex arithmetic based on precision.

* **`RemoveComplex<T>`**: A type alias that extracts the underlying floating-point type of a `RealOrComplex` type.
    * If `T` is `std::complex<U>`, `RemoveComplex<T>` resolves to `U`.
    * If `T` is already a real type, `RemoveComplex<T>` resolves to `T`.

* **`SamePrecision<T, Ts...>`**: A concept that evaluates to `true` if a list of one or more `RealOrComplex` types all share the same underlying floating-point precision. This is useful for mixing types like `double` and `std::complex<double>` in operations.

---

## Usage Examples

Here are a few examples of how these concepts can be used to constrain function templates.

### 1. A function that accepts any numeric type

```cpp
#include "Numeric.hpp"
#include <iostream>

using namespace NumericConcepts;

template <Numeric T>
void print_numeric_value(T value) {
    std::cout << "Numeric value: " << value << std::endl;
}

void usage_example() {
    print_numeric_value(42);                  // OK: int is Integral
    print_numeric_value(3.14f);               // OK: float is Real
    print_numeric_value(std::complex(1.0, 2.0)); // OK: std::complex<double> is Complex
    // print_numeric_value("hello");          // Fails: const char* is not Numeric
}
```

### 2. A function that operates only on real (floating point) numbers:

```cpp
#include "Numeric.hpp"
#include <cmath>

using namespace NumericConcepts;

template <Real T>
T square_root(T value) {
    return std::sqrt(value);
}

void usage_example() {
    auto val1 = square_root(9.0);   // OK: double is Real
    // auto val2 = square_root(9);  // Fails: int is not Real
}
```

### 3. A function requiring multiple types to have the same precision

```cpp
#include "Numeric.hpp"
#include <complex>

using namespace NumericConcepts;

// This function can add a double to a std::complex<double>
// or a float to a std::complex<float>, but not a double to a std::complex<float>.
template <RealOrComplex T1, RealOrComplex T2>
requires SamePrecision<T1, T2>
auto add_with_same_precision(T1 a, T2 b) {
    return a + b;
}

void usage_example() {
    std::complex<double> c_double(1.0, 2.0);
    double r_double = 3.0;

    std::complex<float> c_float(1.0f, 2.0f);
    float r_float = 3.0f;

    // OK: both have <double> precision
    add_with_same_precision(c_double, r_double);

    // OK: both have <float> precision
    add_with_same_precision(c_float, r_float);

    // Fails at compile-time: different underlying precision
    // add_with_same_precision(c_double, r_float);
}
```

