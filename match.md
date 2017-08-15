The `match` statement works much like Rust's. Given a value, and a set of
patterns, the first such pattern that matches the value has its
associated code block executed. For example:

    let val = Some((2, 4, 6))
    match $val {
        Some((x, y, z)) => {
            echo Got 3-len list $x $y $z
        },
        Some($x) => {
            echo Got something else: $x
        },
        _ => {
            echo Invalid!
        },
    }  # Outputs Got 3-len list 2 4 6

This example shows how `_` can act as the "default" case of the match.
If no pattern matches, no code block is executed. This is not an error.
The `match` statement in this case returns the value it failed to match.
Otherwise, it returns the final value of the block executed.

Note that unlike in Rust, the braces around the code blocks are not optional.
They must be included.

Also, unparenthized whitespace-delimited list literals cannot be used
as the value to match, due to parsing ambiguity issues.
