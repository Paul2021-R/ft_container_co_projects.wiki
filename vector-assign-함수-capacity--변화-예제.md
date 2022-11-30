```c++
std::vector<char> characters;
characters.assign(5, 'a');
std::cout << characters.size() << "\n";
std::cout << characters.capacity() << "\n";
std::cout << "====================\n";

const std::string extra(6, 'b');
characters.assign(extra.begin(), extra.end());
std::cout << characters.size() << "\n";
std::cout << characters.capacity() << "\n";
std::cout << "====================\n";
const std::string extra2(2, 'c');
characters.assign(extra2.begin(), extra2.end());
std::cout << characters.size() << "\n";
std::cout << characters.capacity() << "\n";
std::cout << "====================\n";

```
---
`output->`

5

5

====================

6

6

====================

2

6

====================
