SLADE 3 supports the following data formats:

### Archives
Note that embedded archives are supported, with no hard limit on nesting recursion.
* [WAD](http://www.doomwiki.org/wiki/WAD)
* [PK3](http://www.doomwiki.org/wiki/PK3) -- because of wxWidgets' limitations, only a subset of the ZIP standard is supported at the moment
* [PAK](http://en.wikipedia.org/wiki/PAK) and WAD2 formats from [Quake](http://www.doomwiki.org/wiki/Quake), as well as BSP format (only for embedded textures)
* [Anachronox](http://en.wikipedia.org/wiki/Anachronox) DAT files
* [Dark Forces](http://en.wikipedia.org/wiki/Dark%20Forces) GOB and LFD files
* [Build](http://en.wikipedia.org/wiki/Build_engine) GRP files
* [Blood](http://en.wikipedia.org/wiki/Blood_(video_game)) RFF files (read only)
* [Shadowcaster](http://www.doomwiki.org/wiki/Shadowcaster) DAT files/CyClones HD/CD files
* Shadowcaster LIB files
* [Amulets & Armor](http://www.doomwiki.org/wiki/Amulets%20&%20Armor) RES files (read only, MDAT.RES not supported as it is not in the same format)
* [Descent](https://en.wikipedia.org/wiki/Descent_%28video_game%29) HOG files
* [Terminal Velocity](https://en.wikipedia.org/wiki/Terminal_Velocity_%28video_game%29), [Fury3](https://en.wikipedia.org/wiki/Fury3), & [Hellbender](https://en.wikipedia.org/wiki/Hellbender_%28video_game%29) POD files

### Maps
* Doom format
* Hexen format
* Doom 64 format
* [UDMF](http://www.doomwiki.org/wiki/UDMF)

### Graphics
If a format is specified to have full support, it means that it is possible to convert a picture into this format. Other formats are merely displayed.
* Doom [picture format](http://www.doomwiki.org/wiki/picture%20format), including tall patches. (Full support)
* Doom [flat](http://www.doomwiki.org/wiki/flat) and other raw data pictures of known dimension. (Full support)
* All Doom [alpha](http://www.doomwiki.org/wiki/alpha) and [press release beta](http://www.doomwiki.org/wiki/press%20release%20beta) image formats: gnums, sneas, raw data and header, alpha and beta patches.
* [PNG](http://www.doomwiki.org/wiki/PNG), including grAb and alPh chunks. (Full support)
* [GIF](http://en.wikipedia.org/wiki/GIF).
* [JPEG](http://en.wikipedia.org/wiki/JPEG).
* [BMP](http://en.wikipedia.org/wiki/BMP).
* [TGA](http://en.wikipedia.org/wiki/Truevision_TGA).
* [PCX](http://en.wikipedia.org/wiki/PCX).
* [TIFF](http://en.wikipedia.org/wiki/TIFF).
* [Shadowcaster](http://www.doomwiki.org/wiki/Shadowcaster)/CyClones flats, textures, HUD graphics and sprites.
* [Amulets & Armor](http://www.doomwiki.org/wiki/Amulets%20&%20Armor) [MipImage](http://www.doomwiki.org/wiki/MipImage) textures and UI graphics.
* [Quake](http://www.doomwiki.org/wiki/Quake) HUD pictures (also used by [Doom Legacy](http://www.doomwiki.org/wiki/Doom%20Legacy)), textures and sprites.
* Quake II "wal" textures.
* Heretic II mipmapped images (.m8)
* Half-Life textures.
* Build engine art tiles (.art)
* [Wolfenstein 3D](http://www.doomwiki.org/wiki/Wolfenstein%203D) textures, graphics and sprites.
* [Rise of the Triad](http://www.doomwiki.org/wiki/Rise%20of%20the%20Triad) textures, graphics and sprites (except translucent textures).
* [IMGZ](http://zdoom.org/wiki/IMGZ).
* [Planar](http://zdoom.org/wiki/Planar) graphics (used by [Hexen](http://www.doomwiki.org/wiki/Hexen) for its startup screen, full support).

### Fonts
Fonts are at the moment treated as graphics composited from all their characters.
* Doom alpha HUFONT
* [ZDoom](http://www.doomwiki.org/wiki/ZDoom) [FON1](http://zdoom.org/wiki/FON1) and [FON2](http://zdoom.org/wiki/FON2) fonts.
* [BMF](http://zdoom.org/wiki/BMF).
* [Hardware fonts](http://zdoom.org/wiki/Hardware_font).
* [Wolfenstein 3D](http://www.doomwiki.org/wiki/Wolfenstein%203D) fonts.
* Dark Forces fonts.

### Textures
A Doom texture is composited from several patches which are typically in the standard picture format.
* [TEXTUREx](http://www.doomwiki.org/wiki/TEXTURE1%20and%20TEXTURE2) lumps, including the [alpha](http://www.doomwiki.org/wiki/alpha) and [Strife](http://www.doomwiki.org/wiki/Strife) variants.
* ZDoom [TEXTURES](http://zdoom.org/wiki/TEXTURES) definition lumps.

### Audio
* [MIDI](http://en.wikipedia.org/wiki/MIDI) and variants: [MUS](http://www.doomwiki.org/wiki/MUS), [HMI](http://www.vgmpf.com/Wiki/index.php?title=HMI), [HMP](http://www.vgmpf.com/Wiki/index.php?title=HMP), [XMI](http://www.vgmpf.com/Wiki/index.php?title=XMI)
* [IT](http://www.vgmpf.com/Wiki/index.php?title=IT)
* [XM](http://www.vgmpf.com/Wiki/index.php?title=XM)
* [S3M](http://www.vgmpf.com/Wiki/index.php?title=S3M)
* [MOD](http://www.vgmpf.com/Wiki/index.php?title=MOD)
* DMX PCM ([Doom's native sound format](http://www.doomwiki.org/wiki/sound))
* DMX [PC speaker sound effects](http://www.doomwiki.org/wiki/PC%20speaker%20sound%20effects)
* [WAV](http://www.vgmpf.com/Wiki/index.php?title=WAV)
* [OGG](http://www.vgmpf.com/Wiki/index.php?title=OGG) (Ogg Vorbis)
* [FLAC](http://www.vgmpf.com/Wiki/index.php?title=FLAC)
* [VOC](http://www.vgmpf.com/Wiki/index.php?title=VOC) (Creative Voice File) format 0 and 4
* [Blood](http://en.wikipedia.org/wiki/Blood_(video_game)) sound effects (.sfx + .raw)
* [SNES SPC](http://www.vgmpf.com/Wiki/index.php?title=SPC) (no playback)

### Models
At the moment, model support is limited to identifying the formats.

#### Mesh models
* DMD
* MD2
* MD3

#### Voxel models
* VOX
* KVX