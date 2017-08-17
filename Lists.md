Lists in `rush` are a core data type. Lists can contain strings, the other
main data type, and other lists.

# Creating Lists

To create a list, there are three syntax options: whitespace-delimited,
comma-delimited, and named.

## Whitespace-delimited Lists

For this option, list elements are separated by any amount of whitespace,
except newlines. For example:

    let x =    1 2   3  4
    let y = (1   2 3 4   )

Both `x` and `y` are equivalent. This syntax cannot express one-element
lists; a parenthesized value is equivalent to that value itself,
not a list containing that value.

## Comma-delimited Lists

These lists are comma separated. Any whitespace surrounding the comma
is optional, and is ignored. Trailing commas are permitted, and are
ignored. For example:

    let x =    1 ,2 ,  3,  4
    let y = (1,   2, 3 ,4   ,)

Use this syntax to express single-element lists. A single value with
a single trailing comma is a single-element list, rather than that
value itself. For example:

    let x = 1,
    let y = (1,)

## Named Lists

Sometimes, the first element of a list has special meaning, such as the
name of a function, or data type. The named list syntax shows this.
For example:

    let x = Foo(bar, baz)
    let y = Foo(bar baz)
    let z = foo bar baz

All of `x`, `y`, and `z` are equivalent. Which one you use is a matter of
style choice (in most cases; sometimes the non-named syntax would require
enclosing parentheses, such as the condition of an `if` statement).
You can represent a single-element list using this syntax: `Foo()` is
equivalent to `(Foo,)`

## Zero-element Lists

To represent a zero-element list, use the syntax `()`. This is used by
`rush` to represent a `void` type for statements and functions which don't
have a logical return type.

# Using Lists

## Indexing Lists

You can index a list, for reading and writing, using square brackets. For
example:

    let a = 1 2 3 4
    echo $a[0]  # outputs 1
    echo $a[3]  # outputs 4
    a[2] = x
    echo $a[2]  # outputs x

You can also use the `?=`, `+=`, and `^=` special assignment operators with
this indexing.

## Slicing Lists

Like Rust, you can also extract multiple values from a list by using slices:

    let a = 1 2 3 4
    echo $a[2...3]  # outputs 3 4

Unlike Rust, ranges are always inclusive on both ends.

You can also assign to list slices:

    let a = 0 1 2 3 4 5
    a[2...4] = x
    repr $a # outputs 0 1 x 5

List slices must be integer ranges. Other ranges are not supported.

The `?=`, `+=`, and `^=` special assignment operators are not supported
when assign to list slices.

## Dictionary-like Lists

You can use a list like a dictionary (or map) object. Each element that
is a two-value list (a pair) is elegible for dictionary-like lookup and
setting. For example:

    let dict = ((a, 1), (b, 2), (c, 3))
    echo $dict["a"]  # outputs 1
    dict["d"] = 4
    echo $dict["d"]  # outputs 4
    echo $dict[3]    # outputs d 4

When getting a key, the list is searched for pair whose first value
matches that key, and returns the second value.
When setting, the list is searched and if there's a matching pair,
it sets the second value; otherwise, it adds a new pair to the end
of the list.

You can also use the `?=`, `+=`, and `^=` special assignment operators with
this indexing.

Note that this list is still a list; searching is O(n) time, not
O(log n) or O(1). This feature is for convenience, not a performance
optimization.
