## Contents
1. [General](map-editor-key-bindings#general)
1. [General 2D Mode](map-editor-key-bindings#general-2d-mode)
1. [Lines Mode](map-editor-key-bindings#lines-mode)
1. [Sectors Mode](map-editor-key-bindings#sectors-mode)
1. [Things Mode](map-editor-key-bindings#things-mode)
1. [General 3D Mode](map-editor-key-bindings#general-3d-mode)
1. [3D Mode Camera](map-editor-key-bindings#3d-mode-camera)
1. [3D Mode Light Level](map-editor-key-bindings#3d-mode-light-level)

## General
These shortcuts are either situational or can be used no matter what the current edit mode is.

| Action  | Default Keys | Description |
|:--------|:------------:|:------------|
Accept edit | `Enter` | 
Cancel edit | `Escape` | 
Toggle 3d mode | `Q` | 
Take Screenshot | `Ctrl`+`Shift`+`P` | 

## General 2D Mode
These shortcuts can be used in any 2D editing mode (Vertices, Lines, Sectors or Things)

| Action  | Default Keys | Description |
|:--------|:------------:|:------------|
Clear selection | `C` | 
Pan view | `Mouse3`<br>`Ctrl`+`Space` | 
Toggle item move mode | `Z` | 
Zoom in (towards mouse) | `MWheelUp` | 
Zoom out (towards mouse) | `MWheelDown` | 
Zoom in (towards screen center) | `+` | 
Zoom out (towards screen center) | `-` | 
Zoom in, show current object | `Shift`+`+`<br>`Shift`+`MWheelUp` | 
Zoom out, show full map | `Shift`+`-`<br>`Shift`+`MWheelDown` | 
Scroll left | `Left` | 
Scroll right | `Right` | 
Scroll up | `Up` | 
Scroll down | `Down` | 
Increment grid level | `[` | 
Decrement grid level | `]` | 
Vertices mode | `V` | 
Lines mode | `L` | 
Sectors mode | `S` | If already in a sector edit mode, cycles to the next [[sector edit mode]] (Normal &rarr; Floors &rarr; Ceilings)
Things mode | `T` | 
Cycle flat type | `Ctrl`+`F` | 
Split nearest line | `Ctrl`+`Shift`+`S` | 
Lock/unlock hilight | `Ctrl`+`H` | 
Begin line drawing | `Space` | 
Begin shape drawing | `Shift`+`Space` | 
Create object | `Insert` | 
Delete object | `Delete` | 
Copy object properties | `Ctrl`+`Shift`+`C` | 
Paste object properties | `Ctrl`+`Shift`+`V` | 

## Lines Mode
These shortcuts can only be used when in lines edit mode

| Action  | Default Keys | Description |
|:--------|:------------:|:------------|
Change texture(s) | `Ctrl`+`T` | Opens the [[quick texture selector|Quick-Texture-Selector-(Line)]]
Flip line(s) | `F` | 
Flip line(s) but not sides | `Shift`+`F` | 
Begin tag edit | `Shift`+`T` | 

## Sectors Mode
These shortcuts can only be used when in sectors edit mode

| Action  | Default Keys | Description |
|:--------|:------------:|:------------|
Light level up 16 | `'` | If the map is in [[UDMF]] format with [[ZDoom extensions|ZDoom-UDMF-Extensions]] enabled, the behaviour changes depending on the [[sector edit mode]]:<br><li> Normal: Changes the sector light level<br><li> Floors: Changes the floor light level<br><li> Ceilings: Changes the ceiling light level
Light level up 1 | `Shift`+`'` | See above
Light level down 16 | `;` | See above
Light level down 1 | `Shift`+`;` | See above
Floor height up 8 | `Ctrl`+`>` | 
Floor height up 1 | `Ctrl`+`Shift`+`>` | 
Floor height down 8 | `Ctrl`+`<` | 
Floor height down 1 | `Ctrl`+`Shift`+`<` | 
Ceiling height up 8 | `Alt`+`>` | 
Ceiling height up 1 | `Alt`+`Shift`+`>` | 
Ceiling height down 8 | `Alt`+`<` | 
Ceiling height down 1 | `Alt`+`Shift`+`<` | 
Height up 8 | `>` | Behaviour depends on the sector edit mode:<br><li>Normal: Changes both the floor and ceiling heights<br><li>Floors: Changes the floor height<br><li>Ceilings: Changes the ceiling height
Height up 1 | `Shift`+`>` | See above
Height down 8 | `<` | See above
Height down 1 | `Shift`+`<` | See above
Change texture(s) | `Ctrl`+`T` | Behaviour depends on the [[sector edit mode]]:<br><li>Normal: Opens the [[quick sector texture selector|Quick-Texture-Selector-(Sector)]]<br><li>Floors: Opens the [[texture browser]] for the floor texture<br><li>Ceilings: Opens the [[texture browser]] for the ceiling texture
Join sectors | `J` | 
Join sectors (keep lines) | `Shift`+`J` | 

## Things Mode
These shortcuts can only be used when in things edit mode

| Action  | Default Keys | Description |
|:--------|:------------:|:------------|
Change type | `Ctrl`+`T` | Opens the [[thing type browser]] for the currently selected thing(s)
Quick angle edit | `D` | Begins [[quick angle edit]] mode for the currently selected thing(s)

## General 3D Mode
| Action  | Default Keys | Description |
|:--------|:------------:|:------------|
Toggle fog | `F` | 
Toggle full brightness | `B` | 
Adjust brightness | `Shift`+`B` | 
Toggle camera gravity | `G` | 
Release mouse cursor | `Tab` | 
Clear selection | `C` | 
Toggle thing display | `T` | Cycles between 3 thing display modes:<br><li>All<br><li>Decorations Only<br><li>None
Cycle thing render style | `Shift`+`T` | Cycles between 3 thing render modes:<br><li>Sprite Only<br><li>Sprite + Ground Box<br><li>Sprite + Full Box
Toggle hilight | `H` | Cycles between 3 hilight render modes:<br><li>None<br><li>Outline<br><li>Full
Copy texture or thing type | `Ctrl`+`C`<br>`Mouse3` | Depends on the currently hilighted object:<br><li>Thing: Copies thing type<br><li>Wall or Flat: Copies texture
Paste texture or thing type | `Ctrl`+`V`<br>`Shift`+`Mouse3` | 
Toggle information overlay | `I` | 
Quick Texture | `Ctrl`+`T` | Begins [[quick texture selection|Quick-Texture-Selector-(3D-Mode)]] mode

## 3D Mode Camera
| Action  | Default Keys | Description |
|:--------|:------------:|:------------|
Camera forward | `W` | 
Camera backward | `S` | 
Camera strafe left | `A` | 
Camera strafe right | `D` | 
Camera move up | `Up` | 
Camera move down | `Down` | 
Camera turn left | `Left` | 
Camera turn right | `Right` | 

## 3D Mode Light Level
| Action  | Default Keys | Description |
|:--------|:------------:|:------------|
Sector light level up 16 | `'` | 
Sector light level up 1 | `Shift`+`'` | 
Sector light level down 16 | `;` | 
Sector light level down 1 | `Shift`+`;` | 
Toggle linked flat light levels | `Ctrl`+`L` | Only has an effect if the map format is [[UDMF]] with [[ZDoom extensions|ZDoom-UDMF-Extensions]] enabled. When flat light levels are unlinked, the above shortcuts will behave differently depending on what is hilighted:<br><li>Floor: Change floor light level<br><li>Ceiling: Change ceiling light level<br><li>Wall: Change sector light level