##### Table of Contents 
[Template Parameters](#template)<br> 
[Member Types](#member-types)<br> 
[Member Constant](#member-constant)<br> 
[Member Functions](#member-functions)<br> 
[Non-member Functions](#member-functions)<br> 
```c++
template<
   class First,
   size_t Extent = std::dynamic_extent,
   class... Others>
class span_tuple;
```
# Template Parameters
**First** - element type; must be a complete object type that is not an abstract class type <br>
**Extent** - the number of elements in the sequence, or std::dynamic_extent if dynamic <br>
**Others** - Rest of the span elements. element type; must be a complete object type that is not an abstract class type <br>

# Member Types
| Member type     | Definition                                                         |
| :-------------- | :----------------------------------------------------------------- |
| element_type   | std::tuple<First, Others...>                                        |
| value_type     | std::tuple<std::remove_cv_t<First>, std::remove_cv_t<Others>...>    |
| size_type      | std::size_t                                                         |
| difference_type| std::ptrdiff_t                                                      |
| pointer        | std::tuple<First*, Others*...>                                      |
| const_pointer  | std::tuple<const First*, const Others*...>                          |
| reference      | std::tuple<First&, Others&...>                                      |
| const_reference| std::tuple<const First&, const Others&...>                          |
| iterator       |[LegacyRandomAccessIterator](https://en.cppreference.com/w/cpp/named_req/RandomAccessIterator), [ConstexprIterator](https://en.cppreference.com/w/cpp/named_req/ConstexprIterator), and [contiguous_iterator](https://en.cppreference.com/w/cpp/iterator/contiguous_iterator) whose value_type is value_type                     |
| reverse_iterator|[std::reverse_iterator](http://en.cppreference.com/w/cpp/iterator/reverse_iterator)\<iterator>                     |

# Member Constant
static constexpr std::size_t extent = Extent;

# Member Functions
| Member functions     | Defintion                  |
| :------------------- | :------------------------- |
| constructor          | constructs a span_tuple    |

## Iterators
| Iterators | Defintion                                   |
| :-------- | :------------------------------------------ |
| begin     | returns an iterator to the beginning        |
| end       | returns an iterator to the end              |
| rbegin    | returns a reverse iterator to the beginning |
| rend      | returns a reverse iterator to the end       |

## Element access
| Element access | Defintion                                                      |
| :------------- | :------------------------------------------------------------- |
| front          | returns a reference to the first elements                       |
| back           | returns a reference to the last elements                        |
| operator[]     | returns a reference to an element in the sequence              |
| data           | returns a pointer to the beginning of the sequence of elements |

## Observers
| Observers  | Defintion                                      |
| :--------- | :--------------------------------------------- |
| size       | returns the number of elements in the sequence |
| size_bytes | returns the size of a sequence in bytes        |
| empty      | checks if the sequence is empty                |

## Subviews
| Subviews | Defintion                                                            |
| :------- | :------------------------------------------------------------------- |
| first    | obtains a subspan consisting of the first N elements of the sequence |
| last     | obtains a subspan consisting of the last N elements of the sequence  |
| subspan  | obtains a subspan                                                    |

# Non-member Functions
| Non-member functions | Defintion                  |
| :------------------- | :------------------------- |
| get                  | returns a single std::span |
