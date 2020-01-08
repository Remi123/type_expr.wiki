Let's start with the types that you'll play with all the times :

eval_pipe_<Fs...> is our meta-caller. It call each _Fs_ and put it's output into the next _Fs_. If you want to use it as a continuation, please use pipe_ with the eval. eval_pipe_<Fs...> is an alias to pipe_<Fs...>::template f<>::type which resolve to a result type.

std::integral_constant<T,T value> is the standard non-type constant wrapper. We are only using std::integral_constant<int,int value> since conversion from negative value to unsigned int would result in surprising behavior ( clang forbid it, but on GCC, integral_constant<unsigned int, -1> would result in integral_constant<unsigned int,4294967295> which is surprising to say the least. Please don't make your job harder and simply use int.
We provide an templated alias ```i<int N>``` as a readability helper so you can write `i<5>` as an alias to `std::integral_constant<int,5>`.

input<Ts...> is our first class type list. Contrary to the type_lists template class of other libraries, input is actually a quoted meta-function. Whatever it receive, it continue with the Ts. The foldable meta-expression of this library is optimized to continue with Ts... when the output of the previous quoted meta-function is a input<Ts...>.
If you ever get a type looking like this : input<i<1>,input<i<2>>, Ts...>, you can use the quoted meta-function "flatten" to join them all into a simple input<i<1>,i<2>,Ts...>

type_expr::nothing is an alias to type_expr::input<>. It help the compiler be deterministic and allow us to express a form of error management. For example, getting the third type of input<int,float> would result in a error, but the compiler error is a explosion of nested recursive type instantiation failure. So instead of having to read through thousand of lines of code, we can document when the quoted meta-function return te::nothing.

type_expr::error_<E> is an experimental and recent addition to this code base. Like input<>, pipe_<Fs...> is aware of the existence of error_<E> and will not do additional computation. This propagate the error "message" and allow us to give some hints on how to fixes any error. It's far from perfect and not all quoted meta-functions can have a error_<E> which cover all the bad cases, but so far it helped me mitigate the amount of template error novel I have to read in order to know my error.
 