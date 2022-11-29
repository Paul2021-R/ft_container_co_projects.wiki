
기존에 vector는 현재 할당된 capacity를 초과하여 push_back을 하면 capacity를 `2배씩` 늘린다는 건 알고 있었다. 근데 이 2배씩이, 2의 제곱수에 맞춰지는지 궁금했다.
결과적으로 현재 capacity 기준으로 2배 씩 늘어난다.

그러니까, 빈 vector를 만들고 난 뒤에 값을 넣으면 1 -> 2 -> 4 -> 8 -> 16 이렇게 capacity가 확장이 되는 반면에,
vector를 생성할 때, 10의 크기로 만들고 난 뒤에 값을 넣으면, 10 -> 20 -> 40 -> 80 이렇게 capacity가 확장이 되더라.


```c++
std::vector<int> a(10, 20);
	std::cout << "size: " << a.size() << ", capacity: " << a.capacity() <<"\n";
	a.push_back(222);
	std::cout << "size: " << a.size() << ", capacity: " << a.capacity() <<"\n";
	for(int i = 0; i < 10; ++i)
		a.push_back(i*10);
	std::cout << "size: " << a.size() << ", capacity: " << a.capacity() <<"\n";
	std::cout << "===============================================\n";


	std::vector<int> b;
	std::cout << "size: " << b.size() << ", capacity: " << b.capacity() <<"\n";
	b.push_back(1);
	std::cout << "size: " << b.size() << ", capacity: " << b.capacity() <<"\n";
	for(int i = 0; i < 10; ++i)
	{
		b.push_back(i*10);
		std::cout << "size: " << b.size() << ", capacity: " << b.capacity() <<"\n";
	}
```
output-> 
size: 10, capacity: 10

size: 11, capacity: 20

size: 21, capacity: 40

===============================================

size: 0, capacity: 0

size: 1, capacity: 1

size: 2, capacity: 2

size: 3, capacity: 4

size: 4, capacity: 4

size: 5, capacity: 8

size: 6, capacity: 8

size: 7, capacity: 8

size: 8, capacity: 8

size: 9, capacity: 16

size: 10, capacity: 16

size: 11, capacity: 16

\n