# `Iterators.hpp`: Concepts for Numeric Iterators

The `Iterators.hpp` header extends the `NumericConcepts` library by defining a suite of C++20 concepts for working with iterators. These concepts combine the standard library's iterator requirements with the numeric type concepts (from `Numeric.hpp`) to allow for powerful and type-safe constraints on functions that operate on ranges of numeric data.

---

## Read-Only (Input) Iterator Concepts

These concepts constrain a type to be at least a `std::input_iterator` where the value type (what the iterator points to) is a specific kind of numeric type.

* **`Iterator<T>`**: The base concept, verifying that `T` meets the requirements of `std::input_iterator`.
* **`IntegralIterator<T>`**: An iterator whose value type is an `Integral` number.
* **`RealIterator<T>`**: An iterator whose value type is a `Real` (floating-point) number.
* **`ComplexIterator<T>`**: An iterator whose value type is a `Complex` number.
* **`RealOrComplexIterator<T>`**: An iterator whose value type is either `Real` or `Complex`.
* **`NumericIterator<T>`**: The most general concept for a readable iterator over any `Numeric` type (`Integral`, `Real`, or `Complex`).

---

## Writable (Output) Iterator Concepts

These concepts ensure an iterator can be written to (`std::output_iterator`) and constrain the type of value that can be written.

* **`WritableIterator<T>`**: The base concept for writable iterators.
* **`IntegralWritableIterator<T>`**: A writable iterator that accepts an `Integral` value.
* **`RealWritableIterator<T>`**: A writable iterator that accepts a `Real` value.
* **`ComplexWritableIterator<T>`**: A writable iterator that accepts a `Complex` value.
* **`RealOrComplexWritableIterator<T>`**: A writable iterator that accepts a `Real` or `Complex` value.
* **`NumericWritableIterator<T>`**: A writable iterator that accepts any `Numeric` value.

---

## Meta-Concepts for Comparing Iterators

These concepts and type aliases are used to compare the properties of multiple iterators, which is especially useful for algorithms that take several input or output ranges.

* **`IteratorPrecision<T>`**: A type alias that resolves to the underlying floating-point precision of a `RealOrComplexIterator`. For an iterator over `std::complex<float>`, this will be `float`.
* **`SameIterator<T, Ts...>`**: A concept that checks if all specified types are the **exact same iterator type**.
* **`SameIteratorPrecision<T, Ts...>`**: A more flexible concept that checks if multiple `RealOrComplexIterator` types have the **same underlying precision**, even if the iterators themselves are different types (e.g., a `double*` and a `std::vector<std::complex<double>>::iterator`).

---

## Usage Examples

### 1. Summing a Range of Numeric Values

This example demonstrates how `NumericIterator` can be used to write a generic function that works on any container of numbers, whether they are integers, floats, or complex numbers.

```cpp
#include "Iterators.hpp"
#include <vector>
#include <numeric>
#include <iostream>

using namespace NumericConcepts;

// This function can sum elements in any range of numeric values.
template <NumericIterator It>
auto sum_range(It begin, It end) {
    // The initial value for the sum is the default-constructed value_type.
    typename std::iterator_traits<It>::value_type sum{};
    return std::accumulate(begin, end, sum);
}

void usage_example() {
    std::vector<int> integers = {1, 2, 3, 4, 5};
    std::vector<double> doubles = {1.1, 2.2, 3.3};
    
    std::cout << "Sum of ints: " << sum_range(integers.begin(), integers.end()) << std::endl;
    std::cout << "Sum of doubles: " << sum_range(doubles.begin(), doubles.end()) << std::endl;
}
```

### 2. Generic Dot Product with Same Precision

The ```SameIteratorPrecision``` concept allows for powerful generic algorithms that mix real and complex number ranges, ensuring their underlying precision is compatible.

```cpp
#include "Iterators.hpp"
#include <vector>
#include <complex>
#include <iostream>
#include <stdexcept>

using namespace NumericConcepts;

// Calculates dot product for two ranges, requiring they have the same float precision.
// This allows mixing, for example, a vector of doubles and a vector of complex<double>.
template <RealOrComplexIterator It1, RealOrComplexIterator It2>
requires SameIteratorPrecision<It1, It2>
auto dot_product(It1 begin1, It1 end1, It2 begin2) {
    using ResultType = std::common_type_t<std::iter_value_t<It1>, std::iter_value_t<It2>>;
    ResultType result = 0;
    
    while (begin1 != end1) {
        result += *begin1 * *begin2;
        ++begin1;
        ++begin2;
    }
    return result;
}

void usage_example() {
    std::vector<double> real_vec = {1.0, 2.0, 3.0};
    std::vector<std::complex<double>> complex_vec = {{1.0, 1.0}, {2.0, -1.0}, {3.0, 2.0}};
    std::vector<float> float_vec = {4.0f, 5.0f, 6.0f};

    // OK: double and std::complex<double> have the same precision.
    auto result1 = dot_product(real_vec.begin(), real_vec.end(), complex_vec.begin());
    std::cout << "Dot product (double, complex<double>): " << result1 << std::endl;
    
    // COMPILE ERROR: double and float do not have the same precision.
    // auto result2 = dot_product(real_vec.begin(), real_vec.end(), float_vec.begin());
}

```