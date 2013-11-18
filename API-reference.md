### Object casting ###
[`TVMExecutionContext::stackPop()`](#casting-stackPop)
[`TVMExecutionContext::stackPop<T>()`](#casting-stackPop-T)


<a name="casting-stackPop" />
#### `TVMExecutionContext::stackPop()` ####
This method pops an object of TObject* type from the stack of the current executing method.

<a name="casting-stackPop-T" />
#### `TVMExecutionContext::stackPop<T>()` ####
This method does the same as [`TVMExecutionContext::stackPop()`](#casting-stackPop) but it returns an object of T* type.

Example:
```
TObjectArray* messageArguments = ec.stackPop<TObjectArray>();
```

