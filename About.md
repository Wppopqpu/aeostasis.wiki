# About aeostasis

Aeostasis is a light library that offers support for template *meteprogramming*.
It is  written in cpp20 modules.
Currently it is *working in progress*.

# Future plans

- [x] Constants.

- [ ] Type list.

- [ ] Type sets and maps.

- [ ] Injectors for static dependency injection.

A set of auxiliary features will be available as well.

# Usage prospect

```c++
import aeostasis.container.type_map;
using namespace aeos;

//Omitted.......

using MyMap = EmptyMap::Apply
    < SetAt<A, MyA>
    , SetAt<B, FetchByKey<A>>
    , SetAt<C, AsTemplate<MyC, FetchByKey<A>, FetchByKey<B>>>
    >;
MyMap::Get<A>;//MyA
MyMap::Get<B>;//MyA
MyMap::Get<C>;//MyC<MyA, MyA>
```