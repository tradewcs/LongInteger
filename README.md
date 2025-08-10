# LongInteger

A C++ library for arbitrary-precision integer arithmetic.

## Overview

LongInteger is a C++ class designed to handle large integer values that exceed the standard built-in integer types. It implements basic arithmetic operations, comparison, and utility functions to work efficiently with big integers.

## Features

- Handles integers of arbitrary length.
- Supports addition, subtraction, multiplication, division and comparison.
- String-based initialization and output.
- Operator overloading for intuitive usage.
- Designed for extensibility and educational purposes.

## Example Usage

```cpp
#include "LongInteger.h"

int main() {
    LongInteger a("123456789012345678901234567890");
    LongInteger b(987654321);

    LongInteger sum = a + b;
    std::cout << "Sum: " << sum << std::endl;

    return 0;
}
```

## Building

1. Clone the repository:
   ```sh
   git clone https://github.com/tradewcs/LongInteger.git
   cd LongInteger
   ```

2. Compile your program with LongInteger:
   ```sh
   g++ main.cpp -o main
   ```
