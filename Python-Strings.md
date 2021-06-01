## What we will cover
* Strings are Arrays
* Looping Through a String
* String Length
* Check String
* Slicing Strings
* Modify Strings
* Concatenate Strings
* Format Strings
* Escape Characters

### Strings are Arrays
***
> strings in python are arrays of bytes. Square brackets can be used to access elements of the string.
> ```python
> a = "Hello, World!"
> print(a[1])
> ```

### Looping Through a String
***
> Since strings are arrays, we can loop through the characters in a string, with a for loop.
> ```python
> for x in "python":
>   print(x)
> ```

### String Length
***
> To get the length of a string, use the len() function.
> ```python
> a = "Hello, World!"
> print(len(a))
> ```

### Check String
***
> To check if a certain phrase or character is present in a string, we can use the keyword in
> ```python
> txt = "Python is free!"
> print("free" in txt)
> ```
> To check if a certain phrase or character is NOT present in a string, we can use the keyword not in
> ```python
> txt = "Python is free!"
> print("are" not in txt)
> ```

### Slicing Strings
***
> we can return a range of characters by using the slice syntax.
> Specify the start index and the end index, separated by a colon, to return a part of the string.
> Get the characters from position 2 to position 5 (not included):
> ```python
> b = "Hello, World!"
> print(b[2:5])
> ```
Slice From the Start
***
> By leaving out the start index, the range will start at the first character
> ```python
> b = "Hello, World!"
> print(b[:5])
> ```

Slice To the End
***
> By leaving out the end index, the range will go to the end.
> ```python
> b = "Hello, World!"
> print(b[2:])
> ```

Negative Indexing
***
> Use negative indexes to start the slice from the end of the string
> ```python
> b = "Hello, World!"
> print(b[-5:-2])
> ```

### Modify Strings
***
> Python has a set of built-in methods that you can use on strings.

Upper Case
***
> The upper() method returns the string in upper case
> ```python
> a = "Hello, World!"
> print(a.upper())
> ```
Lower Case
***
> The lower() method returns the string in lower case
> ```python
> a = "Hello, World!"
> print(a.lower())
> ```

Remove Whitespace
***
> Whitespace is the space before and/or after the actual text, and very often you want to remove this space.
> The strip() method removes any whitespace from the beginning or the end
> ```python
> a = " Hello, World! "
> print(a.strip())
> ```

Split String
***
> The split() method returns a list where the text between the specified separator becomes the list items.
> ```python
> a = "Hello, World!"
> print(a.split(",")) # returns ['Hello', ' World!']
> ```

### String Concatenation
***
> To concatenate, or combine, two strings you can use the + operator.
> ```python
> a = "Hello"
> b = "World"
> c = a + b
> print(c)
> ```

### Format Strings
***
> we cannot combine strings and numbers.But we can combine strings and numbers by using the format() method!
> The format() method takes the passed arguments, formats them, and places them in the string where the placeholders {}.
> ```python
> age = 24
> txt = "My name is Mr.Smith, and I am {}"
> print(txt.format(age))
> ```

### Escape Characters
***
To insert characters that are illegal in a string, we use an escape character.
An escape character is a backslash \ followed by the character we want to insert.
```python
txt = "We are \"Python\" developers."
```

[Assignment](https://github.com/Pneha1234/Python_course/wiki/String-Assignment)






