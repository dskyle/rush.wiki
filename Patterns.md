`rush` supports a variation of Rust's pattern matching. Much of the syntax
is the same, but there are some differences.

# List matching

A pattern can specify lists using the same syntax as list values, using
any of the 3 list styles. A list value will match the pattern if it is
the same length as the pattern list, and each element also matches.

# Literal matching

A literal string (in quotes) matches only if the corresponding value is
the same string.

# Wildcard matching

A `_` matches anything, and that corresponding value is ignored.

A `...` matches everything until the end of the current list, and those values
are ignored.

# Identifier matching

An identifier (legal variable name, not in quotes) matches anything; whatever
would be matched against it is instead stored in a new variable with that
identifier as name. Note that this will not overwrite an existing variable,
only hide it.

## Constrained Identifier matching

You can apply constraints to what an identifier matches using
`( id = pattern )` syntax. For example:

    let x = Foo(4)
    match $x {
      ( y = Foo(_) ) => { echo is a foo: $y },
      ( y = Bar(_) ) => { echo is a bar: $y },
    }  # outputs is a foo: Foo 4

Identifier bindings in the pattern are permitted, but are ignored entirely.

# Range matching

Ranges can act as patterns. They match values that fall within those ranges.
For example, ranges include `0...100` and `apple...zebra`. Each will match
values falling between those values, inclusively.

# Regex matching

Regular expressions can also act as patterns. To designate a regex, surround
it with `$/ ... /`; for example, `$/[a-z]+/`. In addition to acting as a
constriant, regex also binds variables. Full matched expression is
assigned to `$_0`. Each parenthesized sub-expression is assigned as well,
starting with `$_1` and increasing for each one, in order of the opening
parenthesis. For example:

    let /([0-9]+)([a-z]+)/ = 123abc
    echo $_0 :: $_1 :: $_2  # Outputs 123abc :: 123 :: abc

# String alternatives matching

You can match a list of alternative string literals by enclosing them
in `( ... )` parentheses, and separating them with `|` pipes. For example:

    let x = 'b'
    if let (y = (a | b | c)) = $x { echo Found $y } else { echo Not found }
    # Outputs Found b
    let x = 'd'
    if let (y = (a | b | c)) = $x { echo Found $y } else { echo Not found }
    # Outputs Not found
