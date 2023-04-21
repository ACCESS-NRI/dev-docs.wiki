# Python
All Python code should <i>where possible</i> follow the [PEP 8 - Style Guide for Python Code](https://peps.python.org/pep-0008/).

A quick reference is provided below for some of the most commonly used examples:

## Code style guide

### Package names
Python packages should have short, all-lowercase names. The use of underscores is discouraged as per [PEP 8](https://peps.python.org/pep-0008/#package-and-module-names), however they can be included only if required to improve readability.

Examples: 
* `mypackage`
* `my_complex_package_name`

### Module names
Module names should be short, all-lowercase, and ideally semantic in nature. Underscores can be used in the module name if it improves readability as per [PEP 8](https://peps.python.org/pep-0008/#package-and-module-names).

Examples: 
* `mymodule`
* `my_module`
* `my_more_complex_module`

### Class names  
Class names should be short, ideally semantic in nature, and normally use the <b>CapWords</b> convention as per [PEP 8](https://peps.python.org/pep-0008/#class-names).

Example: 
* `MyNewClass`

### Function and method names  
Function names should be lowercase and ideally semantic in nature with words separated by underscores as necessary to improve readability as per [PEP 8](https://peps.python.org/pep-0008/#method-names-and-instance-variables). 

Examples: 
* `my_function`
* `my_more_complex_function`

### Variable names
Variable names should be lowercase and ideally semantic in nature, with words separated by underscores as necessary to improve readability as per [PEP 8](https://peps.python.org/pep-0008/#method-names-and-instance-variables).

Example:
* `my_variable`
* `my_more_complex_variable`

Note: Never use the characters ‘l’ (lowercase letter el), ‘O’ (uppercase letter oh), or ‘I’ (uppercase letter eye) as single character variable names. In some fonts, these characters are indistinguishable from the numerals one and zero. When tempted to use ‘l’, use ‘L’ instead.

## Documentation
### Docstrings
A docstring is a string literal that occurs as the first statement in a module, function, class, or method definition. Such a docstring becomes the \__doc__ special attribute of that object. All modules should normally have docstrings, and all functions and classes exported by a module should also have docstrings. A full description of docstring best practices can be found in the [PEP 257 - Docstring Conventions](https://peps.python.org/pep-0257/).

Example formatting for a multiline docstring describing a function containing multiple explicit arguments:
 
    `def my_function(arg1, arg2, arg3=True):

    """
    Clear and concise function description.

    Keyword arguments:
    arg1 -- argument description (type: string)
    arg2 -- argument description (type: float)
    arg3 -- argument description (type: boolean, default: True)
    """

        if type(arg1) == str and type(arg2) == float and type(arg3) == bool:

            result = 'winner'

    return result
    ...`
        
        
## Testing

# C

# R