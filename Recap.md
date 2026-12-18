# Recap of CS61A

## Functions

- If you do not know how many arguments will be passed into your function, add a * before the parameter name.This way, the function will receive a tuple of arguments and can access the items accordingly.
- High order function
```py
def function1(function2, arg1):
    def result_function(*args):
        return arg1*function2(*args)
    return result_function

>>> add2mul1000=function1(add2, 1000)
>>> add2mul1000(1,2)
>>> 3000
```
In this case, we use *arg1* to manipulate `function2` , and create a brand new function called `result_function`. The new function receives the same parameters as `function2` and we use **args* to pass the parameters.

- Python resolves variable names using the **LEGB rule** (Local, Enclosing, Global, Built-in), and it determines which scope a variable belongs to when the function is compiled into bytecode, before the code ever executes.
  - If a variable name is assigned anywhere inside a function body, the Python compiler statically classifies that name as a local variable for the entire function, unless explicitly declared `nonlocal` or `global` inside that function.

```py
""" UnboundLocalError example """
def func(n):
    def nest_func(x):
        n -= 1  # rebinding: reads local 'n' before it is assigned -> UnboundLocalError
        return n * x
    return nest_func
```

  - Here we rebind the variable name n via n -= 1, so the compiler treats n as a new local variable. Reading it before it has a value raises UnboundLocalError.

  - To modify the enclosing variable n instead of creating a new local variable, declare nonlocal n inside `nest_func`
  - Note: In a nested function, reading an enclosing variable or mutating a mutable object in place (e.g., lst.append(1)) does not require nonlocal.
