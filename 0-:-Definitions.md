Before continuing, I'll setup some definitions just so that we can understand each others. I'll use the same definitions from the boost::mp11 library so that the transition is easier.
[boost::mp11's documentaiton # definition](https://www.boost.org/doc/libs/1_72_0/libs/mp11/doc/html/mp11.html#definitions)

If you don't get all the subtleties yet, it's perfectly normal.  

***


0. A meta-something : In meta-programming, the goal is to make class that "behave" like function at compile time. Obviously, class must have a "return_type" which the standard mandate that the name be "type". We can only play with type but interesting stuff can emerge from this. ...
` std::integral_constant<bool, true>` is a type.

1. An Integral constant type. In Mp11, it is a type that contains a static constant named _::value_. We have a very different paradigm in type_expr, which allows us to bypass _::value_ completely and simply say that it's a type that the specialization `type_expr::zero<T>::type` is well-formed and that the operators carry some meaning. We provide this definition for std::integral_constant<T,T value> and std::ratio<num, den>. A lot can be said about zero<T> and arithmetic operations so we'll reserve a whole section about them.

2. A meta-list is anything related to variadic template. The most simple meta-list is 
```C++
template<typename ... Ts>
struct type_list {}; 
// now you can write type_list<int,void,float,Circle,...>. 
```   

3. A meta-function is any class with a static member class named _::type_ which served as an alias 
for another type which carry some meaning. std::is_same<Ta,Tb> is a metafunction because it 
contain a _::type_ which is either std::true_type or std::false_type depending if Ta and Tb is the exact same type.

4. Meta-Expression. It has multiple name among libraries like quoted-meta-function in boost::mp11. It's the equivalent of the call operator in a lambda. It's a variadic templated meta-function class all named `f< ... >` in ALL of our meta-function. Think of this as the implementation of our meta-function. Those meta-function are required to contain a typedef of the result that is named _::type_. This is different than most of the others library where they are alias template.
 Simple Example : 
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
The goal is to never use meta-expression alone, but provide a meta-caller where it's only responsibilities is to chain them to make something readable. 

5. Meta-Argument. The last example actually show them very clearly : 
```C++
typename input<int>::template f<float,any_types...>::type
// input<meta-function's meta-arguments...>::template f<meta-expression's meta-arguments>::type
```
Technically, the meta-functions truly contains meta-arguments. The meta-expression's meta-argument will always be the outputs of the last meta-expression. 
``` C++
typename remove_if_<lift_<std::is_empty>>::template f<int,float,...>::type
//  remove_if_'s meta-arg is lift_<std::is_empty> and his f's meta-args is int, float,etc
```

6. Meta-Output. This is the resulting type of the meta-expression. Always an type-alias named ::type, either by typedef or templated alias. C++ unfortunately cannot return multiple types, and it's the same at compile time. We provide a type_list named input<Ts...>_ that is specialized in our logic to push only Ts..._ into the next meta-expressions. You can say input<> is a type where it's only goal is to be optimized away.

7. Meta-Input. The name of our meta-function for inputs is actually input<Ts...> and it has some difference as the one in this example. pipe_ actually specialize to do some optimization with input<ts...> and any input<T> with one meta-argument will pass T as a meta-argument, not itself(input<T>).

8. Meta Caller. This is the glue that stick things together in a nice and readable way. It's a meta-expression with only other quoted meta-functions as meta-arguments. His functions is to get the meta-outputs of the meta-expression and put it the next meta-expression. Repeat until the end. In this library, the meta-caller is named eval_pipe_
```C++
eval_pipe_<input<void> ,  is_<void> > // Type is now std::integral_constant<bool,true>
``` 
If you deduce my chain of thought, you'd notice that the meta-caller is actually also a quoted meta-function. However, due to some rules of instantiation, pipe_<...> doesn't resolve it's type immediately, only when eval_type_<...> calls it.
```C++
eval_pipe_<input<void>, pipe_<is_<void>> > // Exactly the same as the previous example.
```

9. Meta-Predicated . Contrary to run-time code, the meaning of a compile-time predicate is a lot less versatile. It's a meta-expression where the resulting type is either std::integral_constant<bool,true> or std::integral_constant<bool,false>. Not convertible to one of them, nor any other trick. All of our meta-expression beginning with `is_*` are made to be a correct meta-predicated.
Notice that you don't have to start with either std::true_type or std::false_type, just finish with one of them.


***





