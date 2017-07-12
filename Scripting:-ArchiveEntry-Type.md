The **ArchiveEntry** type represents an [entry](https://github.com/sirjuddington/SLADE/wiki/Terminology#entry) in SLADE.

## Functions

### getName

**Parameters**
* `boolean` cut_ext: _Whether to cut the extension from the name_

**Returns** `string`

Returns the name of the entry. If `cut_ext` is `true`, the file extension will be cut from the returned name.