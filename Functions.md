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

    fn hi() { echo Hello! }
    hi  # Outputs Hello!

# Overloading

`rush` functions support overloading via pattern matching. A function's
arguments are patterns, which allow for a kind of weak typing. A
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
