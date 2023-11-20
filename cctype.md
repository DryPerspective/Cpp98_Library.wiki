The standard library [cctype](https://en.cppreference.com/w/cpp/header/cctype) header's functions have two primary issues:

* It is undefined behaviour to take their address, meaning they cannot be used directly in range functions and algorithm calls.

* They are undefined behaviour to use if the system's `char` type cannot be represented as either `unsigned char`  or EOF.

This header contains functions which address both of these. As user-defined functions, their address can be freely taken. Similarly they will cause a compilation failure if their use is attempted on a system where a `char` cannot be safely cast to `unsigned char` in a value-preserving way.

## List of Features

|                                                                    |                                                                           |
|--------------------------------------------------------------------|---------------------------------------------------------------------------|
| [isalnum](https://en.cppreference.com/w/cpp/string/byte/isalnum)   | Returns whether a given character is alphanumeric                         |
| [isalpha](https://en.cppreference.com/w/cpp/string/byte/isalpha)   | Returns whether a given character is alphabetic                           |
| [islower](https://en.cppreference.com/w/cpp/string/byte/islower)   | Returns whether a given character is lower case                           |
| [isupper](https://en.cppreference.com/w/cpp/string/byte/isupper)   | Returns whether a given character is upper case                           |
| [isdigit](https://en.cppreference.com/w/cpp/string/byte/isdigit)   | Returns whether a given character is a numeric digit                      |
| [isxdigit](https://en.cppreference.com/w/cpp/string/byte/isxdigit) | Returns whether a given character is a hex digit (0123456789ABCDEFabcdef) |
| [iscntrl](https://en.cppreference.com/w/cpp/string/byte/iscntrl)   | Returns whether a given character is a control character                  |
| [isgraph](https://en.cppreference.com/w/cpp/string/byte/isgraph)   | Returns whether a given character is a graphical character                |
| [isspace](https://en.cppreference.com/w/cpp/string/byte/isspace)   | Returns whether a given character is a space character                    |
| [isprint](https://en.cppreference.com/w/cpp/string/byte/isprint)   | Returns whether a given character is a printable character                |
| [ispunct](https://en.cppreference.com/w/cpp/string/byte/ispunct)   | Returns whether a given character is a punctuation character              |
| [tolower](https://en.cppreference.com/w/cpp/string/byte/tolower)   | Converts a given character to lower case                                  |
| [toupper](https://en.cppreference.com/w/cpp/string/byte/toupper)   | Converts a given character to upper case                                  |

## Sample code

```cpp
#include <algorithm>
#include <string>

#include "cpp98/cctype.h"

int main(){
    std::string mix("a MiX Of CaSeS");
    int num_upper_case = std::count_if(mix.begin(), mix.end(), dp::isupper); //Would be UB to use std::isupper
    //Convert all to lower
    std::transform(mix.begin(), mix.end(), mix.begin(), dp::tolower); //Would also be UB to use std::tolower
}
```
