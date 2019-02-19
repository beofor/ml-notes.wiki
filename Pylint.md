### Generate file with pylint settings
`pylint --generate-rcfile > ~/.pylintrc`

### Main changes to settings
```bash
# Maximum number of characters on a single line.
max-line-length=132

# Regular expression matching correct constant names. Overrides const-naming-
# style.
const-rgx=[a-z_][a-z0-9_]{2,30}$

# Good variable names which should always be accepted, separated by a comma.
good-names=i,
           j,
           k,
           ex,
           Run,
           _,
           e,
           f
```