
A Minhi program is exactly a Minhi expression.  Minhi is inspired by Perl, Perl 6, and Lua (in some order).

Comments are from `//` to eol.

## Data

Terms: `&block` (callable/function), `$string`, `#number`, `:type`, `@array`, `%hash`, `^reference`.  (Future? --- `?boolean`, `*float`).  No allomorphs (dualvars).

All variables are lexical; all data structures are held and passed by reference.

No gc, and no way to free allocated memory! :)

Number `0` and empty string are falsy; all other values are truthy.

## Literals

- `\d+` number
- `0[obx]\d+` base-N number
- `'str'` string (no interpolation)

Future: float literals?

## Operators

Precedence high to low.

| Op | Arity | Assoc | Notes |
|---|---|---|---|
|`( )`|||Grouping|
|`is`|2|N|Declare a new lexical variable, type, &c., e.g., `$answer is 42` or `^node is :nodetype`.  The latter creates a new instance.|
|`.`|2|L|Property access, e.g., `^foo.$bar`|
|`-`|1|L|Unary minus|
|MDAS|
|`~`|||strcat (`+` is always numeric)|
|`==` &c.|||Value comparisons|
|`!`|
|`&&`|||Returns the term, not just a logical value.  Short-circuits.|
|`\|\|`|||As `&&`|
|`,`|2|L|List constructor|
|\<adjacency\>|2|L|Call a block (e.g., `&foo 1,2,3` == `&foo(1,2,3)`|
|`=`|2|R|Assignment.  Returns the RHS.|
|`;`|2|L|Separate expressions in a block.  The value of the block is the value of the last expression in the block.|
|---|---|---|---|
|(Possible future expansion) `names`|2|N|Name a block, e.g., for `break` statements.  E.g., `foo names ($x=$x+1; break foo; 42)`|

