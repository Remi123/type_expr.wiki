Before continuing, I'll setup some definitions just so that we can understand each others. I'll use the same definitions from the boost::mp11 library so that the transition is easier.
[boost::mp11's documentaiton # definition](https://www.boost.org/doc/libs/1_72_0/libs/mp11/doc/html/mp11.html#definitions)

***


0. A meta-something : In meta-programming, the goal is to make class that "behave" like function at compile time. Obviously, class must have a "return_type" which the standard mandate that the name be "type". We can only play with type but interesting stuff can emerge from this. ...
` std::integral_constant<bool, true>` is a type.

2. A meta-list is anything related to variadic template. The most simple meta-list is 
```C++
template<typename ... Ts>
struct type_list {
  typedef type_list type;
}; // now you can write type_list<int,void,float,Circle,...>. Another example is std::tuple<...>
```   

3. A meta-function is any class with a static member class named ::type which served as an alias 
for another type which carry some meaning. std::is_same<Ta,Tb> is a metafunction because it 
contain a ::type which is either std::integral_constant<bool,true> or std::integral_constant<bool,false>.

4. quoted meta-functions. It has multiple name among libraries. It's the equivalent of the call operator in a lambda. It's a variadic templated meta-function class all named `f< ... >` in ALL of our meta-function. Think of this as the implementation of our meta-function. Those meta-function are required to contain a typedef of the result that is named ::type. Simple Example : 
```C++
template<typename T>
struct input 
{
  template<typename ...>
  struct f
  {
    typedef T type;
  };
};
// typename input<int>::template f<float,any_types...>::type will result in int.
```

5. Meta-Argument. The last example actually show them very clearly : 
```C++
typename input<int>::template f<float,any_types...>::type
// input<meta-function's meta-arguments...>::template f<meta-lambda's meta-arguments>::type
```
Technically, the meta-functions truly contains meta-arguments. The quoted meta-function's meta argument will always be the outputs of the last meta-function.

6. Meta-Output. This is the resulting type of the meta-functions and quoted meta-function. Always an type-alias named ::type, either by typedef or templated alias. C++ unfortunately cannot return multiple types, and it's the same at compile time.

7. Meta Caller. This is the glue that stick things together in a nice and readable way. It's a quoted meta-function with only other meta-functions as meta-arguments. His functions is to get the meta-outputs of the meta-functions and put it the next meta-functions. Repeat until the end. In this library, the meta-caller is named pipe_
```C++
pipe_<input<void> ,  is_<void> >::type // Type is now std::integral_constant<bool,true>
``` 
If you deduce my chain of thought, you'd notice that the meta-caller is actually also a quoted meta-function. 
```C++
pipe_<input<void>, pipe_<is_<void>> >::type // Exactly the same as the previous example.
```

8. Meta-Input. The name of our meta-function for inputs is actually input<Ts...> and it has some difference as the one in this example. pipe_ actually specialize to do some optimization with input<ts...> and any input<T> will pass T as a meta-argument, not itself(input<T>).

***





