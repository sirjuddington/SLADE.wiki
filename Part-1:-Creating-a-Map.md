This is the first of a series of tutorials written to introduce the basics of the SLADE (3.1.0+) map editor. Starting off with the most basic of the basics: creating a new, empty map.

## Selecting a Base Resource

First up, we need to select a **Base Resource** to use for the map we are about to create. As we will be creating a map for Doom 2, we will want to select **doom2.wad** as the base resource, either by selecting it from the dropdown, or adding doom2.wad to the list if it is not there already (see [Base Resource](https://github.com/sirjuddington/SLADE/wiki/Base-Resource) for more info).

<p align="center"><img src=http://i.imgur.com/6SRhNEh.png width="800"></p>

## Creating an Archive

Now we will need to create an archive (wad) to contain the map. It is possible to create a map without performing this step first (via File &rarr; New Map), but for the purposes of this tutorial we will be doing it this way, to show how to create new maps in existing archives. As we have not opened anything yet, the start page should be showing. Click on the **Create Wad Archive** link, and a new tab will open for the new, unsaved wad archive. If the start page isn't showing or you have it disabled, you can create an archive by clicking <img src=https://github.com/sirjuddington/SLADE/wiki/Images/Icons/t_newarchive.png class="inline" /> on the toolbar.

<p align="center">
<img src="http://i.imgur.com/wwfUaOu.png" width="800">

<img src="http://i.imgur.com/gg7kbwH.png" width="800">
</p>

## Creating the Map

Next up we have to create a new map in the archive. To do this, either select **Archive &rarr; Map Editor** in the menu, or click the <img src=https://github.com/sirjuddington/SLADE/wiki/Images/Icons/t_mapeditor.png class="inline" /> icon on the toolbar.

<p align="center">
<img src="http://i.imgur.com/DLb2Xyo.png" width="800">
</p>

This will bring up the map editor launcher dialog. We have to select a few things first:

<p align="center">
<img src="http://i.imgur.com/SdYbryh.png" width="800">
</p>

#### Game selection

The **Game** dropdown is a list of supported games for the map editor. For this tutorial we want to select **Doom 2**.

#### Port selection

The **Port** dropdown is a list of supported source ports for the map editor. Each port may not support every game in the games list (eg. Boom does not support Hexen). Additionally, depending on the game+port combination, certain map formats may not be supported (eg. Boom+Doom 2 only supports doom format maps). For this tutorial, select the port **None**. 'None' means the 'vanilla' executable for the selected game, with no special port-related features.

#### Map Name and Format

Next up, click on the **New Map** button. This will bring up a dialog to select the map name and format.

<p align="center">
<img src="http://i.imgur.com/B1YUcgA.png">
</p>

As we have selected 'Doom 2' and 'None' for the game and port, the map name will show as a dropdown and the only selectable map format will be **Doom**. Have **MAP01** selected as the map name and click OK.

> If an advanced port is selected that allows non-standard map names, the map name dropdown will also allow you to enter any text for the map name.

## Opening the Map

<p align="center">
<img src="http://i.imgur.com/P5avvPO.png" width="800">
</p>

Now we have created the empty map in the archive, it should show up in the list as '(D) MAP01', with a <img src=https://github.com/sirjuddington/SLADE/wiki/Images/Icons/i_tick.png class="inline" /> icon to the left. The '(D)' before the map name is the map format, where in this case D means doom format. The tick icon indicates that the map format is supported by the currently selected game and port above. Now either click **OK** or double-click the **MAP01** item in the list, which will open up the map editor window with the newly created, empty MAP01.

> For a more detailed overview of the map editor launcher dialog and its features, see [Map Editor Launcher](https://github.com/sirjuddington/SLADE/wiki/Map-Editor-Launcher)

<p align="center">
<img src="http://i.imgur.com/xrmmJj3.png" width="800">
</p>

Now that we have created an empty map, we can start building it. [Click here](https://github.com/sirjuddington/SLADE/wiki/Part-2%3A-Basic-Building) to continue with the next part of this tutorial series on the basics map building in SLADE.