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

### Object creation and GC protection ###
[`bool SmalltalkVM::checkRoot(TObject* value, TObject** objectSlot)`](#creating-checkRoot)
[`hptr<T> SmalltalkVM::newObject(std::size_t dataSize = 0, bool registerPointer = true)`](#creating-newObject-T)
[`hptr<T> SmalltalkVM::newPointer(T* object)`](#creating-newPointer-T)

<a name="creating-checkRoot" />
#### `bool SmalltalkVM::checkRoot(TObject* value, TObject** objectSlot)` ####
<a name="creating-newObject-T" />
#### `hptr<T> SmalltalkVM::newObject(std::size_t dataSize = 0, bool registerPointer = true)` ####
<a name="creating-newPointer-T" />
#### `hptr<T> SmalltalkVM::newPointer(T* object)` ####