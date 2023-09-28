A header containing the conversion functions (and some others) added to the `<string>` header in C++11 and up - specifically the functions to convert from `std::string` types to and from arithmetic types.  

This header also includes member functions added to `std::string` by DR (as free functions), as libstdc++ disables these in C++98 mode.

## Features

|                                                                                     |                                                                         |
|-------------------------------------------------------------------------------------|-------------------------------------------------------------------------|
| [erase<br>erase_if](https://en.cppreference.com/w/cpp/string/basic_string/erase2)   | Performs the erase-remove idiom to erase certain contents from a string |
| [stoi<br>stol](https://en.cppreference.com/w/cpp/string/basic_string/stol)          | Converts a `std::string` or `std::wstring` to a signed integer value    |
| [stoul](https://en.cppreference.com/w/cpp/string/basic_string/stoul)                | Converts a `std::string` or `std::wstring` to an `unsigned long`        |
| [stof<br>stod<br>stold](https://en.cppreference.com/w/cpp/string/basic_string/stof) | Converts a `std::string` or `std::wstring` to a floating point value    |
| [to_string](https://en.cppreference.com/w/cpp/string/basic_string/to_string)        | Converts a numerical value to a `std::string`.                          |
| [to_wstring](https://en.cppreference.com/w/cpp/string/basic_string/to_wstring)      | Converts a numerical value to a `std::wstring`.                         |
| [front](https://en.cppreference.com/w/cpp/string/basic_string/front)                | Returns the first character of a string.                                |
| [back](https://en.cppreference.com/w/cpp/string/basic_string/back)                  | Returns the last character of a string.                                 |
| [pop_back](https://en.cppreference.com/w/cpp/string/basic_string/pop_back)          | Removes the last character from a string.                               |
| [cbegin](https://en.cppreference.com/w/cpp/string/basic_string/begin)               | Returns a const iterator to the beginning of a string                   |
| [cend](https://en.cppreference.com/w/cpp/string/basic_string/end)                   | Returns a const iterator to the beginning of a string                   |
| [crbegin](https://en.cppreference.com/w/cpp/string/basic_string/rbegin)             | Returns a const reverse iterator to the beginning of the string         |
| [crend](https://en.cppreference.com/w/cpp/string/basic_string/rend)                 | Returns a const reverse iterator to the end of a string                 |

## Sample Code

```cpp
#include <iostream>
#include "cpp98/string.h"

int main(){
    std::cout << dp::to_string(123.456) << '\n';
}
```