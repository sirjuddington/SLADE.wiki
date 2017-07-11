The **Archive** type represents an archive (wad/pk3/etc) in SLADE.

## Functions

### getFilename

**Parameters**
* `boolean` full: _Whether to return the full path to the file_

Returns the filename of the archive. If `full` is `true`, the full path will be returned, otherwise just the filename.

---
### allEntries

**Returns** <code>[ArchiveEntry](https://github.com/sirjuddington/SLADE/wiki/Scripting%3A-ArchiveEntry-Type)</code> array

Returns an array of all entries in the archive.

---
### getDir

**Parameters**
* `string` path: _The path of the directory to get_

**Returns** <code>[ArchiveDir](https://github.com/sirjuddington/SLADE/wiki/Scripting%3A-ArchiveDir-Type)</code>

Returns the directory in the archive at `path`, or `null` if the path does not exist. If the archive does not support directories (eg. Doom Wad format) the 'root' directory is always returned, regardless of `path`.

---
### createEntry

**Parameters**
* `string` full_path: _The full path and name of the entry to create_
* `number` position: _The position to insert the entry_

**Returns** <code>[ArchiveEntry](https://github.com/sirjuddington/SLADE/wiki/Scripting%3A-ArchiveEntry-Type)</code>

> Description required

---
### createEntryInNamespace

**Parameters**
* `string` name: _The name of the entry_
* `string` namespace: _The namespace to add the entry to_

**Returns** <code>[ArchiveEntry](https://github.com/sirjuddington/SLADE/wiki/Scripting%3A-ArchiveEntry-Type)</code>

> Description required

---
### removeEntry

**Parameters**
* <code>[ArchiveEntry](https://github.com/sirjuddington/SLADE/wiki/Scripting%3A-ArchiveEntry-Type)</code> entry: _The entry to remove_

**Returns** `boolean`

Removes the given entry from the archive (but does not delete it). Returns `false` if the entry was not found in the archive.

---
### renameEntry

**Parameters**
* <code>[ArchiveEntry](https://github.com/sirjuddington/SLADE/wiki/Scripting%3A-ArchiveEntry-Type)</code> entry: _The entry to rename_
* `string` name: _The new name for the entry_

**Returns** `boolean`

Renames the given entry. Returns `false` if the entry was not found in the archive.