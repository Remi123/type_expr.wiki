# Home

Oh no you are on my wiki.

So this means the term C++ template meta-programming doesn't scare you or that you are curious to learn it. I'm debating which way to develop this wiki since if I speak too technical this might scare away novice and catering to the uninitiated make the expert bored and they will try to skip some part of the tutorial. 

We'll try to go somewhere in the middle with me rambling about stuffs along the way.

## Elevator Pitch
A new "style" of meta-programming was introduce recently under the name of Continuation ( boost(not yet!)::tmp by Odin Holmes ) or Continuation Pipeline (CppML by Ziga Sajovic). The goal is to nest templates types and use a dispatcher to use those types as a function. Each nest wrap a function that is apply to a list of types. I've found a way to integrate a better sequence of function and this completely changed how I do meta-programming.
```C++
using namespace rage;
template<typename ... Ts> using pipe_t = pipe_<Ts...>::type;
static_assert(pipe_t<input<int>, is_<int>>::value,
              "equivalent as writing std::is_same<int,int>::type::value");
// if you are familiar with std::type_traits, this sound familiar yet so strange

static_assert(pipe_t<input<i<6>>, plus_<i<4>> , minus_<i<2>>, is_<i<8>>>::value," ");
// Ok now we are chaining meta-functions to get i<8>
```



## Comparison with similar libraries boost(not yet!)::tmp and CppML 

While very powerful in their own right, I've disliked that the interface of their meta-functions were tightly coupled with nested template limitation . Every last type of theirs meta-function was required by design to be a type reserved for the continuation. I found a way to wrote a pipe meta-function to workaround it but needed to rewrote the library from the ground up to made it work as I wanted to. 

<details><summary>More details</summary>
<p>

***

For CppML, the problem is that most meta-functions doesn't allow intrusive statement. For adding number, you must write ` ml::Int<3>{} = ml::f<ml::Add<>, ml::Int<1>, ml::Int<2>>{};` which is the equivalent of always writing `int i = add(4,3);`.Something like ml::f<ml::Plus<ml::Int<2>>, ml::Int<1>> would have been nice and it could have supported a Pipe template defaulted to ml::Identity to chain them like this : `ml::f<ml::Plus<ml::Int<2>, ml::Plus<ml::Int<3>>>, ml::Int<1>>` to be more similar to `int i = 1+2+3;`

For Boost(not yet!)::tmp, the problem is more subtle and I've spent a long time without any issues using the meta-function. However, the signature of template<typename T, typename Cn = identity_> is_ always meant that I should wrap my types into a list_ in order to compare them since the second type I put in is_<T,Cn> is the continuation. Not a big deal, but unnecessary. But in both library I always ended up using listify_<> and unpack<> ( ToList and UnWrap for CppMl) as some sort of control which added to the number angle bracket I needed to write.

***

</p>
</details>

Both libraries have the same "syntax protocol" which consist of a metacaller, a single meta-functions types with nested meta-functions and finally the list of inputs.
```C++
     Caller< StartingMetaFunction1<NestedMetaFunction2<>> , input_t1, input_t2,int, float, etc... >
//MetaCaller  // this is a single type                      // The rests are the inputs we want to operate
```
Let's see if you can see the pattern
```C++
using namespace ml;  //CppML meta-caller is ml::f<>
using T = ml::f<ml::RemoveIf<ml::IsClass<>, ml::F<List>>, // Remove the classes and put them in a List<...>
                  float, char, bool, std::string>; // This line have inputs
static_assert(std::is_same< T ,ml::List<float,char,bool> >::value,"");

using namespace boost::tmp; //tmp meta-caller is call_<>
static_assert(call_<remove_if_<lift_<is_even>, listify_<is_<ls_<int_<1>,int_<3>>>>>,
                   int_<1>, int_<2>, int_<3>>::value,""); // This line have inputs
```


If we compare it to rage's equivalent with this "syntax protocol" : 
```C++
     pipe_< MetaFunction_1 , MetaFunction_2 , MetaFunction_3>::type
     // Each meta-function take the output of the previous one as input and pass it to the next.

using namespace rage;
static_assert(
pipe_< input<i<1>,i<2>,i<3>>, 
       remove_if_<lift_<is_even>>, // <-- lift_ is a customization point.
       is_< i<1>, i<3> >>::type::value, 
"");
```
Not only did we read from left to right, but also writing is_<Ts...> is actually a superb feature. All the other libraries must wrap the resulting types in their respective type_lists before comparing because the second template parameter is the Continuation meta-function type.
This allow me to introduce more intrusive but intuitive composition like `static_assert(pipe_<input<i<2>>, plus_<i<3>>, is_<i<5>>>::type::value,"");`


Before continuing, I'll setup some definitions just so that we can understand each others : 

<details><summary>Definitions</summary>
<p>

***


0. A meta-something : In meta-programming, the goal is to make class that "behave" like function at compile time. Obviously, class must have a "return_type" which the standard mandate that the name be "type". We can only play with type but interesting stuff can emerge from this.

1. A type : A type is any class, struct, enum, etc... and it include int, void, etc...
` std::integral_constant<bool, true>` is a type.

2. A meta-container is anything related to variadic template. The most simple meta-container is 
```C++
template<typename ... Ts>
struct type_list {
  typedef type_list type;
}; // now you can write type_list<int,void,float,Circle,...>. Another example is std::tuple<...>
```   

3. A meta-function is any class with a static member class named ::type which served as an alias 
for another type which carry some meaning. std::is_same<Ta,Tb> is a metafunction because it 
contain a ::type which is either std::integral_constant<bool,true> or std::integral_constant<bool,false>.

4. Meta-lambda. It has multiple name among libraries. It's the equivalent of the call operator in a lambda. It's a variadic templated meta-function class all named `f< ... >` in ALL of our meta-function. Think of this as the implementation of our meta-function. Those meta-function are required to contain a typedef of the result that is named ::type. Simple Example : 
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
Technically, the meta-functions truly contains meta-arguments. The meta-lambda's meta argument will always be the outputs of the last meta-function.

6. Meta-Output. This is the resulting type of the meta-functions and meta-lambda. Always an type-alias named ::type, either by typedef or templated alias. C++ unfortunately cannot return multiple types, and it's the same at compile time.

7. Meta Caller. This is the glue that stick things together in a nice a readable way. It's a meta-function with only other meta-functions as meta-arguments. His functions is to get the meta-outputs of the meta-functions and put it the next meta-functions. Repeat until the end. In this library, the meta-caller is named pipe_
```C++
pipe_<input<void> ,  is_<void> >::type // Type is now std::integral_constant<bool,true>
``` 
If you deduce my chain of thought, you'd notice that the meta-caller is actually also a meta-function. 
```C++
pipe_<input<void>, pipe_<is_<void>> >::type // Exactly the same as the previous example.
```
8. Meta-Input. The name of our meta-function for inputs is actually input<Ts...> and it has some difference as the one in this example. pipe_ actually specialize to do some optimization with input<ts...> and any input<T> will pass T as a meta-argument, not itself(input<T>).

***

</p>
</details>





