User-Contributed Plugins 
------------------------

The following is a list of plugins contributed by users of spacefm.

[Plugin Installation Instructions](http://ignorantguru.github.com/spacefm/spacefm-manual-en.html#plugins-install)

**IMPORTANT**:  Due to a problem in SpaceFM versions 0.7.2 and prior, copying an installed plugin to another menu may not copy all required plugin files.  To avoid this problem, run the following command (this only needs to be done one time, and only if using SpaceFM version <= 0.7.2):

    mkdir -p ~/.config/spacefm/scripts

**USE AT YOUR OWN RISK!** It is your responsibility to evaluate the safety and applicability to your purposes of all plugins here. To preview the contents of a plugin, extract the tar.gz file and open each file it contains in a text editor. Or, install or copy the plugin in SpaceFM and use Design Mode to see the command or script the plugin uses before running it.

***Please contribute!*** If you've created a custom command in SpaceFM that you think others might find useful, you can export the command as a plugin, host the file somewhere (google [free file hosting](http://www.google.com/#&q=free+file+hosting)), and add a link to it below. Click Edit above to edit this page (just signup with github to edit this wiki).  Please copy/paste the Example Plugin entry below, then edit the copy to contain your plugin's details. Also, please give your plugin a descriptive name. Thanks for contributing!

-------------------

Example Plugin Name 
-------------------
This is an example description of a plugin. Please copy this example entry, then edit this text to contain a short overview of the plugin's function - let us know exactly what it does, what purpose it's intended for, and how to contact the author (recommended). If you need more than a few lines, please include a link to a web page for this plugin, or you can add a page to this wiki for your plugin and link to it here.

**Requirements:** List any dependencies or other requirements of your plugin here

**Download:** Provide a download link for your plugin file here. Please give the plugin file a unique filename which contains your nickname.

trile7's Trash Plugin 
------------
This plugin has 4 parts: [Trash](http://code.google.com/p/bashscripts/source/browse/trunk/spacefm-plugin/trash/trash), [Trash restore](http://code.google.com/p/bashscripts/source/browse/trunk/spacefm-plugin/trash/trash-restore), [Trash empty](http://code.google.com/p/bashscripts/source/browse/trunk/spacefm-plugin/trash/trash-empty), and [Open Trashcan](http://code.google.com/p/bashscripts/source/browse/trunk/spacefm-plugin/trash/trash-open).

Trash plugin moves selected file to $HOME/.local/share/Trash/files folder and a file with the same filename plus the extension .trashinfo containing the filepath and deletion date is created in the $HOME/.local/share/Trash/info folder. When this plugin is run for the first time, it creates a trash preference file in spacefm plugin-data directory. This file specifies the maximum file size that can be moved to trash can. By default, max file size is 1000000000 (1GB). To find the path of the trash preference file, in spacefm with nothing selected, run this plugin.  

Trash-restore plugin restores file to its original location.  

Trash-empty plugin removes all files in the trashcan.

Open-Trashcan plugin opens $HOME/.local/share/Trash/files folder.

Recommendation:

* Trash plugin context should be configured to be visible everywhere except $HOME/.local/share/Trash. 
* Trash-restore plugin context should be configured to be visible only in $HOME/.local/share/Trash/files
* Trash-empty plugin context should be configured to be visible in $HOME/.local/share/Trash.
* Assign Trash to "Del" keyboard shortcut and Delete (permanently) to "Shift+Del" or "F8" keyboard shortcut

Update 2012/03/19: Move plugins to submenu, so only one file needs to be downloaded and installed

Update 2012/03/21: Add Open-Trashcan plugin

**Requirements:** None.

**Download:** [tarball](http://code.google.com/p/bashscripts/downloads/list) or [Trash](http://code.google.com/p/bashscripts/source/browse/trunk/spacefm-plugin/trash/trash), [Trash restore](http://code.google.com/p/bashscripts/source/browse/trunk/spacefm-plugin/trash/trash-restore), [Trash empty](http://code.google.com/p/bashscripts/source/browse/trunk/spacefm-plugin/trash/trash-empty), and [Open Trashcan](http://code.google.com/p/bashscripts/source/browse/trunk/spacefm-plugin/trash/trash-open) 

Please send feedback to trile7 at gmail dot com. Thanks.

trile7's Share via HTTP Server Plugin 
-------------------------------------
This plugin allows user to quickly share files/folders via http server. When the script is run for the first time, it creates a file call "sharerc" and a folder called "sharefolder" in spacefm plugin-data directory. The "sharerc" file contains port number that http server will be listening on, the prefer http server program, and the location of upload folder if support by the program. By default, it uses port 8000 but you can change it to whatever you want. When an item is share, the script creates a symbolic link to the item in the "sharefolder". Share items accumulate; so if you want to remove a share item, you must remove it from the "sharefolder". When a folder is shared, all subfolders are also shared.

**Requirements:** [quickserve](http://xyne.archlinux.ca/projects/quickserve/|quickserve), python3, python2, or [webfs](http://linux.bytesex.org/misc/webfs.html)

Update 2012/30/23: add open sharefolder command

**Download:** [tarball](http://code.google.com/p/bashscripts/downloads/list) or [share](http://code.google.com/p/bashscripts/source/browse/trunk/spacefm-plugin/share-via-http-server/share-via-http-server), [open share](http://code.google.com/p/bashscripts/source/browse/trunk/spacefm-plugin/share-via-http-server/open-sharefolder)

Please send feedback to trile7 at gmail dot com. Thanks.

Cdemu Plugin
------------
Mounts images with cdemu via right-click submenu. Checks for free cdemu-devices, so we can have multiple images mounted. "Umount ..." unmounts the image file(s) **and** unloads the cdemu-device(s). I have made "system" the default D-BUS type, you can change it via the submenu too.

**Requirements:** cdemu, awk, sed, Xdialog/zenity

**Download:** [sourceforge tarball](https://sourceforge.net/projects/spacefm-cdemu) or [raw scripts on github] (https://github.com/hasufell/spacefm-cdemu-plugin)

**Installation:** Extract the tarball and use the file **cdemu.spacefm-plugin.tar.gz** as a regular plugin-file. Alternatively just use the code-snippet from github.

trile7's Open with Plugin 
-------------------------------------
This plugin allows user to open file(s) with any command in the user's $PATH via dmenu

**Requirements:** [dmenu](http://tools.suckless.org/dmenu)

**Download:** [tarball](http://code.google.com/p/bashscripts/downloads/list) or [script](http://code.google.com/p/bashscripts/source/browse/trunk/spacefm-plugin/open-with/open-with)

Please send feedback to trile7 at gmail dot com. Thanks.