### SYNOPSIS

```c++

/* === enable_if === */
template <bool B, class T = void>
struct enable_if {};

template <class T>
struct enable_if<true, T>
{
	typedef T	type;
};

```

ft_container에서 이 기능이 사용되는 부분은 vector 컨테이너의 constructor에서 사용된다.


vector의 생성자 중 한 가지 타입이,
```c++
template < class InputIt >
vector( InputIt first, InputIt last, const Allocator& alloc = Allocator()) {}
```
이다.

이 때, main 문에서 아래와 같은 vector 생성자를 호출한다고 하자.
```c++
int main()
{
   ft::vector<int> v(10, 20); // 10개의 칸에 20이라는 숫자를 담은 벡터를 만들어달라는 생성자.
}
```
이렇게 생성자를 호출하면, 우리가 예상하기로는 아래의 생성자가 호출 되는 줄 알고있다.
```c++
explicit vector( size_type cnt, const T& value = T(), const Allocator& alloc = Allocator());
```


근데, 사실
```c++
template < class InputIt >
vector( InputIt first, InputIt last, const Allocator& alloc = Allocator()) {}
```
생성자가 호출된다. 왜냐하면, size_type 은 기본적으로 unsigned 타입`(컴파이러는 unsigned 타입으로 형 변환도 할 필요없는 형식을 우선순위로 둠)`이고, 바로 위 생성자에서 우리가 InputIt 라고 이름만 생성자라고 해놨지 사실 어떠한 타입도 들어올 수 있는 템플릿 생성자이기 때문이다.  이때 바로 위의 생성자에서 InputIt가 진짜 이터레이터가 들어온 경우에만 해당 생성자가 실행될 수 있도록 타입 검사를 하는 것이 enable_if 이다.



## 예제
```c++
template <class T, typename std::enable_if<std::is_integral<T>::value, T>::type* = nullptr>
void do_stuff(T& t)
{
  std::cout << "do_stuff integral\n";
  // 정수 타입들을 받는 함수 (int, char, unsigned, etc.)
}

template <class T,
          typename std::enable_if<std::is_class<T>::value, T>::type* = nullptr>
void do_stuff(T& t)
{
  // 일반적인 클래스들을 받음
}
```

기본적으로 enable_if 를 활용하기 위해선, is_class 또는 is_integral 같은것도 필요하다. 그래서... 이제 is_integral을 알아보러 가보겠슴니다... 


