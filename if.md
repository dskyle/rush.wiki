The `if` statement branches based on a condition it executes.
The condition must return either "0", for false, or "1", for true.
Any other value is an error, unless an overload of "op::bool" matches
it, and returns a one or zero itself. Such an overload is builtin for
the "Status(n)" return list of commands. For example:

    if (ls example.txt) {
        echo it exists!
    } else {
        echo its gone!
    }

Note, unparenthized whitespace-delimited list literals cannot be used
as the value to match, due to parsing ambiguity issues.

# if let

The `if` statement may be combined with `let` to form a conditional
assignment. The block in this case is only executed if the pattern
fully matches the value. This is essentially equivalent to a `match`
statement with only a single pattern.

    let val = Some(4)
    if let Some(x) = $val {
        echo $x
    } # Outputs 4
    if let Other(x) = $val {
        echo $x
    } # No output
