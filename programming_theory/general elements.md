
Variable

Value

Type

Syntax

Operator

Client

## generic class
A class that doesn't define the data type that it works with, allowing for broader use. In strong-styped languages, this is achieved by using generic paremeters (by convention, T for Type, K for key, V for Value, E for Element, N for Number, or simply one of the letters T S U V, in that order, so first generic param is T, second is S etc.)
Can also have **constraints** applied, ex. in C#:
|      Constraint      |                     Meaning                    |
|--------------------|----------------------------------------------|
| `where T : class `     | T must be a reference type                     |
| `where T : struct`     | T must be a non-nullable value type            |
| `where T : new() `     | T must have a public parameterless constructor |
| `where T : BaseClass` | T must derive from BaseClass                   |
| `where T : IInterface`| T must implement IInterface                    |

See also: [wiki glossary](https://en.wikipedia.org/wiki/Glossary_of_computer_science)

## duck typing
"If it looks like a duck and quacks like a duck, it's a duck".

idea that if a class has a method, you can invoke said method, regardless of what type you're calling it on. Used in languages without strong typing / with dynamic typing.

ex. Pizza(MenuItem).get_price() and ToiletAccess(Services).get_price() are duck typed
