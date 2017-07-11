The `slade` scripting namespace contains a set of functions for general interaction with the SLADE application.

---
### logMessage

**Parameters**
  * `string` message: _The message to print to the log_

**Description**\
Writes a message to the SLADE log.

**Example**

    slade.logMessage('This is a log message')

---
### globalError

**Returns** `string`

**Description**\
Returns the most recently generated error message

---
### messageBox

**Parameters**
  * `string` title: _The dialog caption_
  * `string` message: _The message to display_

**Description**\
Shows a simple message dialog

---
### promptString

**Parameters**
  * `string` title: _The dialog caption_
  * `string` message: _The message to display_
  * `string` defaultValue: _The initial default value_

**Returns** `string`

**Description**\
Shows a dialog prompt for the user to enter a string value

---
### promptNumber

**Parameters**
  * `string` title: _The dialog caption_
  * `string` message: _The message to display_
  * `number` defaultValue: _The initial default value_
  * `number` min: _The minimum value allowed_
  * `number` max: _The maximum value allowed_

**Returns** `number`

**Description**\
Shows a dialog prompt for the user to enter a numeric value

---
### promptYesNo

**Parameters**
  * `string` title: _The dialog caption_
  * `string` message: _The message to display_

**Returns** `boolean`

**Description**\
Shows a dialog prompt with 'Yes' and 'No' buttons, returning `true` for yes or `false` for no

---
### browseFile

**Parameters**
  * `string` title: _The dialog caption_
  * `string` extensions: _A formatted list of selectable file extensions (see description for format)_
  * `string` filename: _The name of the file to browse for_

**Returns** `string`

**Description**\
Shows a file browser dialog allowing the user to select a file and returns the full path to the selected file. If no file was selected it will return an empty `string`.

The extensions parameter must be in the following format:

> <Type Name 1>|<Extension 1>|<Type Name 2>|<Extension 2>|...

Where `<Type Name X>` is the name to display in the type selection dropdown, and `<Extension>` is the wildcard file extension for that type

**Example**

    local path = slade.browseFile('Select a File', 'Wad Files (*.wad)|*.wad|All Files|*.*', '')
    slade.logMessage('Selected file ' .. path)

---
### browseFiles

**Parameters**
  * `string` title: _The dialog caption_
  * `string` extensions: _A formatted list of selectable file extensions_

**Returns** `string` array

**Description**\
Shows a file browser dialog allowing the user to select multiple files and returns an array of full paths to the selected files. If no file was selected it will return an empty array. See **browseFile** above for the formatting of the `extensions` parameter.

---
### currentArchive

**Returns** <code>[Archive](https://github.com/sirjuddington/SLADE/wiki/Scripting%3A-Archive-Type)</code>

**Description**\
Returns the archive for the currently open tab in the main SLADE window.

---
### currentEntry

**Returns** <code>[ArchiveEntry](https://github.com/sirjuddington/SLADE/wiki/Scripting%3A-ArchiveEntry-Type)</code>

**Description**\
Returns the currently open entry in the main SLADE window.

---
### currentEntrySelection

**Returns** <code>[ArchiveEntry](https://github.com/sirjuddington/SLADE/wiki/Scripting%3A-ArchiveEntry-Type)</code> array

**Description**\
Returns an array of the currently selected entries in the main SLADE window.

---
### showArchive

**Parameters**
  * <code>[Archive](https://github.com/sirjuddington/SLADE/wiki/Scripting%3A-Archive-Type)</code> archive: _The archive to show_

**Description**\
Shows the tab for the given archive in the main SLADE window.

---
### showEntry

**Parameters**
  * <code>[ArchiveEntry](https://github.com/sirjuddington/SLADE/wiki/Scripting%3A-ArchiveEntry-Type)</code> entry: _The entry to show_

**Description**\
Shows the given entry in a tab in the main SLADE window.