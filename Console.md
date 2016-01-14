<p align='center'><img src=https://raw.githubusercontent.com/wiki/sirjuddington/SLADE/Images/console.png></p>

SLADE features a console which serves two main purposes:
* Log certain events and actions, which can be useful for troubleshooting
* Offer an interface to use certain obscure or usually not useful commands

The console can be toggled by Ctrl-2 or through the View menu. It can be free-floating or docked in the main window.

## Console Commands

Below is a list of valid console commands, with descriptions of the commands and the arguments they take. As this list is not likely to always be complete, for a full list of console commands, type `cmdlist` in the SLADE console.

Many console commands apply to the entry or entries currently selected in the entry list panel. Some apply only to one selected entry (notably, all those that modify an image, which will only work if said image is being displayed in the entry panel). Others are more general.

> Warning: console commands are for users who know what they are doing. If used incorrectly or on the wrong entries, some of them can destroy the content of the entry or otherwise provoke bugs.

#### General

* [cmdhelp](https://github.com/sirjuddington/SLADE/wiki/cmdhelp-Console-Command)
* [cmdlist](https://github.com/sirjuddington/SLADE/wiki/cmdlist-Console-Command)
* [cvarlist](https://github.com/sirjuddington/SLADE/wiki/cvarlist-Console-Command)
* [echo](https://github.com/sirjuddington/SLADE/wiki/echo-Console-Command)
* [list_archives](https://github.com/sirjuddington/SLADE/wiki/list_archives-Console-Command)
* [open](https://github.com/sirjuddington/SLADE/wiki/open-Console-Command)
* [run](https://github.com/sirjuddington/SLADE/wiki/run-Console-Command)
* [splash](https://github.com/sirjuddington/SLADE/wiki/splash-Console-Command)

#### Archive

These commands act on the currently open archive (ie. the currently selected archive tab)

* [cd](https://github.com/sirjuddington/SLADE/wiki/cd-Console-Command)
* [find](https://github.com/sirjuddington/SLADE/wiki/find-Console-Command)
* [ren](https://github.com/sirjuddington/SLADE/wiki/ren-Console-Command)
* [replacespecials](https://github.com/sirjuddington/SLADE/wiki/replacespecials-Console-Command)
* [replacetextures](https://github.com/sirjuddington/SLADE/wiki/replacetextures-Console-Command)
* [replacethings](https://github.com/sirjuddington/SLADE/wiki/replacethings-Console-Command)

#### Entry

These commands act on the currently selected entry or entries

* [addimfheader](https://github.com/sirjuddington/SLADE/wiki/addimfheader-Console-Command)
* [fixpngcrc](https://github.com/sirjuddington/SLADE/wiki/fixpngcrc-Console-Command)
* [palconv](https://github.com/sirjuddington/SLADE/wiki/palconv-Console-Command)
* [size](https://github.com/sirjuddington/SLADE/wiki/size-Console-Command)
* [type](https://github.com/sirjuddington/SLADE/wiki/type-Console-Command)

#### Graphics

These commands act on the currently selected gfx entry

* [crop](https://github.com/sirjuddington/SLADE/wiki/crop-Console-Command)
* [imgconv](https://github.com/sirjuddington/SLADE/wiki/imgconv-Console-Command)
* [mirror](https://github.com/sirjuddington/SLADE/wiki/mirror-Console-Command)
* [rotate](https://github.com/sirjuddington/SLADE/wiki/rotate-Console-Command)

#### Console tools

These commands perform various operations to recover data from console ports of Doom

* [palconv64](https://github.com/sirjuddington/SLADE/wiki/palconv64-Console-Command)
* [palconvpsx](https://github.com/sirjuddington/SLADE/wiki/palconvpsx-Console-Command)
* [vertex32x](https://github.com/sirjuddington/SLADE/wiki/vertex32x-Console-Command)
* [vertexpsx](https://github.com/sirjuddington/SLADE/wiki/vertexpsx-Console-Command)
* [lightspsxtopalette](https://github.com/sirjuddington/SLADE/wiki/lightspsxtopalette-Console-Command)

#### Build Engine tools

These commands perform various operations on Build engine data

* [lookupdat](https://github.com/sirjuddington/SLADE/wiki/lookupdat-Console-Command)
* [palettedat](https://github.com/sirjuddington/SLADE/wiki/palettedat-Console-Command)
* [tablesdat](https://github.com/sirjuddington/SLADE/wiki/tablesdat-Console-Command)

#### Map Editor

These commands act on the currently open map

* [m_check](https://github.com/sirjuddington/SLADE/wiki/m_check-Console-Command)
* [m_show_item](https://github.com/sirjuddington/SLADE/wiki/m_show_item-Console-Command)

#### Scripting
* [lua_exec](https://github.com/sirjuddington/SLADE/wiki/lua_exec-Console-Command)
* [lua_execfile](https://github.com/sirjuddington/SLADE/wiki/lua_execfile-Console-Command)