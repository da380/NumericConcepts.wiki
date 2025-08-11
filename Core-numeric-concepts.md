# Core Numeric Concepts

The concepts detailed on this page are the foundation of the **NumericConcepts** library. They are defined in the header `<NumericConcepts/Numeric.hpp>` and allow you to write generic functions and classes that are constrained to specific categories of numeric types at compile-time.

---

## Basic Concepts

These are the most fundamental building blocks for classifying numbers.

* `Integral<T>`: This concept is satisfied if `T` is an integral type. This includes types like `int`, `long long`, `unsigned char`, `short`, and `bool`.

* `Real<T>`: This concept is satisfied if `T` is a standard floating-point type. This includes `float`, `double`, and `long double`.

* `Complex<T>`: This concept is satisfied if `T` is a specialization of `std::complex`, such as `std::complex<float>` or `std::complex<double>`.

---

## Composite Concepts

These concepts combine the basic ones to provide broader, more convenient constraints.

* `RealOrComplex<T>`: This is satisfied if `T` is either a `Real` or a `Complex` type. It's useful for mathematical operations like calculating a magnitude, which applies to both but not to simple integers in the same way.

* `Numeric<T>`: This is the most general concept, satisfied if `T` is `Integral`, `Real`, or `Complex`. It's perfect for functions that should work with any standard number type.

---

## Examples

### Example 1: Generic `scale` Function

Let's create a function that can multiply any kind of number by an integer factor. The `Numeric` concept is a perfect fit here, as multiplication is well-defined for integers, reals, and complex numbers.

```cpp
#include <NumericConcepts/NumericConcepts.hpp>
#include <iostream>
#include <complex>

// This function template is constrained to only accept types that satisfy the Numeric concept.
template<NumericConcepts::Numeric T>
T scale_by_integer(T value, int factor) {
    // We cast the integer factor to type T for the multiplication.
    return value * static_cast<T>(factor);
}

int main() {
    // Works with an integral type
    std::cout << "Scaling an int: " << scale_by_integer(10, 2) << std::endl;

    // Works with a real type
    std::cout << "Scaling a double: " << scale_by_integer(5.5, 3) << std::endl;

    // Works with a complex type
    std::complex<double> z(1.0, 2.0);
    std::cout << "Scaling a complex: " << scale_by_integer(z, -1) << std::endl;

    // The following line would fail to compile because std::string is not Numeric.
    // scale_by_integer(std::string("hello"), 2);
}