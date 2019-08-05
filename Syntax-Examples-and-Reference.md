Printing to console:

```
# This prints 'Hello World'
display: ("Hello World")
# This uses data from the Person class and prints 'Hello! My name is David and I am 20 years old.'
display: ("Hello! My name is "&Person.Name&" and I am "&Person.Age&" years old.)
# This prints 4.
display: (2+2)
display: (2*2)
```

Comments:

```
# This is a comment.
// This is also a comment!
```

Variables:

```
var age: 20
var name: "David"
```

Classes:

```
# This class uses already defined variables for class information. You do not need to use variables for classes.
class Person:
    def Name:
        var(name)
    def Age:
        var(age)
```

Conditionals

```
# Can use 'if Person.Age is > 18'
if Person.Age is greater than 18:
    display: ("This person is an adult!")
else:
    display: ("This person is not an adult.")
```

Functions

```
# This is a function for squaring a number (multiplying it by itself) then displaying it.
func square(x):
    x is (x*x)
    display: (x)
# This is a function for squaring a number and returning it, instead of displaying it.
func square(x):
    x = (x*x)
    return: (x)
```

Lists

```
list = [1, 2, 3, 4, 5]
```