What is `string_view`
---------------------------

Invariant: `sv.size()` characters, starting at address `sv.data()` represent a string and can be safely read. In particular, `{nullptr, 0}` represents 0-lenght data, reading which does not require a dereference of the null pointer.

Different constructors vary in how we will determine the address, and how we will determine the size. For, `const char *` we will determine the size by iterating through the sequence: not by observing the numeric value of the pointer.

--------------------

0. Pytanie, a jezeli mam:
char const* p = "a";
std::string_view sv(p, 0);
To to jest zero-sized czy not-a-string?

1.1. takes inot accounts -> takes into accounts

2.4 Any value, including zero-sized string, can be represented by null-terminated byte sequence that the pointer need to point to.
Nie rozumiem tego zdania. Dla mnie ono znaczy: dowolna wartosc [stringa], w tym pusty, mozna zareprezentowac

4. . This will make the type not refular: f -> . This will make the type not regular: f.
Tutaj dodadatkowo to nie type bylby nierguralny, tylko funkcje uzywajaca data() zeby miec inne zachowanie.

4. "The not-a-string state is never expected to occur, but if it occurs it is treated as a bug in the program and functions that otain it should immediately stop execution, e.g. by calling std::terminate(), trowing an exception, or performing a comparable avasive action."
Rozumiem, ze ten case jest wspierany przez bierzaca defninicje, nie po wprowadzeniu zmiany proponowanej przez dokument. Chwle mi zajelo zrozumienie tego, bo non stop myslalem, ze ten przypadek jest wspierany przy zdefiniowanu string_view(nullptr).
Przydaloby sie to jakos podkreslic, ktora interpretacja gdzie pasuje.

6.1. But we definately do not want them inour source code. -> But we definately do not want them in our source code.

8.1. The additional benefit is tat your interfaces will clearly indicate f -> The additional benefit is that your interfaces will clearly indicate f

8.1 Tutaj jest zonk z 5 opcja, tym przeciazeniem. Bo o ile z jedno argumentowym to dziala ladnie, to tutaj to jest bardzo bug-prone. Popatrz:
Mialem:
SafeToCompressForWhitelist(p1, p2, p3)
Gdzie, pN to sa char const* ktore moze byc nullem.
Teraz ktos zrobil:
SafeToCompressForWhitelist(s1, p2, p3)
Gdzie s1 to string_view albo string (wazne ze nie wskaznik). Moim jedynym kandydatem jest teraz wersja ze string_view. Ale ona ma UB dla p2 i p3. Wiec to chyba nie jest dobra opcja.

Nie wiem czy wywalic w ogole, czy zatrzymac dla 1 argumentowych. Bo robienie 8 overloadow troche mija sie z celem.

8.1. What can be offered to programmers that want null pointers passed to string_view to remain UB? -> To powino byc 8.2
and ro not use std::string_view  -> and do not
Jak napisac taki zeby sanitizer rozpoznawal?

### 6.5. No need for defensive checks or preconditions

If `std::string_view` is changed as per P0903R1 then in each function taking `std::string_view` a concious decision deeds to be made, what the function should do if it receives not-a-string value.


==========================

Gained: no need for defensive checks


you can only tell three states when you know `string__view` was constructed from `const char *`

-------------------
explain:
we want non-negative numbers:
int can contain negative numbers
unsigned int provides modulo arithmetic
int with precondition !
"constriant on vaues"


--------------------

suggestion for Google:

struct protective_string_view_input
{
  const char * _data;
  size_t _size;

  protective_string_view_input();
  protective_string_view_input(const char *);
  protective_string_view_input(string_view);

  operator string_view()  const;
};

T f(protective_string_view_input sv)
{
  return _f(sv);
}
--------------

  vector<char> v;
  string_view{v.data(),v.size()};

but we can also reasonably appeal to the generic range concept and write

  void f(string_view);

  void g(const int *a,const int *b);
  // more overloads...
  void g(const char *a,const char *b) {f(string_view{a,b-a});}

  template<class I>
  void h(I a,I b) {g(a,b);}

As such, it seems imminently dangerous for a generic library routine to distinguish !sv.data() from any other empty string. 

------------------

ISTM that we basically have two views of what string_view should do with a null pointer. IIUC one group wants calling the ctor with a null pointer to always convert it to and empty string and the other group wants it to be UB.

So what about adding a static variable to string view:

static char*   null_behaviour ; // initialised to either a null pointer or to an empty string.

Now in the relevant ctor when passed a null pointer it uses the value stored in null_behaviour.

-- this is a no-solution
-------------------------

I disallow nullptr only in 1 constructor: I accept it in other constructors and in the object state.

mention that string(null) is ub and we want to repeat in in string_view
Did the caller know they were passing a null? If it was a literal 0/NULL/nullptr, then maybe we can say yes. Otherwise it is arbitrarily hard to say.

- why not implement ub_string_view atop nullable_string_view?

- replace current well-behaved ub with a new unexplored UB.

- default-ctor: empty string but faster (requires no call to `traits::length()`). Guarantee that ptr ==0 may be necessary for compiler to do some assumptions

- observing `.data()` is a bad idea: not value semantic

- mention `span` for analogy


"many people intuitively expect tat passing null ptr will create an empty string"

people want to distinguish in string_view an empty string ad a not-a-string.

if not-a-string is an important distinct state, why is it not reflected in `operator==`

Does a null pointer to an int represent the value zero? If not, what about the difference between integers and null-terminated sequences of characters is different?

we are only talking about sole `const char*` arguments, we are not talking about pointer+size pairs of arguments (like in the other `string_view` constructor or in `char_traits::copy()`).

`string.find_first_of(nullptr)` -> what do you want to do with it?

----------------

incorrectly held beliefs:

1. That `string_view` can store three things:
  data() == nullptr ==> not-a-string
  data() != nullptr && size() == 0 ==> empty string
  size() > 0 ==> string containing at least one character

-----------------
Analogy to replacing `T*` with either `T&` or `unique_ptr<T>`, or "owner"-"not-owner".

----------------------

This argument might be persuasive if (1) string_view were the only type available to you, AND (2) its sole purpose were to help you retrofit old libraries, AND (3) callers had no other way to produce your null value. None of these is within spitting distance of the truth.

---------

  class Buffer { ...
    void write( const string& s );
    void write( long l );
  .. };

  buffer.write( 0 );

This crashes, which is good. If it didn't, it would provide /incorrect/ results, which is much worse.


-------------------

I will add that, in practice, a likely result is a silently wrong answer. For every fopen("", "w+") that reports failure, there is a chdir("") that reports spurious success. (In case it is not clear why chdir's report of success would be spurious: a program that calls chdir EXPECTS something to CHANGE. A result in which nothing changes is overwhelmingly likely to be a mistake, and is also likely to be a readily exploited security hole.)

-------------------

I am afraid Titus's summary, while clarifying some ancillary issues, entirely misses the central point. The problem is not what a library that takes a nulled string_view does with it, nor what should happen if the caller deliberately passes string_view{}, string_view{0,0}, "", nullptr, or NULL, or some other brand of null pointer, nor in how they should go about it.

*The central point is that, for a large majority of extant C and C++ library APIs that take a char* argument, passing a null pointer value violates a precondition for that function.*

For this majority of APIs, passing a null pointer is a 100% reliable indication of a fault in the caller.  By definition, when you are passed that null pointer, it doesn't matter what you do in the library; the state of the program at the point of the call is already known to be big-U undefined, in the worst sense. The only choices you have are (1) conceal the fault and soldier on, hoping nobody notices, or dies, or (2) dump core so the fault can be narrowed from, we can hope, close to where it originated.

It should be clear to all that at the point where the fault is detected, there is no information about where the null value originated. Did unchecked input cause a vector or stack frame overflow? Did the caller flub address arithmetic and zero the wrong thing? Did some other function violate its postcondition by returning a null value? Did the caller fail to check for an error case indicated by a null return value, and just pass the value along? Did the caller mean to call some other function, that would have taken a null pointer to mean something? Was the caller confused about the contract offered by the API? The answer is "maybe", to all of them, or maybe something else. It often takes serious detective work to discover where an errant zero popped up. In all cases, though, that first detection of the fault is the starting point to discover what went wrong.

Is it possible that no one will die, no files will be truncated, no processes will deadlock, and no sensitive data will be exposed, as a consequence of the fault that produced the null pointer? Might the fault be exposed some other way, before any damage happens? Sure. (You might even get rainbows.)

Feelings run strong on this issue because p0903 seeks to define away a key indicator of program faults, just for the sake of a trivial (and dubious) convenience. Those promoting it have demonstrated, again and again, that they have not taken even basic steps to understand what they propose to destroy.

If p0903 were to propose, instead, that the constructor in question, called on a null pointer, would abort and dump core, there might be less resistance. Static analyzers would not be able to flag it as UB, anymore, but it is a peculiar enough way to call abort() that users would welcome a warning, as for a throw in a noexcept function. Optimizers would no longer be able to elide code that directs control flow toward passing a null, as they now can (and certainly sometimes do). And, constructing a string_view would be more expensive, by one precious branch prediction slot and a test-and-branch instruction sequence per conversion site. But, because that change doesn't, in practice, buy us anything over UB, any such costs seem excessive.

-------------------------

mention `f(char* b, char* e)` -- both can be nullptr
---------------
suggestion: use `optional<string_view>` for Google's case?

-------

Making a function strict in what it accepts (even if its domain could be easily extended) helps catch such errors (obviously a question of probabilities, because q may turn out to have a valid value, but still better than before.) 

-----------------

http://wiki.edg.com/pub/Wg21jacksonville2018/P0903/d0903r1.pdf



describe why we want a narrow contract: determine at wchich opint the bug is located and fix it there.


more complicated reasoning

You do not discuss narrow contracts with clients.


wider precondition: wider postcondition

`puts()` ...

----------------------

```c++
BEFORE:
// caller:
    can_compress_ = CheckCompressionType(
        input_headers().GetHeader("User-agent"),
        input_headers().GetHeader("Accept-encoding"),
        output_headers().GetHeader("Content-type"));

// callee:
bool CheckCompressionType(const char *agent,
                          const char *encoding,
                          const char *content_type) {
  if (use_permissive_policy) {
    return SafeToCompressForBlacklist(user_agent, accept_encoding,
                                      content_type);
  }
  return SafeToCompressForWhitelist(user_agent, accept_encoding,
                                    content_type);
}

bool SafeToCompressForWhitelist(const char *user_agent,
                                const char *accept_encoding,
                                const char *content_type) const {
  // If they don't let us know the 3 things we need, we bail
  if (!user_agent || !accept_encoding || !content_type) return false;

  if (!strprefix(accept_encoding, "gzip") &&     // starts with "gzip"
      !strstr(accept_encoding, " gzip") &&       // gzip is a word
      !strstr(accept_encoding, ",gzip")) {
    return false;
  }

  // more logic
  return true;
}
```

-------------

`string_view` also provides the default constructor. For a number of reasons this constructor should not belong to the
interface of `string_view`: it does not create an object that refers to an existing string. What would be the point of declaring a function that requires a string as argument and then calling it with no string? It would still be auseful type without the default constructor. But `string_view` can be used in contexts other than function arguments, and some contexts require a two-phase initialization (first default-construct, next assign the proper value), such as `map[key] = val` in STL `map`s. In those cases the value set by the default constructor is irrelevant as long as it can be safely overwritten, because no-one will read it before it is set again in the second phase of the initialization. So, some valid value just has to be chosen, and "all zeros" makes sense -- this is the only valid (0-size) range that can be constructed without an address to any particular object.

--------------------

This can be illustrated with an example. The following code is supposed to open the indicated file, 
interpret its contents as names, find the best matching name, and finally do something with it:

```c++
const char * fileName = "contents.txt";
const char * foundName = 0; // will be assigned to later
Names names = parse_file(foundName);
foundName = find(names);
// ...
```

There is a bug in this piece of code: pointer `fileName` was supposed to be passed to funciton `parse_file`,
but a different one with a similar name was passed instead. Type-system-wise it is a valid C++ program. 

Whether the bug is detected by tools depends on the type of parameter in `parse_file` and whether this type's converting constructor from `const char *` has a narrow or wide contract.

If the parameter type is `const char *`, this is a null-pointer-dereference type of UB, easily recognized by the tools, and clang's static analyzer issues a warning in this case.

If the parameter type is `std::string`, this is an UB in library and the vendor is allowed to inject arbitrary code in this path.
For instance, cstdlib++ chooses to throw `std::logic_error` in this case.

But if parameter is `string_view` with the widened contract in constructor (as proposed in P0903R1), 
the null pointer is replaced with an arbitrary (zero-sized) valid range, and the bug goes unnoticed: 
neither statically nor at run-time, potentially causing damage.

### 2.1. Analogy with 0- and 2-argument constructors

Proponents of P0903R1 argue that because the default constructor and the constructor `string_view((const char*)0, 0)` render the same state:
`sv.data() == nullptr` and `sv.size() == 0`, it would be "more consistent" or "symmetrical" if `string_view((const char*)0)` also rendered the same state.

We believe that speaking about the "symmetry" or "uniformity" of two constructors is illogical. How does one define when two different constructors are "consistent"? Different constructors serve different purposes, expose different signatures, provide different semantics, and it does not makesense to expect the same postconditions of them.

Let's get back to the purpose of `string_view`. It is supposed to be a replacement (type-safe, type-erased, requiring no memory allocation), primarily in function arguments, for three different ways of passing strings for reading in C++ and (by inheritance) in C:

1. As type `std::string` or a const reference to one.
2. As a pointer to NTBS (Null-terminated Byte String).
3. As a `char` array denoted the pointer to its beginning and its size.

The constructor taking a pointer `p` and a size `s` has a purpose: it is an interface for constructing a view to a string form anything that provides "counted range" interface: a pointer to the beginning of the sequence and the sequence size. This implies the precondition: `[p, p + s)` must be a valid range. You cannot just pass an arbitrary pointer and an arbitrary number. It does allow initialization `string_view((const char*)0, 0)`, but not as a "singular" value representing not-a-range, but because some containers representing valid ranges really encode the state as two zeros:

```c++
std::vector<char> v {};

assert (v.data() == nullptr); // on some implementations
assert (v.size() == 0);
```

`string_view` also provides the default constructor. Its purpose is to mimic the behavior or `std::string` which default constructs to a 0-sized range of characters. Analogously, `std::string_view` default-constructs to a zero-sized range of characters not associated with any object. *Not* in order to be consistent with `string_view{nullptr, 0}` but in order to be consistent with the interface of `std::string`.

The converting constructor taking `const char*` has a purpose: provide the *C interface for strings*. After all, `string_view` was created to provide one interface replacing both C++-style `std::string`s and C-style `const char*`. The C interface for strings is not just type `const char*` alone, but also the semantics characteristic of C-style strings, which are:
- UB if pointer is null,
- UB if pointer points to invalid memory
- UB if there is no character `'\0'` in the pointed to sequence.

Given its purpose, it is expected that this constructor also provides semantics of the C interface for strings. That is, the length of the string is determined by inspecting the pointed to array of charactes (and looking for a `'\0'`). If there is no array, the size cannot be determined.

That the constructor intended for handling C-style strings preserves both the type and the semantics of the C interface for strings seems to us more important than providing "consistency" with other constructors that were designed to handle different interfaces. What we find important is the consistency with the intended purpose for the constructor.

```c++
bool fun(const char * filename, int other_data)
// filename can be null (no file provided by user)
{
  if (file_verification_required)
    if (!is_file_acceptable(filename))
      return false;;
    
  // ...  
}

bool is_file_acceptable(const char * filename)
// filename can be null (no file provided by user)
{
  if (filename == nullptr) return false; // not defensive
  
  chat prefix [BIG_MAGIC_NUMBER];
  const char * dot = std::find(filename, filename + std::strlen(filename), '.');
  std::strncpy(prefix, filaname, std::distance(filename, dot));
  return is_prefix_refistered(prefix);
}
```



## 2. Criticism of P0903R1

In this section we summarize and challenge the rationale provided in P0903R1.





### 2.2. Migrating `char*` APIs to `string_view` APIs made easier?


Finally, note that we do not argue that the decision to treat null pointer as an empty string is inferior in general. We argue against enforcing this decision in the Standard Library vocabulary type. We propose the following point of view. A Standard Library type does not have to be used directly in user programs, but can be used as a building block for a tool that addresses the needs of a user. This is already the case for:

1. Operator `delete`: it is not recommended to use it directly in program logic. but it is very useful when building smart poiter classes.
2. `std::thread`: its behavior to call `std::terminate()` in destructor of a joinable thread makes it inconvinient for direct use. But you can use it (as a subobject) to build your thread classes that call `join()` or `detach()` in their destructor. 

In the similar manner, we recommend writing a derived tool based on `std::string_view` when offering semantics different than these of the C interface for strings. We show how such derived tool can be implemented in 5 lines in the Recomendations section.


### 2.3. Defensive if-statements

One argument oft repeated in the discussions is that inside the function one has to perform the check `sv.empty()` up front anyway in case the `string_view` object is empty, so why not use this check to also test for a string view created from a null pointer. But this works on false assumptions that it should be a good practice to perform such checks. Some programmers do, and some consider it a good practice; but this is also considered a poor practice by others. In the author's working environment no such checks are performed as they are simply incorrect. In our environemnt an empty string is often a valid input, for which we do not need or want to do a branch. Such argument is only convincing in environments that treat an empty string as a "degenerate" value.

It has beed further suggested that if `string_view` is changed as per D0903R1, and if someone is interested in detecting if a `string_view` has been constructed from a null pointer passed as `const char *` argument, one can use a more targeted check `sv.data() == nullptr`. We disagree with this reasoning for two reasons. First, it does not take into consideration that state  `sv.data() == nullptr` can be observed in `string_view`s constructed form real ranges existing in the program! Let us repeat the example:

```c++
std::vector<char> v {};

assert (v.data() == nullptr); // on some implementations
assert (v.size() == 0);

fun({v.data(), v.size()});
```

Default-constructing a `string_view` or constructing it from a null pointer (if it were allowed) renders state `{nullptr, 0}`; but observing state `{nullptr, 0}` does not necessarily mean that a `string_view` was default-constructed or nullptr-constructed.

Second, such suggestions work under the assumption that all programmers by "preventing bugs" mean "detecting invalid input at run-time and taking a different branch (which maybe skips some instructions)". But this is not the case. Some programmers want UB to happen precisely becuse they want to prevent bugs: not necessarily at run-time, not necessarily by taking a different branch and skipping instructions. This has been disussed above.

Also, cluttering the code with defensive checks makes functions longer and more difficult to read and comprehend. For instance, one never knows if a particular `if`-statement is defensive or is part of program logic. This in turn may cause more bugs in the future. In the author's environment, functions never check for nullptr `std::funcion`s or `std::shared_ptr`s. There is a program-wide contract that if someone passes these types to funcitons they are never null, and there is no need to check them time and again at every depth of function call chain:

```c++
void process(std::function<void()> f)
{
  // no check for: f != nullptr
  f();
  // ...
}
```
 