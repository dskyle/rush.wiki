The let statement is the most basic form of variable introduction and pattern
matching. The syntax is the let keyword, followed by a pattern, then the
equal sign, followed by the value. Note that the equal sign should have spaces
around it, to avoid confusion with command arguments that sometimes include
embedded equal signs. For example:

    let x y z = 1 2 3
    echo $x : $y : $z  # Outputs 1 : 2 : 3

The let statement does a "best effort" matching. It ignores mismatches in
list lengths, and literal, range, and regex mismatches. To check for matches,
instead use [[match]] or [[if let|if]] statements.

Every variable mentioned in the `let` will get assigned (the empty list, if
no appropriate value exists on the right-hand-side), and these assignments
introduce new variables. If existing variables have the same name, they
are shadowed, not overwritten.
