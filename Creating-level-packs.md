Needed tools
==================

* Tank Map Editor (available [here][1])
* 7z archiver (supporting LZMA or LZMA2 compression method, e.g. [7-zip][2])
[1]: https://github.com/KapiX/TankMapEditor
[2]: http://7-zip.org/download.html

Steps
==================

1. Create few levels.
2. Name them in the following manner: `1.tlv` for first level, `2.tlv` for second level, etc.
3. Put them in 7z archive.
4. Change the archive's extension to `tlp`.
5. Put the archive in `tank_path/levels` directory - its name will determine the name of level pack in the game
6. Run the game and enjoy!

In the future...
=================

* Map Editor: Run/Test button to quickly test your levels
* Game: Support for command-line parameters to run maps without going through time-wasting menus
* Tool for packaging (maybe built into map editor)
* Support for metadata (Creator(s), etc.)