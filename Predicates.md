# Predicates

## Introduction
The predicate system in SunnySpigotBase has a structure composed of joiners and statements. Statements are basic blocks that evaluate into a boolean, and joiners specify relationships between these statements. The predicate system also supports a context, which can allow you to affect the behaviours of predicates dynamically.

## Statements
Statements are small blocks that evaluate into a boolean. A statement specifies different comparisons between values.

These are the valid statement structures:
- `<value1> > <value2>`, value1 and value2 can parse into a double
- `<value1> < <value2>`, value1 and value2 can parse into a double
- `<value1> >= <value2>`, value1 and value2 can parse into a double
- `<value1> <= <value2>`, value1 and value2 can parse into a double
- `<value1> = <value2>`, value1 and value2 will be compared as strings, and then as doubles
- `<value1> != <value2>`, value1 and value2 will be compared as strings, and then as doubles
Statements can also be `true` and `false`

Values in statements can be expressed as values (`1` or `4.2` or `dog`), and can also be queries to the current world context, as specified by `?<var_name>`.

## Relationships
Relationships specify how different statements interact with each other. They are in the form `<statement1> <relationship> <statement2>`. Relationships can also be organised into groups via brackets.

The relationships available are:
- `AND`, both statements must evaluate to true
- `OR`, at least 1 statement must evaluate to true
- `NAND`, not and, is false iff both statements are true
- `NOR`, not or, is false iff both statements are false
- `XOR`, is true if exactly one statement is true
- `XNOR`, is true if both statements evaluate to the same value

Brackets can separate different relationships, and without brackets, they are evaluated in the order of writing. This means `A AND B OR C` is the same as `(A AND B) OR C`, which is different from `A AND (B OR C)`.

## Examples
`?time > 50 AND (?weather = CLEAR OR ?mobs <= 5)`, true if the time is higher than 50 and the weather is clear or the mobs are lower than 5

`true XOR true`, is false
