Let's start with the types that you'll play with all the times :

pipe_<Fs...> is our meta-caller. It call each Fs and put it's output into the next Fs. It's the only quoted meta-function to have a static member ::type.

std::integral_constant<T,T value> is the standard non-type constant wrapper. 

input<Ts...> is our first class type list. Contrary to the type_lists template class of other libraries, input is actually a quoted meta-function. Whatever it receive, it continue with the Ts. The foldable meta-expression of this library is optimized to continue with Ts... when the output of the previous quoted meta-function is a input<Ts...>.
 