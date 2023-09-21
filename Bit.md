A recreation of the `<bit>` header from C++20, containing a series of bitwise operations. Like the standard version, most of the functions in `cpp98/bit.h` will only exist for valid unsigned integral types.

Note that in standard C++, `std::bit_cast` has been blessed by the standard as a special exception to object lifetime rules. Obviously that is not something I can replicate here. Use it with appropriate caution. The `endian` enum is not included as it is an implementation-defined quantity, and even suggested implementations don't cover all compilers still on C++98.

## Features

|                                                                            |                                                                                       |
|----------------------------------------------------------------------------|---------------------------------------------------------------------------------------|
| [bit_cast](https://en.cppreference.com/w/cpp/numeric/bit_cast)             | Reinterpret object representation of one type as another                              |
| [byteswap](https://en.cppreference.com/w/cpp/numeric/byteswap)             | Reverses the bytes in a given integer value                                           |
| [has_single_bit](https://en.cppreference.com/w/cpp/numeric/has_single_bit) | Checks if a number is an integral power of two                                        |
| [bit_ceil](https://en.cppreference.com/w/cpp/numeric/bit_ceil)             | Finds the smallest integral power of two not less than the given value                |
| [bit_floor](https://en.cppreference.com/w/cpp/numeric/bit_floor)           | Finds the largest integral power of two not greater than the given value              |
| [bit_width](https://en.cppreference.com/w/cpp/numeric/bit_width)           | Calculates the smallest number of bits needed to represent the given value            |
| [rotl](https://en.cppreference.com/w/cpp/numeric/rotl)                     | Calculates the result of a bitwise left rotation                                      |
| [rotr](https://en.cppreference.com/w/cpp/numeric/rotr)                     | Calculates the result ofa bitwise right rotation                                      |
| [countl_zero](https://en.cppreference.com/w/cpp/numeric/countl_zero)       | Calculates the number of consecutive zero bits, starting at the most significant bit  |
| [countl_one](https://en.cppreference.com/w/cpp/numeric/countl_one)         | Calculates the number of consecutive one bits, starting at the most significant bit   |
| [countr_zero](https://en.cppreference.com/w/cpp/numeric/countr_zero)       | Calculates the number of consecutive zero bits, starting at the least significant bit |
| [countr_one](https://en.cppreference.com/w/cpp/numeric/countr_one)         | Calculates the number of consecutive one bits, starting at the least significant bit  |
| [popcount](https://en.cppreference.com/w/cpp/numeric/countr_one)           | Counts the number of one bits in an unsigned integer                                  |

## Sample code

```cpp
#include <iostream>
#include "cpp98/bit.h"


int main(){

    unsigned char c = 87;
    std::cout << dp::countr_zero(c) << '\t' << dp::countl_zero(c) << '\n';
    std::cout << dp::popcount(c);

}
```