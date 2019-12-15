
I wanted to learn a feature of C++ which is meta-programming because some cool people talked a lot about it in CppCon and BoostCon ( CppNow ). I've read the C++ template Book by David Vandevoorde, Nicolai M. Josuttis and Douglas Gregor and I tried to reproduce some construct like tuple and variant armed with compiler-explorer and a lot of patience.
While I was "_successful_", I didn't feel like I mastered it. Compiler errors novel was still daunting. 

So I did what I usually do and try my strategy of "Follow the Wizard". Which is to say listen and learn from the person that seems to have the best ideas about it but don't try to follow any kind of guideline. This person was not a Wizard but a Norse god in the name of Odin Holmes.
Long story short, I've tried to learn to use his library Kvasir::mpl and then Boost(not yet!)::tmp but I've just ended up trying to reproduce the latter. I was just trying to see if any trick could compile under GCC4.3 at my job and was successful. Obviously, std=gnu++0x under GCC4.3 means no constexpr, alias template, auto, and other cool stuff.

However, while using my equivalent of Boost(not yet!)::tmp, I always ended up with the same "pattern" of listifying and using is_<list_<ts...>,Cn> only because is_ can only contain two types. 
Also, I was able to reproduce fork_ ( a less optimal version of tee_ ) but I ended up with the same problem : Each meta-function were returning by default a list_<Ts...> of the results, but I could not say ether to keep things wrap or not. Basically, it was an interface problem but it was difficult to mix a solution with the initial design.

<details><summary>More details</summary>
<p>
Given list_< Rs1... >, list_< Rs2... > , I could not find a way to express that I wanted to end with list_< Rs1... >,Rs2... or Rs1...,list_< Rs2... >
</p>
</details>

This was... a strange problem. Something wasn't right and all my workaround felt half baked. Even Odin's solution wasn't satisfying. Only the last meta-functions before the Continuation type was able to be set to identity_. 

I don't want to say I had a revelation, but I had the idea that instead of folding value_types, I would fold meta-functions. This was a wild idea but I had a working prototype the same day. I was still fighting against the interface, especially function that returns multiple types, but it felt natural and reduced by a lot the number of <> bracket needed to compile.

At this point, I returned home and try to start from the ground up with this prototype and now you are reading the result. 