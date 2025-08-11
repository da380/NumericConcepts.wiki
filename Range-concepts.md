# `Ranges.hpp`: Concepts for Numeric Ranges

The `Ranges.hpp` header file introduces a set of C++20 concepts designed to work with the C++20 Ranges library. These concepts, defined in the `NumericConcepts` namespace, allow you to constrain function templates to accept only ranges (and views) that contain specific kinds of numeric elements. This is the modern C++ alternative to constraining pairs of iterators.

---

## Read-Only (Input) Range Concepts

These concepts verify that a type is a `std::ranges::input_range` and that its elements are of a specific numeric type.

* **`IntegralRange<T>`**: A range whose elements are `Integral` numbers.
* **`RealRange<T>`**: A range whose elements are `Real` (floating-point) numbers.
* **`ComplexRange<T>`**: A range whose elements are `Complex` numbers.
* **`RealOrComplexRange<T>`**: A range whose elements are either `Real` or `Complex`.
* **`NumericRange<T>`**: The most general concept for a readable range over any `Numeric` type (`Integral`, `Real`, or `Complex`).

---

## Writable (Output) Range Concepts

These concepts ensure a range can be written to (`std::ranges::output_range`) and constrain the type of value that can be written to its elements.

* **`IntegralWritableRange<T>`**: A writable range that accepts `Integral` values.
* **`RealWritableRange<T>`**: A writable range that accepts `Real` values.
* **`ComplexWritableRange<T>`**: A writable range that accepts `Complex` values.
* **`RealOrComplexWritableRange<T>`**: A writable range that accepts `Real` or `Complex` values.
* **`NumericWritableRange<T>`**: A writable range that accepts any `Numeric` value.

---

## View Concepts

Views are lightweight, non-owning ranges. These concepts simply combine the range concepts above with the `std::ranges::view` concept.

* **Readable Views**: `IntegralView`, `RealView`, `ComplexView`, `RealOrComplexView`, `NumericView`.
* **Writable Views**: `IntegralWritableView`, `RealWritableView`, `ComplexWritableView`, `RealOrComplexWritableView`, `NumericWritableView`.

---

## Meta-Concepts for Comparing Ranges

These concepts and type aliases are used to compare the properties of multiple ranges.

* **`SameRangeValueType<T, Ts...>`**: Checks if all specified ranges have the **exact same value type** (e.g., `std::vector<int>` and `std::list<int>`).
* **`RangePrecision<T>`**: A type alias that gets the underlying floating-point precision of a `RealOrComplexRange`'s value type.
* **`SameRange<T, Ts...>`**: Checks if all specified ranges are of the **exact same type** (e.g., both must be `std::vector<double>`).
* **`SameRangePrecision<T, Ts...>`**: Checks if multiple `RealOrComplexRange` types have the **same underlying precision**, even if the containers and value types differ (e.g., `std::vector<double>` and `std::list<std::complex<double>>`).

---

## Usage Examples

### 1. Processing a Generic Numeric Range

This shows how to write a function that works with any range of numbers, including the result of a `std::views` pipeline.

```cpp
#include "Ranges.hpp"
#include <vector>
#include <iostream>
#include <ranges>

using namespace NumericConcepts;

// Prints every element in any range of numeric values.
void print_any_numeric_range(NumericRange auto&& range) {
    for (const auto& value : range) {
        std::cout << value << " ";
    }
    std::cout << std::endl;
}

void usage_example() {
    std::vector<int> my_ints = {1, 2, 3, 4, 5, 6};
    std::vector<double> my_doubles = {1.1, 2.2, 3.3};

    print_any_numeric_range(my_ints);

    // Also works on a view
    auto squared_doubles = my_doubles | std::views::transform([](double d){ return d * d; });
    print_any_numeric_range(squared_doubles);
}
```

### 2. Generic Transform with Type Constraints

This example uses ```std::ranges::transform``` with concepts to ensure the input and output ranges are compatible.

```cpp

#include "Ranges.hpp"
#include <vector>
#include <ranges>
#include <cmath>

using namespace NumericConcepts;

// Copies the square root of elements from a real range to a real writable range.
void compute_sqrt(RealRange auto&& in_range, RealWritableRange auto&& out_range) {
    std::ranges::transform(in_range, std::ranges::begin(out_range), [](double x){ return std::sqrt(x); });
}

void usage_example() {
    std::vector<double> inputs = {1.0, 4.0, 9.0, 16.0};
    std::vector<double> outputs(4);

    compute_sqrt(inputs, outputs); // OK

    // std::vector<int> bad_inputs = {1, 4, 9};
    // compute_sqrt(bad_inputs, outputs); // Fails: `bad_inputs` is not a RealRange
}
```

### 3. Algorithm Constrained by Same Precision

The ```SameRangePrecision``` concept is perfect for algorithms that need to combine data from different containers (e.g., ```std::vector``` and ```std::array```) holding real and complex values, as long as the underlying precision matches.

```cpp

#include "Ranges.hpp"
#include <vector>
#include <array>
#include <complex>
#include <iostream>

using namespace NumericConcepts;

// This function requires two ranges to have the same underlying floating-point precision.
void process_ranges_with_same_precision(
    RealOrComplexRange auto&& range1,
    RealOrComplexRange auto&& range2)
    requires SameRangePrecision<decltype(range1), decltype(range2)>
{
    std::cout << "Successfully processed two ranges with same precision." << std::endl;
}

void usage_example() {
    std::vector<double> vec_d = {1.0, 2.0};
    std::array<std::complex<double>, 2> arr_cd = {{{1,1}, {2,2}}};
    std::vector<float> vec_f = {3.0f, 4.0f};

    // OK: vector<double> and array<complex<double>> have same <double> precision
    process_ranges_with_same_precision(vec_d, arr_cd);

    // Fails at compile time: different precision (<double> vs <float>)
    // process_ranges_with_same_precision(vec_d, vec_f);
}
```