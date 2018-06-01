# Declaring Functions

Declare functions using the `fn` keyword. For example:

    fn repeat(x) {
        return $x $x
    }
    echo ${repeat abc}  # Outputs abc abc

The value of a function's last statement is its implicit return
value if no explicit return is made. For example, the following
is equivalent to the above:

    fn repeat(x) { val $x $x }  # val simply returns its arguments as a value

Note that unlike `bash` functions, `rush` functions can return arbitrary
values, not just a status code.

Functions can actually be declared using any of the list syntaxes, not just
the named-list syntax, and the arguments can be comma or space separated:

    fn foo(bar, baz) { ... }
    fn foo(bar baz) { ... }
    fn "foo" bar baz) { ... }
    fn "foo", bar, baz) { ... }

These declarations are all equivalent. Note that when using syntaxes other
than named-list, the function name must be in quotes.

# Calling Functions

A function call is, just like a command invocation, just a list. As such,
any of the equivalent list syntaxes may be used. In addition, if using
the named list syntax, the surround braces of the substituion are optional.

    echo ${repeat abc}
    echo ${repeat, abc}
    echo ${repeat(abc)}
    echo $repeat(abc)  # All these are the same

Like with variable substitution, the above substitute their values into
their parent list; embedding substitution is also supported with `,` after
the `$`.

Functions can also be called directly, like a command, without substitution:

    fn hi(x) { echo Hello, $x! }
    hi World # Outputs Hello, World!
    hi, World # Same
    hi(World) # Same again

# Overloading

`rush` functions support overloading via pattern matching. A function's
arguments are [[Patterns]], which allow for a kind of weak typing. A
typical use is to constrain a function to lists with a specific
first element.

    fn do_something(MyType(x)) { echo got my $x}
    do_something MyType(4)     # Outputs got my 4
    do_something WrongType(7)  # Error

    fn do_something(WrongType(x)) { echo got wrong $x}
    do_something WrongType(7)  # Outputs got wrong 7
    do_something MyType(4)     # Still outputs got my 4

As another example, a recursive implementation of the fibonacci
sequence could look like this:

    fn fib(...1) {
        return 1
    }

    fn fib(x) {
        return $add($fib($add($x, -1)), $fib($add($x, -2)))
    }

    echo $fib(7)  # outputs 21

If a declared function would be ambiguous in relation to an existing
function, the declaration is rejected, and an error given. Two functions
are ambiguous if the set of all possible inputs their patterns can accept
overlaps, unless one's set strictly contains the other's (without being
the same set).

If a permitted overlap occurs, the one that is more specific, i.e., that
can accept fewer possible inputs, will get picked over the more general one.

Note that Regex patterns are always assumed to overlap ambgiguously with each
other, so you should not rely on them to differentiate function overloads. All
other patterns are compared accurately.

# Member-call syntax

A function with at least one argument may be called using an alternative syntax
which resembles member functions in many languages:

    fn unwrap(Some(x)) { val $x }
    let x = Some(42)
    echo $x$.unwrap()  # Output 42

    (1 2 3)$.add()  # Output 6
    (1 2 3)$.add(4 5)  # Output 15

The member-call operator, `$.`, if followed by a named-list, inserts the prior
value as the first argument to the function call.

# Bound Arguments

When executing a statement, if the first part of the list is itself a
list, and that list doesn't match a declared function, then that first
element gets embedded into the surrounding list, and the call is attempted
again. This means that a list which contains a name of a function, followed
by 1 or more values, can be called like a function, with those values used as
the initial arguments of that call.

For example:

    let two_plus = add 2
    echo $two_plus(3) # expands to ((add 2) 3), then (add 2 3), which returns 5

# Lambdas

Sometimes, you might wish to quickly declare a function to use as a value.
To declare a lambda, use the syntax `$|argument pattern| body` where the body
can be any single expression, including a list of statements inside `{ ... } `
braces. For example:

    fn call_lambda(l, a, b, c) { echo ${$l $a $b $c} }
    call_lambda($|x, y, z| val :$z:$y:$x:, 1, 2, 3)  # Outputs: :3:2:1:

Note that the lambda is inside the surrounding list; it does not "take" the
following values. To include those values, use parenthesis, or braces.

When you create a lambda, a function is generated and registered with a
generated name (that would not normally be declarable, to avoid contention),
and that generated name is returned. For example:

    let l = $|| echo hello
    erepr $l  # Outputs @lambda0@

Lambdas functions are generated only the first time they are seen, so are
safe and efficient to use in loops and in function bodies. However, a lambda
in an `eval`'d string, or a `source`'d file, will be re-generated each time
that string/file is re-executed.

# Capturing Lambdas

A lambda can optionally capture state at the time of creation. Note that as
`rush` does not support reference types, this capture is always by-value.

To capture values, list them (comma separated) inside square brackets after
the closing pipe of the arguments, but before the expression or block:

    let x y z = 1 2 3
    let lambda = $|a b c|[x, y, z] { echo $a $b $c $x $y $z}
    $lambda 4 5 6  # Outputs 4 5 6 1 2 3
    erepr $lambda  # Outputs (@lambda0@, 1, 2, 3)

Note that captures are simply produced by binding the values to the function
name in a list; the function generated actually takes additional corresponding
arguments before the declared arguments of the lambda.

You can also bind arbitrary expressions as captures using `(var = expr)`:

    let x y z = 1 2 3
    let lambda = $|a b c|[(x = $z), (y = $add($x 10)), (z = $x)] { echo $a $b $c $x $y $z }
    $lambda 4 5 6  # Outputs 4 5 6 3 11 1
    erepr $lambda  # Outputs (@lambda1@, 3, 11, 1)
