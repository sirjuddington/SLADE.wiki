The **ArchiveEntry** type represents an [entry](https://github.com/sirjuddington/SLADE/wiki/Terminology#entry) in SLADE.

## Properties

| Type | Name | Description |
|:-----|:-----|:------------|
`string` | `name` | The entry name.<br/>As an example, for an entry `Actors/Weapons/Gun1.txt` this will be `Gun1.txt`
`string` | `path` | The path to the entry in the archive, beginning and ending with `/`.<br/>As an example, for an entry `Actors/Weapons/Gun1.txt`, this will be `/Actors/Weapons/`. If the entry isn't in a directory this will be just `/`
<code>[EntryType](https://github.com/sirjuddington/SLADE/wiki/Scripting%3A-EntryType-Type)</code> | `type` | The entry's type information
`number` | `size` | The size of the entry in bytes


## Functions

### formattedName

**Parameters**
* `boolean` includePath: _Whether to include the entry path_
* `boolean` includeExtension: _Whether to include the entry extension_
* `boolean` upperCase: _Whether to convert the entry name to uppercase_

**Returns** `string`

Returns a formatted name of the entry, depending on the parameters given. Note that `upperCase` will not affect the path.

### formattedSize

**Returns** `string`

Returns the size of the entry in a formatted string, eg. "1.3kb"