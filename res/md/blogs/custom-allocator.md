---
title: "Custom arena-bin allocator"
date: "2026-12-02"
tags: ["cs", "computer-science", "C++", "optimizing"]
wordNum: 0
readTime: 0
---

## Scenario for a custom allocator

Working with high speed machinery usually requires 
software that goes hand in hand with it, meaning 
you need some sort of software that produces reasonable
high speed results. Some machinery like high speed
rails go up to 250km/h. For these transportation railed machines 
a custom protocol called TRDP is used, in itself the protocol is very simple.
You have a header, the header contains things such as a way
to sort the packages you receive and a payload which is
variable length. The [TRDP](https://de.wikipedia.org/wiki/Train_Real_Time_Data_Protocol)
packages themselves can split
in two different payload types, PD (smaller payload size, more frequent)
and MD (bigger payload size, less frequent). Each of these
types has their own payload limit. The problem stems from the
fact that each time a payload comes you will need to allocate
some memory for it and then process the data. Allocating memory
from the heap this often is generally not a good idea. One could say
just use a circular buffer and replace the oldest with the newest package. 
Reasonable, but if there is some sort of delay in the process 
and the oldest package is not yet processed this isn't that desirable.

## The solution (sort of?)

Custom allocators could realistically solve some of this problem.
Writing a custom allocator well, is not so great as there is smart
people already working on the new/delete operator but writing
a custom allocator for things that are restrainted is not such a 
bad decision. 

Requirements:
- We have a size limit on the type of payloads (albeit but types have
a different size... very annoying, because our allocator now
needs to understand 2 different type sizes).
- We can set a cap on how much memory we initially allocate, if theres
a delay that takes us enough time to fill up to the size of the allocator
and we still havent processed anything... well there are other issues
going on elsewhere(so we can opt to drop the old packages or not receive
the new ones).
- We need a way to resuse the memory of the arena, since this arena will
be part of the hotpath of the process, so there needs to be a way
to free and allocate memory.
    - For this I decided to use indexed bins. We have bins equal to the
    number of types of the payloads (2) + an extra bin working as a
    dynamic bin (in case any of the first 2 bins run out of memory, 
    we can use this secondary bin as a replacement).
    - The first 2 bins are only allocating fixed in size payloads
    meaning whatever size of payload the packages need we will allocate
    the maximum needed size, and the dynamic bin simply allocates what
    is needed.
    - Additionally, the user needs to be the one that defines how big 
    each bin is dependend on arena size. I define this as a real number
    that spans from $[0, 1)$. 1 is never reached because we need to leave
    some left over space for the dynamic bin.

(Yea, a lot of requirements and we will see why this is a pain very
soon).

## Implementing this

We need an interface for allowing the user to define their arena size
and the bin sizes. Already this is a pain as we are getting into template
territory, letting users do this in runtime is potentially very
error prone. We can set some limitations with concepts which is a 
C++20 feature and one of my favorite C++20 features.

```cpp
template <class T, auto Value>
  requires std::is_floating_point_v<decltype(Value)>
struct Pair {
  using type = T;
  using value = decltype(Value);
  static constexpr value val = Value;
};

template <typename T> struct is_pair : std::false_type {};

template <typename T, auto Value>
struct is_pair<Pair<T, Value>> : std::true_type {};

template <typename T>
concept IsPair = is_pair<T>::value;

template <IsPair... pairs> static constexpr bool calc_float_sum() {
  constexpr std::array<double, sizeof...(pairs)> arr = {
      static_cast<double>(pairs::val)...};

  double res{};
  for (std::size_t i{}; i < arr.size(); i++) {
    res += arr[i];
  }
  return res < 1.0;
}

template <std::size_t ArenaSize, IsPair... pairs> class Arena {
  static_assert(calc_float_sum<pairs...>,
                "Arena pairs need to be less than 1");
};

```

Before you leave, templates are a very powerful tool that look
like very anicent lost technology that no one can really read. However,
given time and patience, they are very useful and you can do
amazing things with. Realistically, C++ has the only template functionality
out of programming languages I have tried where I find that templates
are actually useful to learn. With templates in C++ you are generating
code, instead of writing it manually. What this interface is doing for us
is simple, we are defining a generic Arena that requires the user
to input the size of the allocator and additionally define what types
their bins take, and how big the size of the bin is dependend on the 
arena size. All that code translates into this for the user.

```cpp
// Arena of size 1 MB where the first bin is PD type, second bin
// MD types and respectively they are size 1 MB * 0.6 and 
// 1 MB * 0.3
//[ Bin 0: PD (60%) | Bin 1: MD (30%) | Dynamic Fallback (10%) ]
Arena<(1<<20), Pair<PD, 0.6>, Pair<MD, 0.3>> allocator; 
```

Our arena is split into bins which means we need a way to figure out 
where one bin stops and where another starts. To do this we make
use of std::array in our ctor.
```cpp
// ...
std::array<std::uint8_t *, sizeof...(pairs) + 1> bins;
std::uint8_t *mem;

Arena() {
  static constexpr std::array<double, sizeof...(pairs)> type_sizes = {
      static_cast<double>(pairs::val)...};

  mem = reinterpret_cast<std::uint8_t *>(std::malloc(ArenaSize));

  std::size_t total_size = 0;

  for (std::size_t i{}; i < sizeof...(pairs); i++) {
    std::size_t size = (static_cast<std::size_t>(ArenaSize * type_sizes[i]));
    bins[i] = mem + total_size;
    total_size += size;
  }


  bins[bins.size() - 1] = mem + total_size;
}
// ...
```
Now we have our allocated memory beautifully split into bins. So far so good,
we now need a way to define which parts of our fixed sized bins 
are empty (not allocated) and which are allocated. After this we can
proceed with the allocate and deallocate methods.
To do this we use a bitset (absolute shit show begins now), specifically
n + 1 bitset, where n in this case is the number of static bins we are using
+ the dynamic bin.

Initially we need a way to know how much the dynamic bin will be in ratio so we
slightly change our signature float calculating function to return a double
the total ratio amount instead of a bool.


```cpp
// ...
using BitsetTuple = decltype(get_arena_partition());
private:
    static constexpr std::size_t dynamic_bin_size = 64; // chunks of dynamic bin
    BitsetTuple bitmap;
// ...


template <IsPair... pairs> static constexpr double calc_float_sum() {
// ...
}

static constexpr auto get_arena_partition() {
  return std::tuple<
      std::bitset<static_cast<std::size_t>((ArenaSize * pairs::val) /
                                           sizeof(typename pairs::type))>...,
      std::bitset<static_cast<std::size_t>(
          (ArenaSize * (1 - calc_float_sum())) / dynamic_bin_size)>>{};
}
```
After all this all thats left is to initialize the bitmap on ctor
and now we finally have a usable structure that we can easily 
allocate and deallocate.

```cpp
Allocator() : bitmap(get_arena_partition()){
//...
}
```







