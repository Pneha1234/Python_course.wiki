## What we will cover
* Comments in Python
  * Inline Comments
  * Multi Line Comments
* Python Variables
  * creating the variables
  * casting
  * type of the variable
  * explicit type casting
  * single or double quotes?
  * case-sensitive

## Comments in Python
***
> Comments can be used to explain Python code.
> Comments can be used to make the code more readable.
> Comments can be used to prevent execution when testing code.

Inline Comments
***
> Comments starts with a #, and Python will ignore them
> ```python
> #This is a comment
> print("Hello, World!")
> ```

Multi Line Comments
***
> Python does not really have a syntax for multi line comments.
> To add a multiline comment you could insert a # for each line:
> ```python
> #This is a comment
> #written in
> #more than just one line
> print("Hello, World!")
> ```

> Or, not quite as intended, we can use a multiline string.
> Since Python will ignore string literals that are not assigned to a variable, we can add a multiline string (triple quotes) in our code, and place your comment inside it:
> ```python
> """
> This is a comment
> written in
> more than just one line
> """
> print("Hello, World!")
> ```

## Python Variables
> Variables are containers for storing data values.
> A variable is created the moment you first assign a value to it.
```python
x = 5
y = "abc"
print(x)
print(y)
```

> Variables do not need to be declared with any particular type, and can even change type after they have been set.
Casting
***
> If we want to specify the data type of a variable, this can be done with casting.
```python
x = str(3)    # x will be '3'
y = int(3)    # y will be 3
z = float(3)  # z will be 3.0
```

type of the variable
***
> We can get the data type of a variable with the type() function.
```python
x = 5
y = "abc"
print(type(x))
print(type(y))
```

explicit type casting
***
> type casting can be done with these data type function
> * Int() : Int() function take float or string as an argument and return int type object.
> * float() : float() function take int or string as an argument and return float type object.
> * str() : str() function take float or int as an argument and return string type object.

> Type Casting int to float:
> ```python
> # int variable
> a = 5 
> # typecast to float
> n = float(a) 
> print(n)
> print(type(n))
> ```

> Type Casting float to int:
```python
# float variable
a = 5.9  
# typecast to int
n = int(a) 
print(n)
print(type(n))
```

> Type casting int to string:
```python
# string variable
a = "5" 
# typecast to int
n = int(a) 
print(n)
print(type(n))
```

single or double quotes?
***
> String variables can be declared either by using single or double quotes:
> ```python
> x = "abc"
> # is the same as
> x = 'abc'
> ```

case-sensitive
***
Variable names are case-sensitive.
```python
a = 4
A = "abc"
#A will not overwrite a
```

[Next Page](https://github.com/Pneha1234/Python_course/wiki/Python-Variables)