#### Arguments

* `typename`: string _(optional)_
* `force`: keyword _(optional)_

#### Description

Without parameters, this command gives a list of existing entry types and their aliases. With `typename` specified (corresponding to a type name), it attempts to identify all selected entries to that type. This can be useful if an entry is misidentified as a different type from what it actually is.

With a parameter and the `force` keyword passed as second parameter, this bypasses the identification check. _Warning: doing so can be dangerous. Make sure you know what you are doing when using the `force` keyword._

[&larr; Back to Console Commands](https://github.com/sirjuddington/SLADE/wiki/Console#console-commands)