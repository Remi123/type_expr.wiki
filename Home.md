# Home

Oh no you are on my wiki.

So this means the term C++ template meta-programming doesn't scare you or that you are curious to learn it. I'm debating which way to develop this wiki since if I speak too technical this might scare away novice and catering to the uninitiated make the expert bored and they will try to skip some part of the tutorial. 

We'll try to go somewhere in the middle with me rambling about stuffs along the way.

## Elevator Pitch
A new "style" of meta-programming was introduce recently under the name of Continuation ( boost(not yet!)::tmp by Odin Holmes ) or Continuation Pipeline (CppML by Ziga Sajovic). The goal is to nest templates types and use a dispatcher to use those types as a function. Each nest wrap a function that is apply to a list of types. I've found a way to integrate a better sequence of function and this completely changed how I do meta-programming.
```C++
using namespace rage;
template<typename Ts> using pipe_v = pipe_<Ts...>::type::value;
static_assert(pipe_v<input<int>, is_<int>>,"");
static_assert(pipe_v<input<i<6>>, plus_<i<4>> , minus_<i<2>>, is_<i<8>>>,"");
```

## Comparison with similar libraries boost(not yet!)::tmp and CppML 

While very powerful in their own right, I've disliked that the interface of their meta-functions were tightly coupled with nested template limitation . I found a way to wrote a pipe meta-function to workaround it but needed to rewrote the library from the ground up to made it work as I wanted to. 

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

For CppML, the problem is that most meta-functions doesn't allow intrusive statement. For adding number, you must write ` ml::Int<3>{} = ml::f<ml::Add<>, ml::Int<1>, ml::Int<2>>{};` which is the equivalent of always writing `int i = add(4,3);`.Something like ml::f<ml::Plus<ml::Int<2>>, ml::Int<1>> would have been nice and it could have supported a Pipe template defaulted to ml::Identity to chain them like this : `ml::f<ml::Plus<ml::Int<2>, ml::Plus<ml::Int<3>>>, ml::Int<1>>` to be more similar to `int i = 1+2+3;`

For Boost(not yet!)::tmp, the problem is more subtle and I've spent a long time without any issues using the meta-function. However, the signature of template<typename T, typename Cn = identity_> is_ always meant that I should wrap my types into a list_ in order to compare them since the second type I put in is_<T,Cn> is the continuation. Not a big deal, but unnecessary. But in both library I always ended up using listify_<> and unpack<> ( ToList and UnWrap for CppMl) as some sort of control which added to the number angle bracket I needed to write.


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
Not only did we read from left to right, but also writing is_<Ts...> is actually a superb feature. All the other libraries must wrap the resulting types in their respective type_lists before comparing because the second template parameter is the Continuation type.
This allow me to introduce more intrusive but intuitive composition like `static_assert(pipe_<input<i<2>>, plus_<i<3>>, is_<i<5>>>::type::value,"");`

### History
I wanted to learn a feature of C++ which is meta-programming because some cool people talked a lot about it in CppCon and BoostCon ( CppNow ). I've read the C++ template Book by David Vandevoorde, Nicolai M. Josuttis and Douglas Gregor and I tried to reproduce some construct like tuple and variant armed with compiler-explorer and a lot of patience.
While I was "_successful_", I didn't feel like I mastered it. Compiler errors novel was still daunting. 

So I did what I usually do and try my strategy of "Follow the Wizard". Which is to say listen and learn from the person that seems to have the best ideas about it but don't try to follow any kind of guideline. This person was not a Wizard but a Norse god in the name of Odin Holmes.
Long story short, I've tried to learn to use his library Kvasir::mpl and then Boost(not yet!)::tmp but I've just ended up trying to reproduce the latter. I was just trying to see if any trick could compile under GCC4.3 at my job and was successful. Obviously, std=gnu++0x under GCC4.3 means no constexpr, alias template, auto, and other cool stuff.

However, while using my equivalent of Boost(not yet!)::tmp, I always ended up with the same