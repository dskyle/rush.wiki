Error handling in `rush` uses a special error value type. This type is
usable as a list, where the first element is Err!. You can also create
an error value by using named list syntax using Err! as the name, which
ordinarily would be an invalid name for a list.

Error values are special in that they can only be used by assigning
them with [[let]] or [[match]]. In any other context, they are
returned as-is, bypassing whatever code would have used them.

If an error value would be discarded without being matched, a
warning message is displayed on stderr.

For example:

    let v = ()
    v["foo"] = 1
    echo $v["bar"]

Results in a warning about KeyNotFound.

If instead, we use:

    if let Err!(KeyNotFound(...)) = (echo $v["bar"]) { echo error caught! }

We get the output "error caught!" instead.

Error handling is not yet fully implemented. The error messages shown are raw,
and will be converted into a prettier form in the future.

In addition, some error may result in Rust's panic! feature invoked instead,
which will uncatchably abort the current command or script. These should be
considered bugs, and will be fixed to use the above error handling system
instead in the future.
