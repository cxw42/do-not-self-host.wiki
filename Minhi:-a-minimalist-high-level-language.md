## Basics

A Minhi program is exactly a Minhi expression.  Minhi is inspired by Perl, Perl 6, Lua, and Turbo Pascal (in some order).

- Comments are from `//` to eol.
- All errors are fatal

## Data

- Variables: 

  - Scalars: `&block` (callable/function), `$string`, `#number`, `!reference`
  - Collections: `@array`, `%hash`.
  - Future? --- `?boolean`, `*float`.  

- No allomorphs (dualvars).
- Hash keys are coerced to strings.  Arrays and hashes stringify to their addresses.
- Sigils are invariant
- All variables are lexical.
- All collections (arrays and hashes) are held and passed by reference.
- Number `0` and empty string are falsy; all other values are truthy.

- No gc, and no way to free allocated memory! :)

## Literals

- `\d+`: number
- `0[obx]\d+`: base-N number
- `'str'`: string (no interpolation)

Future: float literals?

## Operators

Precedence high to low.  Empty rows separate precedence levels.

| Op | Arity | Assoc | Notes |
|---|---|---|---|
|`( )`|||Grouping|
||
|`"`|1|Prefix|Make a symbol reference (e.g., `"$foo`)|
|`var`|1|Prefix|Declare a new lexical variable.  E.g., `var "$answer`.  Returns a reference to the new variable, so that you can do `var "$x=42` as you would expect.|
||
|`[]`|2|L|Indexing (postcircumfix)|
|`^`|1|Postfix|Dereference pointer|
|<td colspan="3">The effect of these is that you can do `@foo[42]=%thing; %thing[#number+1]='yay'; @foo[42][#number+1]` as you would expect.|
||
|`\`|1|Prefix|Take address, e.g., `!ptr=\@foo`.  Since this is below the above (!), `\@foo[42]` is the address of the `42` element of `@foo`, not the address of `@foo` plus 42 or some such.|
||
|\<adjacency\>|2|L|Call a block.  Although this is treated as an operator, parens are required: `&foo(1,2,3)`, not `&foo 1,2,3`.  This should simplify the parser.  *Open question:* should this be at a different precedence level?|
||
|`neg`|1|L|Unary minus|
||
|`*`|2|L|Multiplication
|`/`|2|L|Floor division
|`mod`|2|L|Modulus
||
|`+`|2|L|Addition or strcat.  Numeric/string is set by the type of the left operand.
|`-`|2|L|Subtraction
||
|`<=` `>=` `<` `>`|2|N|Comparisons.  Numeric/string is set by the type of the left operand.|
||
|`==` `<>` `<=>`|2|N|Comparisons.  Numeric/string is set by the type of the left operand.|
||
|`not`|1|Prefix|Logical negation.  Always returns a number, even for string inputs.
||
|`and`|2|L|Logical AND.  Returns the term, not just a logical value.  Short-circuits.|
||
|`or`|2|L|As `and`, but logical OR|
||
|`??`/`::`|3|R|Ternary operator.  Doubled up to avoid confusion with sigils.|
|`,`|2|L|List constructor|
||
|`->`|2|N|Define a block.  `<oplist> -> <stmts>`.  E.g., `"$a, "$b -> ($a+1)` or, more explicitly, `("$a, "$b) -> ($a+$b+1)`.  Name a dummy variable if it takes no parameters.|
||
|`=`|2|R|Assignment.  Returns the RHS.|
||
|`;`|2|L|Separate expressions in a block.  The value of the block is the value of the last expression in the block.|

### Possible future expansions

| Op | Arity | Assoc | Notes |
|---|---|---|---|
|`names`|2|N|Name a block, e.g., for `break` statements.  E.g., `foo names ($x=$x+1; break foo; 42)`|

## Built-in functions

- `&str(#num)`: stringify `#num`
- `&num($str[, #base])`: convert `$str` as a number in base `#base` (default 10)
- `&type(any)`: Return the type of `any`.
- `&say(...)`: Print `...` then a newline
- `&hear()`: Read a line, remove the trailing newline, and return the line

## User-defined functions

Functions are defined with a variable and a block.  Example:

    var &factorial = "#i -> (
        #i <= 1 ?? 1 :: #i * &factorial(#i-1)
    )
