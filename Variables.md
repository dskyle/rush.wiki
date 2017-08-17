`rush` variables are currently all scoped; global and environment variables are
planned, but not yet implemented.

# Scoped Variables

Variables enter scope via a [[let]], [[match]], [[for]], or [[read]] statement,
or the arguments of a [[function]].
The last until the end of the block they are introduced in; a block is
surrounded by `{` and `}` characters. The top-level of a script is also a
block.

# Global Variables

TODO

# Environment Variables

TODO

# Variable Substitution

Once set, a variable can be used via substition. A substitution always
starts with the `$` character. The substitution can optionally be surrounded
by `{` and `}` characters.

The `$` character may optionally be followed by a `,` character, followed by
the rest of the substitution. This signifies an embedding substitution.
Normally, if a substitution puts a list inside another list, it nests that
list. An embedding substitution inserts the substituted list into the
surrounding list. If the substitution is a simple string, the `,` does nothing.

For example:

    let x = 1 2 3
    let y = 0 $x 4  # same as (0, (1, 2, 3), 4)
    let z = 0 $,x 4  # same as (0, 1, 2, 3, 4)

# Assigning to Variables

Existing variables can be assigned using an equal sign, with no keyword,
as follows:

    let x = 2
    x = 4
    echo $x  # outputs 4

If the variable doesn't exist yet, the assignment operator creates it first,
as though it had `let` with the value `()`.

## Special Assignment Operators

There are 3 additional special asignment operators:

* The `?=` operator assigns only if the value is currently `()`, or if the
variable doesn't exist yet.
* The `+=` operator appends the value to the end of the list contained in
the variable. If the variable is set, but isn't a list, then the variable
is assigned a two-element list, with the existing value first, followed by
the new value. If the variable is not set, or is `()`, then the variable
is set to a one-element list containing the new value.
* The `^=` operator acts like the `+=` operator, except the new value gets
inserted at the start of the list.
