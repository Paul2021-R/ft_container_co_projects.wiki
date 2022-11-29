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

이 때, main 문에서 해당 생성자를 사용할 때, 다음과 같이 작성될 수 있다.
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
생성자가 호출된다. 왜냐하면, size_type 은 기본적으로 unsigned 타입이고, 바로 위 생성자에서 우리가 InputIt 라고 이름만 생성자라고 해놨지 사실 어떠한 타입도 들어올 수 있는 템플릿 생성자이기 때문이다. 그래서 이때, 바로 위의 생성자에서 InputIt가 이터레이터 인 경우에만 해당 생성자가 실행될 수 있도록 타입 검사를 하는 것이 enable_if 이다.



## 예제
```
```



