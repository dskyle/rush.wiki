The `read` statement works like `bash`'s `read` builtin. It reads a line
from stdin, and assigns words to the given variable names. The last
variable gets the remainder of the line, if there is more than one
word left. For example:

    echo "1 2 3 foo\n4 5 6 bar" | while read x y z {
        echo "($x)" "($y)" "($z)"
    }

The output is:

    (1) (2) (3 foo)
    (4) (5) (6 bar)
