
Even-Odds Using Function
Great question! The **`f`** means **formatted string** (f-string) in Python.

It lets you put variables directly inside a string using `{}`.

### Without `f`

If you write:

```python
a = 10
print('{a} is Even Number')
```

Python treats `{a}` as normal text, so you get:

```text
{a} is Even Number
```

### With `f`

```python
a = 10
print(f'{a} is Even Number')
```

Python sees the `f` and understands:

> "Replace anything inside `{}` with its value."

So you get:

```text
10 is Even Number
```

### Another example

```python
name = "Rahim"
age = 20

print(f"My name is {name} and I am {age} years old.")
```

Output:

```text
My name is Rahim and I am 20 years old.
```

Without f-strings, you could also do:

```python
print(a, "is Even Number")
```

So for your code, this is perfectly fine too:

```python
def is_even(a):
    if a % 2 == 0:
        return str(a) + ' is Even Number'
    else:
        return str(a) + ' is Odd Number'

a = int(input())
print(is_even(a))
```

But **f-strings are usually cleaner and easier to read**.
