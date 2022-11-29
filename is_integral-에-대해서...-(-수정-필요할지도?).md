# SYNOPSIS


```c++
template <class T, T v>
struct integral_constant
{
    static const T value = v;
    typedef T value_type;
    typedef integral_constant type;
    operator value_type() const { return value; }
};

typedef integral_constant<bool, true> true_type;
typedef integral_constant<bool, false> false_type;


/* === is_integral === */
template <class T> struct is_integral : public false_type {};
template <class T> struct is_integral<const T> : public is_integral<T> {};
// template <class T> struct is_integral<volatile T> : public is_integral<T> {};
// template <class T> struct is_integral<volatile const T> : public is_integral<T> {};

template<> struct is_integral<unsigned char> : public true_type {};
template<> struct is_integral<unsigned short> : public true_type {};
template<> struct is_integral<unsigned int> : public true_type {};
template<> struct is_integral<unsigned long> : public true_type {};
template<> struct is_integral<signed char> : public true_type {};
template<> struct is_integral<short> : public true_type {};
template<> struct is_integral<int> : public true_type {};
template<> struct is_integral<long> : public true_type {};
template<> struct is_integral<char> : public true_type {};
template<> struct is_integral<bool> : public true_type {};
```


음... 말 그대로... integral이냐 아니냐 판별해주는 TMP식 struct인데, 이런 구조로 되어 있더라... 여기에다가 무슨 이해를 하기엔 좀 애매.. 하다?
내 이름이 왜 진성민일까 라는 의문을 품는 느낌 ?? ... 잘 모르겠다 솔직히.


```c++
std::cout << std::boolalpha;
std::cout << ft::is_integral<float>::value << "\n";
std::cout << ft::is_integral<int>::value << "\n";
```
`out ->

false

true`

