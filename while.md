The `while` statement in `rush` repeats a code block until its condition
is false, determined as with [[if]].

Note, unparenthized whitespace-delimited list literals cannot be used
as the value to match, due to parsing ambiguity issues.

# while let

Like [[if]], there is a `while let`
variant which loops as long as the pattern successfully matches, while
binding to variables in the pattern accordingly.
