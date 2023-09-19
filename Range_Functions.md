Analogues of the C++17 "range functions", these allow for the generalisation of iterating through a container to apply to standard library containers and C-arrays, with the option of any custom container adding their own overloads. As in standard C++ these are specified to appear in multiple headers, with no single header having clear responsibility for them, they get their own dedicated header in my library.

This header also includes some helper typedefs to get a good handle on the actual iterator types in a generic way - work which would ordinarily be done by `auto` on C++11 and up.

Note that these functions to extend support for const, reverse, and const-reverse iterators even if many C++98 tools did not.

## Functions

|                                                                        |                                                                            |
|------------------------------------------------------------------------|----------------------------------------------------------------------------|
| [begin<br>cbegin](https://en.cppreference.com/w/cpp/iterator/begin)    | Returns an iterator to the beginning of the provided range                 |
| [end<br>cend](https://en.cppreference.com/w/cpp/iterator/end)          | Returns an iterator to the end of the provided range                       |
| [rbegin<br>crbegin](https://en.cppreference.com/w/cpp/iterator/rbegin) | Returns a reverse iterator to the beginning of the provided range          |
| [rend<br>crend](https://en.cppreference.com/w/cpp/iterator/rend)       | Returns a reverse iterator to the end of the provided range                |
| [size](https://en.cppreference.com/w/cpp/iterator/size)                | Returns the size of the provided range, using unsigned type `std::size_t`  |
| [ssize](https://en.cppreference.com/w/cpp/iterator/size)               | Returns the size of the provided range, using signed type `std::ptrdiff_t` |
| [empty](https://en.cppreference.com/w/cpp/iterator/empty)              | Returns whether the provided range is empty                                |
| [data](https://en.cppreference.com/w/cpp/iterator/data)                | Returns the underlying array for the provided range                        |

## Sample Code

```cpp

#include <vector>
#include <string>
#include "cpp98/array.h"
#include "cpp98/range_functions.h"

template<typename T>
void PrintRangeData(const T& range){
    if(dp::empty(range)) return;

    typedef typename dp::const_iterator_type<T>::type Iter;  //Provided iterator type
    for(Iter it = dp::cbegin(range); it != dp::cend(range); ++it){
        Print(*it);
    }
    Print("The range has size " + dp::size(range));
}

int main(){
    std::vector<int> vec(5,5);  //Vector of five fives
    std::string str("Hello world");
    dp::array<double, 10> arr;
    arr.fill(50);
    float c_arr[5] = {1,2,3,4,5};

    PrintRangeData(vec);
    PrintRangeData(str);
    PrintRangeData(arr);
    PrintRangeData(c_arr);
}
```

