The `for` statement in `rush` operates much like Rust's. It can either iterate
over a list, or over a range.

The `for` loop has form `for pattern : value { body; to; execute }`

Due to parsing ambiguity, the value must be parenthesized if it is
whitespace-delimited or comma-delimited.

# List iteration

By default, the `for` loops over each element in the given list, and matches
it to the pattern. If the pattern matches, its identifiers are bound, and
the body is executed. Otherwise, that element is skipped. For example:

    for Some(x) : (Other(1), Other(2), Some(3), Other(4), Some(5)) {
        echo $x
    }  # output 3, then 5

# Range iteration

Instead of a list, you can provide a range. For example:

    for x : 0...10 {
        echo $x
    }  # outputs numbers 0 through 10, inclusive
