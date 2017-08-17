There are various functions built into `rush`. These functions are currently
rather minimal. Many more will be added in the future, once the core language
is more settled.

# add

Adds all numbers it can find in its arguments, even recursively. For example:

    echo $add(1, 2, (3, 4, (5, 6, (7, 8))))  # outputs 36

# cd

Changes working directory; like any other shell.

# debug

Outputs its arguments in a debug format that is useful to `rush` development.

# echo

Outputs its arguments like the traditional `echo` of other shells. Its
arguments are "flattened" (nested lists become part of the outer list),
and output with a space between them.

# equals

Takes exactly two arguments. Returns 1 if they are the same, even recursively
through nested lists.

# eval

Parses and executes its string argument as a `rush` script.

# exit

Exits the shell (or the running script). If an argument is given, that is a
valid integer, that will be used as the return status. Otherwise, status
returned is 0.

# jobs

Lists all background commands. Note that full job control is not yet supported.

# keys

Looks for "dictionary-like" elements in the given list, i.e., lists within the
top level of the list with two elements, and returns to firsts of those pairs
as a new list. This gives a list of values which could be used as keys for
dictionary-like indexing of the original list.

# source

Takes one argument, a file name, which it reads, parses, and executes within
the context it is called in.

# val

If one argument, returns that argument as-is.
If multiple arguments, return them together in a list.

This is useful if you want to specify a literal value where an executable command
would be expected.

# values

Looks for "dictionary-like" elements in the given list, i.e., lists within the
top level of the list with two elements, and returns the seconds of those pairs
as a new list. This gives a list of values which could be accessed as values via
dictionary-like indexing of the original list.
