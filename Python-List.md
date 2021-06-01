## What we will cover
* Python List
  * Lists are Ordered
  * Lists can contain arbitrary objects
  * Lists elements can be accessed by Index
  * Lists can be nested
  * Lists are mutable
  * Lists are dynamic

### Python List
***
> A list is a collection of arbitrary objects, somewhat akin to an array in many other programming languages but more flexible.
> ```python
> a = ['a', 'b', 'c', 'd']
> ```

### Lists are ordered
***
> The order in which you specify the elements when you define a list is an innate characteristic of that list and is maintained for that list’s lifetime.
> Lists that have the same elements in a different order are not the same.
> ```python
> >>> [1, 2, 3, 4] == [4, 1, 3, 2]
> False
> ```

### Lists can contain arbitrary objects
***
> The elements of a list can all be the same type:
> ```python
> >>> a = [2, 4, 6, 8]
> >>> a
> [2, 4, 6, 8]
> ```
> Or the elements can be of varying types:
> ```python
> >>> a = [21.42, 'Hello World', 3, 4, 'Python', False, 3.14159]
> ```
> Lists can even contain complex objects, like functions, classes, and modules as well.
> ```python
> >>> int
> <class 'int'>
> >>> len
> <built-in function len>
> >>> def my_function():
> ...     pass
> ...
> >>> my_function
> <function my_function at 0x035B9030>
> >>> import math
> >>> math
> <module 'math' (built-in)>
> >>> a = [int, len, my_function, math]
> ```

### List Elements Can Be Accessed by Index
***
> Individual elements in a list can be accessed using an index in square brackets
> List indexing is zero-based as it is with strings.
> ```python
> >>> a = ['a', 'b', 'c', 'd', 'e', 'f']
> >>> a[0]
> 'a'
> >>> a[2]
> 'c'
> >>> a[5]
> 'f'
> ```
> a negative list index counts from the end of the list:
> ```python
> >>> a[-1]
> 'f'
> >>> a[-2]
> 'e'
> >>> a[-5]
> 'b'
> ```
> Slicing also works. If a is a list, the expression a[m:n] returns the portion of a from index m to, but not including, index n
> ```python
> a[2:5]
> [c, d, e]
> ```
> Omitting the first index starts the slice at the beginning of the list, and omitting the second index extends the slice to the end of the list:
> ```python
> >>> print(a[:4], a[0:4])
> >>> print(a[2:], a[2:len(a)])
> >>> a[:4] + a[4:]
> >>> a[:4] + a[4:] == a
> True
> ```
> You can specify a stride—either positive or negative
> ```python
> >>> a[0:6:2]
> >>> a[1:6:2]
> >>> a[6:0:-2]
> ```

> The in and not in operators
> ```python
> >>> a
> ['foo', 'bar', 'baz', 'qux', 'quux', 'corge']
> >>> 'qux' in a
> True
> >>> 'thud' not in a
> True
> ```
> The concatenation (+) and replication (*) operators
> ```python
> >>> a
> ['foo', 'bar', 'baz', 'qux', 'quux', 'corge']
> >>> a + ['grault', 'garply']
> ['foo', 'bar', 'baz', 'qux', 'quux', 'corge', 'grault', 'garply']
> >>> a * 2
> ['foo', 'bar', 'baz', 'qux', 'quux', 'corge', 'foo', 'bar', 'baz',
> 'qux', 'quux', 'corge']
> ```

> Lists and String are both special cases of a more general object type called an iterable

Lists can be nested
***
>  A list can contain sublists, which in turn can contain sublists themselves, and so on to arbitrary depth.
> ```python
> >>> x = ['a', ['bb', ['ccc', 'ddd'], 'ee', 'ff'], 'g', ['hh', 'ii'], 'j']
> >>> x
> ['a', ['bb', ['ccc', 'ddd'], 'ee', 'ff'], 'g', ['hh', 'ii'], 'j']
> ```

### Lists is mutable
***
> The list is the first mutable data type you have encountered. Once a list has been created, elements can be added, deleted, shifted, and moved around at will.

Modifying a Single List Value
***
A single value in a list can be replaced by indexing and simple assignment
```python
>>> a = ['foo', 'bar', 'baz', 'qux', 'quux', 'corge']
>>> a
['foo', 'bar', 'baz', 'qux', 'quux', 'corge']
>>> a[2] = 10
>>> a[-1] = 20
>>> a
```
we can’t do this with a string
A list item can be deleted with the del command
```python
>>> a = ['foo', 'bar', 'baz', 'qux', 'quux', 'corge']
>>> del a[3]
>>> a
['foo', 'bar', 'baz', 'quux', 'corge']
```

