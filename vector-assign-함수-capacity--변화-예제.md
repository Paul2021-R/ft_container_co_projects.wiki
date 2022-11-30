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

현재 capacity를 초과하는 assign 요청이 들어오면 capacity를 2배 늘리는 것이 아니라, 딱 그만큼만 더 할당 한다. ( push_back 함수의 capacity 증가와 혼동주의 ! ) 
그리고 현재 capacity보다 작은 크기의 assign 요청이 들어오면 굳이 현재 capacity를 줄이지 않는다.
