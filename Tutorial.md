This tutorial assumes familiarity with `bash` scripting.
Make sure `rush` is already [[installed|Home]].

First, let's start with a very basic script:

    let msg = "Hello World!"
    echo $msg

This demonstrates our first difference from `bash`. Variables in `rush`
must be declared before use, and the `let` keyword is how we do that.
Also, note that unlike `bash` variable assignment, the equal sign should be
surrounded by whitespace.

In this example, `$msg` is a single string. This script gives the same output:

    let msg2 = Hello World!
    echo $msg2

Now, `$msg` holds an array, with two elements, "Hello" and "World!". This is
one way to create an array, with whitespace separation. There are others:

    let msg3 = (Hello World!)
    let msg4 = Hello, World!
    let msg5 = (Hello, World!)
    let msg6 = Hello(World!)

All of the above `$msg` variables are equivalent to `$msg2`. Which one you use
is a matter of style choice. The last one is meant for lists that represent
function calls (where the first element of the list is the function name to
call), or typed data (the first element names the type of the data).

In this example, the `echo` command is also a whitespace separated list.
We can see what this list looks like, after substitution, using the `repr`
builtin. This function displays values in a form that is valid `rush`
syntax, and illustrates how that value could be constructed directly.

    $ repr echo $msg2
    (echo, (Hello, World!))

All command and function calls are just lists, like this. When a list value
appears where a statement is expected, such as the top-level of a line, it
is executed by finding the command or function that matches the first element
of the list. The remaining elements are arguments. For external commands,
the arguments are "flattened"; all values are brought up to the top level list.
For example, `ls hello.txt world.txt` is equivalent to
`ls (hello.txt, world.txt)`.

You can index lists using `[` and `]`; square brackets. For example:

    echo $msg2[1] $msg2[0]
    # Output: World! Hello

While lists can be nested arbitrarily, on one level of indexing at a time
is currently supported. To index deeper, index one at a time, assigning
to a variable at each level:

    let a = ((1, 2), (3, 4), (5, 6))
    let tmp = $a[1]
    echo $tmp[1] # Output: 4

Lists also support slicing, much like in Rust. To extract a portion of a
list, use a range as index:

    let slice = $a[1...2]
    repr $slice # Output: ((3, 4), (5, 6))

You can use negative numbers to index from the end; -1 is the last element:

    let alpha = (a, b, c, d, e, f, g)
    repr $alpha[-5...-4] # Output: (c, d)

# Functions

You can declare functions using the `fn` keyword:

    fn do_hello(name) {
        echo "Hello, ${name}!"
    }
    do_hello World

Functions can also return arbitrary values:

    fn get_hello(name) {
        return "Hello, ${name}!"
    }
    echo $get_hello(World)

Note that `get_hello` is called from a substitution. When a `$` is followed by a
list instead of single variable name, it is executed as a statement, and the
return value substituted. `rush` also supports the traditional `$(...)`
substitution which captures and substitutes standard output:

    echo "I said, $(do_hello World)"

# if Statement

The syntax for `if` is the same as Rust's:

    if condition {
        body
    } else if condition2 {
        body 2
    } else {
        else body
    }

As is typical, the `else if` and `else` parts are optional.

The `if` statement (as well as the left-hand-sides of the  `&&` and `||`
operators) requires that the condition return either a "0" or "1" string,
for false and true, respectively. Any other value results in an error,
unless there's a known conversion. See [[if]] in the Reference for details.

However, there is one built-in conversion.
External commands return a status code, in the form of a two-length list:

    repr ${test 1 -eq 1}  # Output: (Status, 0)

Therefore, lists of that form can be used in the conditions of an `if`, in
which case a 0 status is true, and anything else is false:

    if test 1 -eq 2 { # Value is Status(1), i.e., false
        echo Not going to run
    } else test 2 -eq 2 { # Value is Status(0), i.e., true
        echo This one should run
    } else {
        echo "Shouldn't run either"
    }

# if let Statement

There's another kind of `if` statement, and it also introduces us to pattern
matching. This is a major feature of Rust, and works similarly in `rush`.

The `let` statement is able to match multiple values:

    let x y z = 1 2 3
    echo $z $y $x   # Output: 3 2 1

The `let` statement tolerates imperfect matches, and makes a best effort:

    let x y z = 1 2
    echo $z $y $x   # Output: 2 1
    let x y z = 1 2 3 4
    echo $z $y $x   # Output: 3 2 1

When combined with `if`, the `if let` statement will execute the block only
if the matching lines up perfectly, and puts the `let` variables into scope
within the block:

    if let x y z = 1 2 3 {
        echo $z $y $x
    }  # Output: 3 2 1
    if let x y z = 1 2 {
        echo $z $y $x
    }  # No output
    if let x y z = 1 2 3 4 {
        echo $z $y $x
    }  # No output

The left-hand-side of the let is called a "pattern". Patterns can include
things other than identifiers. Literals get matched to the corresponding
value on the right-hand-side, and will reject the match if they don't match
(this is ignored for a plain `let`):

    let x = Some(4)
    if let Some(y) = x {
        echo $x
    }  # Output: 4
    if let Other(y) = x {
        echo $x
    }  # No output

There's more on [[Patterns]] in the Reference section.

## while and while let Loops

The `while` and `while let` statements treat their condition just like the `if`
and `if let` statements, but they repeat their bodies until the condition
becomes false 

# match Statement

As in Rust, the `match` statement compares a value to multiple patterns,
and executes the block of the first one that matches. It's like a sequence
of `if let` and `else if let`.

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

Note that the `_` branch acts like a default. It must be last, or else it will
match anything before any other branch gets a chance.

# for Loops

`rush` supports two kinds of for loops; those over a list, and those over
ranges. In both cases, the first part of the for statement is a pattern.
That pattern gets matched for each value, and the body executed if
the pattern does match. Otherwise, that value is skipped:

    for Some(x) : (Other(1), Other(2), Some(3), Other(4), Some(5)) {
        echo $x
    }  # output 3, then 5

Instead of a list, you can provide a range. For example:

    for x : 0...10 {
        echo $x
    }  # outputs numbers 0 through 10, inclusive
