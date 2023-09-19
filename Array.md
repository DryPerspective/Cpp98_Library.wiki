A C++98 version of `std::array`, from the `<array>` header. It follows the same template pattern, typedefs, and interface as its standard counterpart.

## Functions

|                                                                                                                                                  |                                                       |
|--------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------|
| [at](https://en.cppreference.com/w/cpp/container/array/at)                                                                                       | Array access with bounds checking                     |
| [operator[]](https://en.cppreference.com/w/cpp/container/array/operator_at)                                                                      | Array access without bounds checking                  |
| [front](https://en.cppreference.com/w/cpp/container/array/front)                                                                                 | Accesses first element                                |
| [back](https://en.cppreference.com/w/cpp/container/array/back)                                                                                   | Accesses last element                                 |
| [data](https://en.cppreference.com/w/cpp/container/array/data)                                                                                   | Direct access to underlying array                     |
| [begin<br>cbegin](https://en.cppreference.com/w/cpp/container/array/begin)                                                                       | Creates an iterator to the beginning of the array     |
| [end<br>cend](https://en.cppreference.com/w/cpp/container/array/end)                                                                             | Creates an iterator to the end of the array           |
| [rbegin<br>crbegin](https://en.cppreference.com/w/cpp/container/array/rbegin)                                                                    | Creates a reverse iterator to the beginning           |
| [rend<br>crend](https://en.cppreference.com/w/cpp/container/array/rend)                                                                          | Creates a reverse iterator to the end                 |
| [empty](https://en.cppreference.com/w/cpp/container/array/empty)                                                                                 | Checks whether the array is empty                     |
| [size](https://en.cppreference.com/w/cpp/container/array/size)                                                                                   | Returns the number of elements                        |
| [max_size](https://en.cppreference.com/w/cpp/container/array/max_size)                                                                           | Returns the maximum possible number of elements       |
| [fill](https://en.cppreference.com/w/cpp/container/array/fill)                                                                                   | Fills the array with the specified value              |
| [swap](https://en.cppreference.com/w/cpp/container/array/swap)                                                                                   | Swaps the contents of two arrays                      |
| [operator==<br>operator!=<br>operator<<br>operator<=<br>operator><br>operator>=](https://en.cppreference.com/w/cpp/container/array/operator_cmp) | Lexicographically compares the contents of two arrays |

## Sample Code

```cpp
#include "cpp98/array.h"

void PrintCopySize(dp::array<int,5> arr){  //Copying without array decay
    Print(arr.size());                     //Size available quickly and easily
}

template<typename T, std::size_t N>
void PrintArrayContents(const dp::array<T,N>& arr){
    typedef typename dp::array<T,N>::const_iterator Iter;
    for(Iter it = arr.cbegin(); it != arr.cend(); ++it){
        Print(*it);
    }
}
````