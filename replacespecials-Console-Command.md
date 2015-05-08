#### Arguments

* `oldspecial`: number
* `oldarg1`: number _(optional)_
* `oldarg2`: number _(optional)_
* `oldarg3`: number _(optional)_
* `oldarg4`: number _(optional)_
* `oldarg5`: number _(optional)_
* `newspecial`: number
* `newarg1`: number _(optional)_
* `newarg2`: number _(optional)_
* `newarg3`: number _(optional)_
* `newarg4`: number _(optional)_
* `newarg5`: number _(optional)_

#### Description

Replaces the given old line special `oldspecial` (and thing special too if appropriate to map format) in _all_ maps in the current archive with `newspecial`. Optionally, args can also be replaced, as long as the args match (if `oldarg2` is specified then `newarg2` must also be specified).

Does not currently work for UDMF format maps.

[&larr; Back to Console Commands](https://github.com/sirjuddington/SLADE/wiki/Console#console-commands)