Like the standard `std::shared_ptr`, a `dp::shared_ptr` is a reference-counted smart pointer class. The pointers can be copied and duplicated as many times as the user wishes, and the underlying resource will be automatically cleaned up then the last shared_ptr which points to it is destroyed. As is true for all reference counting pointers, there is a little cost to pay for such bookkeeping, but this has been minimised and is outweighed by leak safety. Shared_ptr supports custom deleters and custom allocators.

`dp::shared_ptr` should behave exactly like its standard library counterpart; except that the internal reference counting is not done atomically. This is because C++98 does not feature any concurrency or atomicity primitives. Take care when using this class across threads to avoid race conditions and data races. `dp::shared_ptr`, like its standard counterpart, supports custom deleters and allocators with the same interface. It is unspecified how many times a deleter will be copied in the construction and processing of this class.

The header also includes `dp::weak_ptr` - a smart pointer which points to a resource managed by a shared_ptr but which does not own that resource. Good for breaking dependency cycles.

`dp::shared_ptr` includes a constructor for `dp::auto_ptr`. If, for whatever reason, you are using this library in C++17, you can disable references to `auto_ptr` by defining `DP_CPP17`.

This header is included in [`cpp98/memory.h`](https://github.com/DryPerspective/Cpp98_Library/wiki/Memory)

## Functions

**Shared_Ptr**

|                                                                                                                                                          	|                                                                                                                                           	|
|----------------------------------------------------------------------------------------------------------------------------------------------------------	|-------------------------------------------------------------------------------------------------------------------------------------------	|
| [reset](https://en.cppreference.com/w/cpp/memory/shared_ptr/reset)                                                                                       	| Replaces the managed object                                                                                                               	|
| [swap](https://en.cppreference.com/w/cpp/memory/shared_ptr/swap)                                                                                         	| Swaps the managed objects                                                                                                                 	|
| [get](https://en.cppreference.com/w/cpp/memory/shared_ptr/get)                                                                                           	| Gets the stored pointer                                                                                                                   	|
| [operator* <br>operator->](https://en.cppreference.com/w/cpp/memory/shared_ptr/operator*)                                                                    	| Single value only: Dereferences the stored pointer                                                                                        	|
| [operator[]](https://en.cppreference.com/w/cpp/memory/shared_ptr/operator_at)                                                                            	| Array only: Provides indexed access                                                                                                       	|
| [use_count](https://en.cppreference.com/w/cpp/memory/shared_ptr/use_count)                                                                               	| Returns the number of shared_ptr objects which refer to the same managed object                                                           	|
| [unique](https://en.cppreference.com/w/cpp/memory/shared_ptr/unique)                                                                                     	| Returns whether the pointer is the only pointer which refers to its managed object                                                        	|
| [operator bool](https://en.cppreference.com/w/cpp/memory/shared_ptr/operator_bool)                                                                       	| Checks whether the stored pointer is not null                                                                                             	|
| [owner_before](https://en.cppreference.com/w/cpp/memory/shared_ptr/owner_before)                                                                         	| Provides owner-based ordering of smart pointers                                                                                           	|
| [make_shared](https://en.cppreference.com/w/cpp/memory/shared_ptr/make_shared)                                                                           	| Creates a resource and binds it to a smart pointer in an operation which is atomic to the caller                                          	|
| [allocate_shared](https://en.cppreference.com/w/cpp/memory/shared_ptr/allocate_shared)                                                                   	| `make_shared` for a custom allocator                                                                                                      	|
| [static_pointer_cast <br>dynamic_pointer_cast <br>const_pointer_cast <br>reinterpret_pointer_cast](https://en.cppreference.com/w/cpp/memory/shared_ptr/pointer_cast) 	| Performs the specified cast on the held pointer, and returns a shared_ptr object of the desired type, linked to the same managed resource 	|
| [get_deleter](https://en.cppreference.com/w/cpp/memory/shared_ptr/get_deleter)                                                                           	| Returns the deleter of the specified type if owned, and NULL otherwise                                                                    	|
| [operator== <br>operator!= <br>operator< <br>operator<= <br>operator> <br>operator>=](https://en.cppreference.com/w/cpp/memory/shared_ptr/operator_cmp)                      	| Performs comparison of the stored pointers                                                                                                	|
| [operator<<](https://en.cppreference.com/w/cpp/memory/shared_ptr/operator_ltlt)                                                                          	| Places the value of the stored pointer into the output stream                                                                             	|
| [owner_less (object)](https://en.cppreference.com/w/cpp/memory/owner_less)                  | Functor for owner-based ordering of shared_ptr and weak_ptr types            |
| [enable_shared_from_this†](https://en.cppreference.com/w/cpp/memory/enable_shared_from_this) | CRTP base object for creating shared pointers which all manage the same instance |


**Weak_ptr**

|                                                                                	|                                                                          	|
|--------------------------------------------------------------------------------	|--------------------------------------------------------------------------	|
| [reset](https://en.cppreference.com/w/cpp/memory/weak_ptr/reset)               	| Releases ownership of the managed object                                 	|
| [swap](https://en.cppreference.com/w/cpp/memory/weak_ptr/swap)                 	| Swaps the managed objects                                                	|
| [use_count](https://en.cppreference.com/w/cpp/memory/weak_ptr/use_count)       	| Returns the number of `dp::shared_ptr` objects which manage the instance 	|
| [expired](https://en.cppreference.com/w/cpp/memory/weak_ptr/expired)           	| Checks of the underlying resource has been destroyed                     	|
| [lock](https://en.cppreference.com/w/cpp/memory/weak_ptr/lock)                 	| Creates a `dp::shared_ptr` which manages the underlying object           	|
| [owner_before](https://en.cppreference.com/w/cpp/memory/weak_ptr/owner_before) 	| Provides owner-based ordering of weak pointers                           	|

## Sample Code

```cpp
#include <iostream>
#include "cpp98/shared_ptr.h"
 
void observe(dp::weak_ptr<int> gw)
{
    std::cout << "gw.use_count() == " << gw.use_count() << "; ";
    // we have to make a copy of shared pointer before usage:
    if (dp::shared_ptr<int> spt = gw.lock())
        std::cout << "*spt == " << *spt << '\n';
    else
        std::cout << "gw is expired\n";
}
 
int main()
{
    dp::weak_ptr<int> gw;
    {
        dp::shared_ptr<int> sp = dp::make_shared<int>(42);
        gw = sp;
 
        observe(gw);
    }
 
    observe(gw);
}
```























