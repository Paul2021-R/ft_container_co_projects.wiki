```c++

std::vector<int> a(10 , 10);
std::vector<int> b(a.end(), a.begin());

```

`output->`

libc++abi.dylib: terminating with uncaught exception of type std::length_error: vector

[1]    10819 abort      ./a.out



---
그냥 exception을 던지는 듯.