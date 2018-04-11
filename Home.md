- why not implement ub_string_view atop nullable_string_view?

- replace current well-behaved ub with a new unexplored UB.

- default-ctor: empty string but faster (requires no call to `traits::length()`). Guarantee that ptr ==0 may be necessary for compiler to do some assumptions

- observing `.data()` is a bad idea: not value semantic

- mention `span` for analogy

----------------------


Making a function strict in what it accepts (even if its domain could be easily extended) helps catch such errors (obviously a question of probabilities, because q may turn out to have a valid value, but still better than before.) 

-----------------

http://wiki.edg.com/pub/Wg21jacksonville2018/P0903/d0903r1.pdf



describe why we want a narrow contract: determine at wchich opint the bug is located and fix it there.


more complicated reasoning

You do not discuss narrow contracts with clients.


wider precondition: wider postcondition

----------------------

`string_view` also provides the default constructor. For a number of reasons this constructor should not belong to the
interface of `string_view`: it does not create an object that refers to an existing string. What would be the point of declaring a function that requires a string as argument and then calling it with no string? It would still be auseful type without the default constructor. But `string_view` can be used in contexts other than function arguments, and some contexts require a two-phase initialization (first default-construct, next assign the proper value), such as `map[key] = val` in STL `map`s. In those cases the value set by the default constructor is irrelevant as long as it can be safely overwritten, because no-one will read it before it is set again in the second phase of the initialization. So, some valid value just has to be chosen, and "all zeros" makes sense -- this is the only valid (0-size) range that can be constructed without an address to any particular object.