Let's start with the types that you'll play with all the times :

pipe_<Fs...>
> pipe_<Fs...> is the star of this library. It only take meta-expression as argument while being itself a meta-expression. However, it doesn't evaluate the final type yet, you'll need the next vocabulary type for that. You can 'store' meta-expression into typedef to use them later by using pipe_. Think of this as the typelist but for meta-expression.

eval_pipe_<Fs...>
> eval_pipe_<Fs...> is our meta-caller. This is what evaluate the meta-expression. It call each _Fs_ and put it's output into the next _Fs_. If you want to use it as a continuation, please use pipe_ with the eval_pipe_<Fs...>. eval_pipe_<Fs...> is a special alias to pipe_ since it cannot have a _::type_ due to some special instantiation rules. 

std::integral_constant<T, T value>
> std::integral_constant<T,T value> is the standard non-type constant wrapper. We are only using std::integral_constant<int,int value> since conversion from negative value to unsigned int would result in surprising behavior ( clang forbid it, but on GCC, integral_constant<unsigned int, -1> would result in integral_constant<unsigned int,4294967295> which is surprising to say the least. Please don't make your job harder and simply use int. We provide an templated alias ```i<int N>``` as a readability helper so you can write `i<5>` as an alias to `std::integral_constant<int,5>`.

input_<Ts...>
> input_<Ts...> is our first class type list. Contrary to the type_lists template class of other libraries, input is actually a meta-expression. Whatever it receive, it continue with the Ts. However, this mean that we actually want to  remove the input_ as much as possible, but there is only one way to do so : if input_<T> only contain one type, we can send T instead. This achieve the desired output and is far less restrictive than initially taught. If you ever get a type looking like this : input_<i<1>,input<i<2>>, Ts...>, you can use the meta-expression "flatten" to join them all into a simple input_<i<1>,i<2>,Ts...>

type_expr::nothing
> type_expr::nothing is an alias to type_expr::input_<>. It help the compiler be deterministic and allow us to express a form of error management. For example, getting the third type of input<int,float> would result in a error, but the compiler error is a explosion of nested recursive type instantiation failure. So instead of having to read through thousand of lines of code, we can document when the quoted meta-function return te::nothing.

type_expr::error_<T>
> type_expr::error_<T> is an experimental and recent addition to this code base. Like input<>, pipe_<Fs...> is aware of the existence of error_<E> and will not do additional computation. This propagate the error "message" and allow us to give some hints on how to fixes any error. It's far from perfect and not all quoted meta-functions can have a error_<E> which cover all the bad cases, but so far it helped me mitigate the amount of template error novel I have to read in order to know my error.
 