# Recap of CS61A

## Functions
### High order function
- If you do not know how many arguments will be passed into your function, add a * before the parameter name.This way, the function will receive a tuple of arguments and can access the items accordingly.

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

### Recursive function
- Mutual recursive
  - When a recursive procedure is divided among two functions that call each other, the functions are said to be *mutually recursive*.
  - E.g. the function `is_odd` and `is_even`.
  - Mutually recursive functions can be turned into a single recursive function.

### Decorators
A Python decorator allows you to modify a pre-existing function without changing the function's structure.

Specifically, a decorator function is a higher-order function that...

- Takes the original function as an input
- Returns a new function with modified functionality
- This new function must contain **the same arguments** as the original function
- Use the `@` notation to place decorators directly above the function that we are modifying since they better describe how these functions are being changed in our code.

### Memoization
- Notice that the diff functions we wrote in the previous questions are very inefficient: you will likely find that the computer will make the same recursive call multiple times. 
- Store the results of expensive computations in a cache, and retrieve information from the cache in the case we execute a repeated action.

