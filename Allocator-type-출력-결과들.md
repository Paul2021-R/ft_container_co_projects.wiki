```c++
std::cout << typeid(std::allocator<int>).name() << "\n";
	std::cout << typeid(std::allocator<char>).name() << "\n";
	std::cout << typeid(std::allocator<float>).name() << "\n";
	std::cout << typeid(std::allocator<double>).name() << "\n";
	std::cout << typeid(std::allocator<std::vector<char> >).name() << "\n";
	std::cout << typeid(std::allocator<std::map<std::string, int> >).name() << "\n";
```


`output->`

NSt3__19allocatorIiEE

NSt3__19allocatorIcEE

NSt3__19allocatorIfEE

NSt3__19allocatorIdEE

NSt3__19allocatorINS_6vectorIcNS0_IcEEEEEE

NSt3__19allocatorINS_3mapINS_12basic_stringIcNS_11char_traitsIcEENS0_IcEEEEiNS_4lessIS6_EENS0_INS_4pairIKS6_iEEEEEEEE
