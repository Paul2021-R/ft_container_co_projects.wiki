## random_access_iterator 필요조건


<img width="887" alt="image" src="https://user-images.githubusercontent.com/73181329/204448953-74081a5e-facc-4dec-abee-1dc6c4990f89.png">


### 1. 비교 연산자 ( ==, ≠ )

이 글을 쓰기 전 까지는 몰랐는데, **meaningful when both iterator values iterate over the same underlying sequence** 이라고 되어있다.

그리고 iterator를 구현하는 다른 코드를 봤을 때, 왜 값이 아니라 포인터를 비교 하는지 의문이었는데, 그 의문이 해결 되었다.

```cpp
#include <vector>
#include <iostream>
#include <iterator>

int main()
{
	std::vector<int> a(10, 20);
	std::vector<int>::iterator ia, ib;

	ia = a.begin();
	ib = a.begin();

	(ia == ib) ? std::cout << "EQUAL\n" : std::cout << "DIFFER\n";
	(ia != ib) ? std::cout << "DIFFER\n" : std::cout << "EQUAL\n";

	++ib;
	(ia == ib) ? std::cout << "EQUAL\n" : std::cout << "DIFFER\n";
	(ia != ib) ? std::cout << "DIFFER\n" : std::cout << "EQUAL\n";

	return 0;
}
```

<img width="889" alt="image" src="https://user-images.githubusercontent.com/73181329/204449045-44c8074d-2f94-4588-937a-728238b76751.png">

---

### 2. 참조 연산자 (*, →)

*(역참조 연산)은 이해가 되는데, → 연산은 이해가 안된다. 지금까지 → 연산을 사용한 것은… 구조체 포인터에서 내부에 있는 멤버에 접근할 때, 사용한 것인데… Iterator 에서는 어떻게 사용될지…

```cpp
int main()
{
	std::vector<int> a(10, 20);
	std::vector<int>::iterator ia;

	ia = a.begin();
	std::cout << ia.operator->() << "\n";
	++ia;
	std::cout << ia.operator->() << "\n";

	return 0;
}
```

<img width="637" alt="image" src="https://user-images.githubusercontent.com/73181329/204449084-f5e35c22-aa7c-411d-ad3b-41086cb9426e.png">


음… 그냥 현재 Iterator의 주소값을 반환하는 연산자네… 구조체 포인터에서 내부에 있는 멤버에 접근할 때 사용하는 → 연산자랑 조금 다른 느낌이다.

### 3. 증감 연산자(전위++, 후위++)

증감 연산자를 오버로딩할 때, 일부러 parameter의 타입을 다르게 해서 차이를 준 것으로 알고 있다.

void를 받는 애가 전위, int를 받는 애가 후위 이렇게 고정된 형식인지 아니면 사용자가 구현하기 나름인지 궁금해졌다.

```cpp
#include <iostream>

class Test
{
public:
	int a;
	Test() : a(200) {}
	Test &operator++( void )
	{
		++a;
		return *this;
	}
	Test operator++( int )
	{
		Test tmp = *this;
		++a;
		return tmp;
	}
};

std::ostream &operator<<( std::ostream& o, const Test& t )
{
	o << t.a;
	return o;
}

int main()
{
	Test a;

	std::cout << a++ << "\n";
	std::cout << ++a << "\n";
	return 0;
}
```

일단, void 를 전위, int 를 후위로 만들어 봤다. 예상했던 대로 작동이 된다.

<img width="132" alt="image" src="https://user-images.githubusercontent.com/73181329/204449141-5f56db30-2e36-4237-9e62-8dcccc280e49.png">

이번엔 반대로 바꿔봤다.

```cpp
#include <iostream>

class Test
{
public:
	int a;
	Test() : a(200) {}
	Test operator++( void )
	{
		Test tmp = *this;
		++a;
		return tmp;
	}
	Test &operator++( int )
	{
		++a;
		return *this;
	}
};

std::ostream &operator<<( std::ostream& o, const Test& t )
{
	o << t.a;
	return o;
}

int main()
{
	Test a;

	std::cout << a++ << "\n";
	std::cout << ++a << "\n";

	return 0;
}
```

<img width="121" alt="image" src="https://user-images.githubusercontent.com/73181329/204449179-d8c84cfb-a857-4152-aac9-5fe552dba77f.png">


음.. 후위 연산을 했는데 내부적으로는 전위 연산이 호출되었다. 반대로 실행이 되었다. 결론적으로 void는 전위연산으로, int 는 후위연산으로 고정이 되어있나보다. 컴파일러 내부적으로.

아 갑자기, 그렇다면 char 타입의 증감 연산은 int 대신 char 를 넣을까 ?  궁금쓰.

<img width="898" alt="image" src="https://user-images.githubusercontent.com/73181329/204449219-a66631d5-b991-48ed-8076-5c092d123276.png">


증감 연산에서 후위, 전위를 구분하는 거는 컴파일러 내부적으로 int를 넣냐, void를 넣냐로 구분한다는 것으로 결론을 내리기로 했다.

### 4. 산술 연산(+, -)

Iterator + Iterator 또는 Iterator - Iterator 는 알겠는데, Iterator + ***n(difference_type)*** 

여기서 difference_type이 뭔지 찾아볼 필요가 있다고 느꼈다.

일단 difference_type은 ***ptrdiff_t*** 타입이라고, c++ 자체적으로 정의되어있는 데이터 타입이다.

<img width="905" alt="image" src="https://user-images.githubusercontent.com/73181329/204449260-5f56617b-0201-4c22-af42-2119fa0a45d9.png">


이렇다고 한다. 결국 integer 타입인데, 포인터 끼리의 (-) 연산 결과라고 명시적으로 typedef를 해놓은 거다.

그리고

a + 5랑

5 + a랑 다르더라. 그래서  이것도 구현을 해줘야 하는데…

오버라이딩 교환법칙이라는 키워드로 검색하니까 해결법이 나오더라.

### 5. 생성자, 복사 생성자, 할당 연산자

- 기본 생성자( Default constructor)

```cpp
int main()
{
	std::vector<int>::iterator b;
	std::cout << &(*b) << "\n";

	return 0;
}
```

→ 0x0

따라서 기본 생성자는 널 포인터로 초기화 해준다는 것을 알 수 있었음.

- 복사 생성자, 할당 연산자

이것들도 구현을 해야하는데, 복사 생성할 때, deep copy를 해주어야 하나..  의문이었다.

```cpp
int main()
{

	std::vector<int> a(10, 20);

	std::vector<int>::iterator ai = a.begin();
	std::vector<int>::iterator aai(ai);

	ai[1] = 100;
	std::cout << aai[1] << "\n";

	std::cout << &(*ai) << "\n";
	std::cout << &(*aai) << "\n";

	return 0;
}
```

<img width="426" alt="image" src="https://user-images.githubusercontent.com/73181329/204449294-c43aad82-4d44-46b3-98cc-74a052d364b6.png">


deep copy를 해주진 않는 모양. 그렇다면… deep copy 해주지 않음으로써 문제가 발생할 수 있는 상황을 만들어 봤다.

```cpp
int main()
{
	std::vector<int>::iterator ai;

	{
		std::vector<int> a(5, 5);
		ai = a.begin();
	}
	std::cout << ai[3] << "\n";

	return 0;
}
```

내 생각대로라면…  벡터 a 가  범위를 벗어나면서 vector destructor가 호출되고, 할당된 메모리가 반환되면서 ai는 반환 된 메모리 주소를 가르키고 있게 되고 거기를 참조해서 segmentation fault 에러가 발생할 줄 알았는데… 출력이 잘 되더라. 흠… 

---

## vector 구현 할 때,  begin함수는 iterator 타입을 반환하는 함수라고 하는데, 반환값은 포인터…

이게 어떻게 가능한 것인지.. 궁금했었다. 결국 begin은 첫 번째 element를 가르키는 포인터를 반환하는 것일텐데, iterator는 포인터가 아니라 구조체 또는 클래스인데, 어떻게 반환을 하는지…

살펴보니 pointer를 넣은 iterator를 반환하더라.

<img width="923" alt="image" src="https://user-images.githubusercontent.com/73181329/204449339-132a6644-c5a5-4595-923f-810d5731f626.png">


[[libstdc++: vector Source File](https://gcc.gnu.org/onlinedocs/gcc-4.6.3/libstdc++/api/a01115_source.html)](https://gcc.gnu.org/onlinedocs/gcc-4.6.3/libstdc++/api/a01115_source.html)

그렇다면 iterator의 생성자에서 pointer를 받는 생성자가 존재한다는 뜻인데, 실제로 한 번 해보면

```cpp
int main()
{
	std::vector<int> a;
	int arr[10];
	std::vector<int>::iterator ai(arr);

	ai = a.begin();

	std::cout << *ai << "\n";
	return 0;
}
```

<img width="905" alt="image" src="https://user-images.githubusercontent.com/73181329/204449380-f5d155e4-d068-4054-82d8-045421aa97a8.png">


pointer constructor는 private에 있다고 한다.

사용자가 직접 pointer constructor를 사용할 수는 없게 한 모양이다.

근데 또 웃긴건… private 안에 넣어두면 vector class에서 저 private 생성자를 호출 할 수 없게 되는데, 추측컨데 friend로 vector 클래스를 선언 해둔게 아닐까?

일단 과제에서는 friend를 최대한 지양해야 하므로… public에 저 생성자를 선언 해두긴 했음.

### iterator to const_iterator 문제.

하 진짜 이거 때문에 무지하게 애 먹었음.

vector 클래스에는 begin() 이라는 멤버 함수가 있는데,

```cpp
iterator begin() { return ptr; };

const_iterator begin() const { return ptr; }
```

이렇게 두 가지가 있음.

소스코드를 봐도 저렇게 구현이 되어있고 나도 똑같이 구현했음 그리고 문제는

```cpp
int main()
{
	ft::vector<int> a;
	ft::vector<int>::const_itertator cit = a.begin();
	
	return 0
}
```

이렇게 하면 자꾸 오류가 뜨는거에요. 무슨 오류냐면

<img width="912" alt="image" src="https://user-images.githubusercontent.com/73181329/204449441-8937f72e-f5eb-473f-a81c-1c109339a192.png">


int 타입에서 const int 타입으로 conversion이 안된다는…

결국에 찾아낸거는 사용자가 명시적으로 형변환을 해준다음 반환을 해야 된다고 합디다…

그래서 `random_access_iterator` 에 형변환 operator를 추가 해줘야 했음요.

```cpp
operator	random_access_iterator<const T> () const { return random_access_iterator<const T>(ptr); }
```

마법같이 해결이 되어버린… 이거 한 줄 때문에 몇 일을 ,… 진행 못했는데 후 진짜 마음이 편안 해지네요…