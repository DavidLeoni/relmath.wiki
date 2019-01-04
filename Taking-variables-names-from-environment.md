
With python it is possible to get variable names from the stack. 

Obviously, for a normal program it's hacky and horrible practice. But for a symbolic processor like this one, it may bring benefits so I want to try it.

To catch variables, we need to be aware variables are stored in dictionaries.
An obvious risk is to give two names to the same expression, which can especially happen if a variable is later assigned an expression previously given to another variable

One way to prevent it is to use `is` instead of equality `==`. It works for objects but not for base values:

```python
>>> x = 5
>>> y = 5
>>> x is y
True
>>> z = []
>>> w = []
>>> z is w
False
```
### Case 1 - two vars same expr

```python
x = RD(1)
y = RD(1)
```

Now, what is the name assigned to `RD(1)` ? I think it should just be the first occurrence, that is `x`

Maybe this is not even so wrong to have two names but probably is less unsurprising to permanently assign `RD(1)` to first occurrence, that is `x`

### Case 3 - two vars and function calculation

```python
x = RD(1)
y = RD(1)*RD(1)
```
Same as previous case

### Case 3 - variable reassignment

```python
x = RD(1)
y = RD(2)
y = RD(1) 
```
Now the expression  `RD(1)` has assigned two names, `x`, and `y`. See previous cases. A better option would be to completely disable reassignment by some AST checking voodoo.

### Case 4.1 - outer var same as inner same instance

```python
with let(): 
    x = RD(1)
    with let():
       y = x
       m = y*y
       # m displays as y*y because y is the closest var found, even if points to very same instance as x
```        


### Case 4.2 - outer var same as inner new instance

```python
with let(): 
    x = RD(1)
    with let():
       y = RD(1)
       m = x*x
       # m displays as x*x because y because even if y is closer it point to a new instance
```

TODO how to force using local exprs? Maybe just manually setting `y = x` is the best to enforce substitutions ?