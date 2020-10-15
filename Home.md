# Welcome to the OCA-1ZO-808 wiki!

## Overriding Rules:

**Override Function**
> In this case suppose a parent and child class both have same name of function with own definition. But which function will execute it depends on object type not on reference type on run time.

**Override Variable**
> Variables are resolved at compile-time, methods are resolved at run-time.

## Exception Rules:
**If the superclass method does not declare an exception**
> If the superclass method does not declare an exception, subclass overridden method cannot declare the checked exception but it can declare unchecked exception.

**If the superclass method declares an exception**
> If the superclass method declares an exception, subclass overridden method can declare <u>same, subclass exception or no exception<u> but cannot declare parent exception.

