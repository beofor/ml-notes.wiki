### String rows concatenation
some string rows in object are concatenated by default even without backslashes:  
```python
txt = ['first row text, ' 
       'second row text']
print(txt)
```
`['first row text, second row text']`

### Inspect attributes of module or function
```python
dir(pd.DataFrame)
```
`['T',
 '_AXIS_ALIASES',
 '_AXIS_IALIASES',
 '_AXIS_LEN',
 '_AXIS_NAMES',
 '_AXIS_NUMBERS',...`

### Disassembler for bytecode
```python
import dis
dis.dis(lambda x: x + 3)
```
```
  1           0 LOAD_FAST                0 (x)
              2 LOAD_CONST               1 (3)
              4 BINARY_ADD
              6 RETURN_VALUE
```

### Formatted string literals
f prefix is similar to str.format() with replacement values inside string
```python
name = "Fred"
f"He said his name is {name}."
```
`'He said his name is Fred.'`

### Unpacking arguments of function
(without it we get `missing 2 required positional arguments: 'y' and 'z'` error)
```python
def print_vector(x, y, z):
    print(f'{x} {y} {z}')
vector = (0, 1, 0)
print_vector(*vector)
```
`0 1 0`

### Function code attributes
```python
def greet(name):
    print(f'Hello {name}')

greet.__code__.co_consts
```
`(None, 'Hello ')`

```
greet.__code__.co_varnames
```
`('name',)`

