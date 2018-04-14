OpenDUNE loads the original Dune II for MS-DOS files.

There are libraries that can write them as well : https://github.com/libeastwood/libeastwood

# PAK files
All Dune II files are enclosed into PAK files, such as DUNE.PAK, INTRO.PAK etc.
Theses are archives containing the data files. You can build a tool to extract PAK files by going to the _tools/_ directory and using _make_.

# Sounds & Musics
Digitized sounds are stored using the Creative Voice format designed for the Sound Blaster. They are using 8bit unsigned uncompressed PCM samples.

Musics are using mainly XMI (extended midi) format, for PC Speaker, Tandy 3 voices, General Midi or Roland MT-32 : Respectively with .PCS .TAN .C55 .XMI file extension.

For Adlib, ADL format is used.

# Graphics
Various formats are used : 
* SHP for sprites
* WSA for animations 
* CPS for pictures
* .PAL for VGA palettes (256 colors with 6bits for each R, G, B component)
* DUNE.ICN file for tiles

A few tools to convert theses formats are available in [tools](/OpenDUNE/OpenDUNE/tree/master/tools)

# Scenarios
Scenarios are stored as text .INI files

# Others
* .EMC (IFF Data) : game "scripts"
* .FNT Font data