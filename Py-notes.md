### String rows concatenation
some string rows in object are concatenated by default even without backslashes:  
```python
txt = ['first row text, ' 
       'second row text']
print(txt)

['first row text, second row text']
```

### Inspect attributes of module or function
```python
dir(pd.DataFrame)

['T',
 '_AXIS_ALIASES',
 '_AXIS_IALIASES',
 '_AXIS_LEN',
 '_AXIS_NAMES',
 '_AXIS_NUMBERS',...
```

### Disassembler for bytecode
```python
import dis
dis.dis(lambda x: x + 3)

  1           0 LOAD_FAST                0 (x)
              2 LOAD_CONST               1 (3)
              4 BINARY_ADD
              6 RETURN_VALUE
```

