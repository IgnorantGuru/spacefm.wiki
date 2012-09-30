User-Contributed Plugins 
------------------------

The following is a list of plugins contributed by users of spacefm.

[Read Plugin Installation Instructions](http://ignorantguru.github.com/spacefm/spacefm-manual-en.html#plugins-install)

**USE AT YOUR OWN RISK!** It is your responsibility to evaluate the safety and applicability to your purposes of all plugins here. To preview the contents of a plugin, extract the tar.gz file and open each file it contains in a text editor. Or, install or copy the plugin in SpaceFM and use Design Mode to see the command or script the plugin uses before running it.

***Please contribute!*** If you've created a custom command in SpaceFM that you think others might find useful, you can export the command as a plugin, host the file somewhere (google [free file hosting](http://www.google.com/#&q=free+file+hosting)), and add a link to it below. Click Edit above to edit this page (just signup with github to edit this wiki).  Please copy/paste the Example Plugin entry below, then edit the copy to contain your plugin's details. Also, please give your plugin a descriptive name. Thanks for contributing!

-------------------

Example Plugin Name 
-------------------
This is an example description of a plugin. Please copy this example entry, then edit this text to contain a short overview of the plugin's function - let us know exactly what it does, what purpose it's intended for, and how to contact the author (recommended). If you need more than a few lines, please include a link to a web page for this plugin, or you can add a page to this wiki for your plugin and link to it here.

**Requirements:** List any dependencies or other requirements of your plugin here

**Download:** Provide a download link for your plugin file here. Please give the plugin file a unique filename which contains your nickname.

trile7's Mount Tools Plugin 
-------------------------------------
**Feature:**

  - Automount usb drive or sd card via udev rules
  - Mount image file (i.e. iso, img, etc.)
  - Browse and mount Samba/Windows share
  - Mount SSH
  - Mount FTP
  - Mount devices on computer (i.e. optical disc, unmounted partition/drive, etc.)
  - Save network mounts in history for quick access

**Dependencies**
  Required: mnttools
  Optional: yad - display trayicon
  Optional: lsof - list open files
  Optional: smbclient - browse and mount Samba/Windows network
  Optional: sshfs - mount SSH
  Optional: curlftpfs - mount FTP

**Download:** [tarball](http://code.google.com/p/bashscripts/downloads/list) or Scripts: [mnttools](http://code.google.com/p/bashscripts/source/browse/trunk/mnttools)

Please send feedback to trile7 at gmail dot com. Thanks.

trile7's Advance Find Plugin 
-------------------------------------
**Feature:**

  - Find files and folders recursively by name, by size, or by last modified time.
  - Find empty files and folders recursively
  - Find string pattern in file content recursively
  - Copy, move, or delete found items
  - Change matching pattern to something else
  - Delete line matching pattern
  - Custom action on found items

**Requirements:** coreutils, sed

**Download:** [tarball](http://code.google.com/p/bashscripts/downloads/list) or Scripts: [findtools](http://code.google.com/p/bashscripts/source/browse/trunk/findtools)

Please send feedback to trile7 at gmail dot com. Thanks.

trile7's Batch Rename Plugin 
-------------------------------------
**Feature:**

  - Rename multiple files and folders at once
  - Change space to underscore and vice versa
  - Change name to all uppercase or all lower case or uppercase just the first word
  - Find and replace pattern in name
  - Insert counter or character at specific position
  - Remove number of characters at specific position
  - Preview before commit change

**Requirements:** coreutils

**Download:** [tarball](http://code.google.com/p/bashscripts/downloads/list) or Scripts: [rename](http://code.google.com/p/bashscripts/source/browse/trunk/rntools/rntools)

Please send feedback to trile7 at gmail dot com. Thanks.

Cdemu Plugin (v0.0.4 - 08 Jun 2012)
------------
Mounts images with cdemu via right-click submenu. Checks for free cdemu-devices, so we can have multiple images mounted. "Umount ..." unmounts the image file(s) **and** unloads the cdemu-device(s). I have made "system" the default D-BUS type, you can change it via the submenu too.

Post issues [here](https://github.com/hasufell/spacefm-plugins/issues).

**Requirements:** cdemu

**Download:** [tarball](https://github.com/downloads/hasufell/spacefm-plugins/cdemu.spacefm-plugin-0.0.4.tar.gz) or [source] (https://github.com/hasufell/spacefm-plugins/tree/master/cdemu)

Dropbox Plugin (v0.0.9 - 12 Jun 2012)
------------
Several dropbox options like "puburl to clipboard" or start and stop the daemon. This uses [a python script](http://linux.dropbox.com/packages/dropbox.py) that provides a cli interface to the dropbox daemon. Gentoo and Archlinux already include it.
Check the README.

Post issues [here](https://github.com/hasufell/spacefm-plugins/issues).

**Requirements:** dropbox (daemon), dropbox-cli (optional, will be fetched otherwise)

**Download:** [tarball](https://github.com/downloads/hasufell/spacefm-plugins/Drobox.spacefm-plugin-0.0.9.tar.gz)

ClamAV Scan
-----------
Scan the selected files/folders with ClamAV, the open source (GPL) antivirus engine.

**Requirements:** clamav

**Download:** [tarball](http://www.dpb.org.uk/spacefm-plugins/ClamAV-Scan.spacefm-plugin.tar.xz)

Feedback/suggestions to fabertawe, please see the README for contact details and further info.

Corbeille-SpaceFM
-----------------
Corbeille-SpaceFM is a trash plugin compliant with the [FreeDesktop.org Trash specification](http://standards.freedesktop.org/trash-spec/trashspec-latest.html). Coded with speed in mind. It has multi-core support and can manage hundreds or thousands of files without suffering significant delays. It's shipped with 9 commands listed in a submenu named *Trash*: *Move to Trash*, *Restore*, *Delete Permanently*, *Go to Trash*, *Display Properties*, *Empty Trash*, *Limit the Size of the Trash*, *Delete Old Files* and *Delete Big Files*. For more details or to contact the author, see the documentation link below.

**Requirements:** `coreutils` (it should already be installed for most people)

**Download:** [see the Corbeille-SpaceFM documentation online](http://www.jpfleury.net/en/software/corbeille-spacefm.php)

GPG Tools
---------
Encrypt/decrypt the selected files/folders with gpg.

**Requirements:** an already existing gpg/gpg2 environment with a default key.

**Download:** [tarball](http://www.dpb.org.uk/spacefm-plugins/GPG-Tools.spacefm-plugin.tar.xz)

Feedback/suggestions to fabertawe, please see the README for contact details and further info.

trile7's Image Tools Plugin 
-------------------------------------
**Feature:**

- Convert images to PDF
- Resize images
- Convert images format
- Image information
- Image slideshow
- Set wallpaper
- Rotate image

**Requirements:** Imagemagick

**Download:** [tarball](http://code.google.com/p/bashscripts/downloads/list) or Scripts: [imgtools](http://code.google.com/p/bashscripts/source/browse/trunk/imgtools/imgtools)

Please send feedback to trile7 at gmail dot com. Thanks.

trile7's Open with Plugin 
-------------------------------------
**Feature:**

- Open selected item with any command in user's $PATH
- Command launcher if nothing is selected

**Requirements:** [dmenu](http://tools.suckless.org/dmenu)

**Download:** [tarball](http://code.google.com/p/bashscripts/downloads/list) or Script: [Open with](http://code.google.com/p/bashscripts/source/browse/trunk/spacefm-plugin/open-with/open-with)

Please send feedback to trile7 at gmail dot com. Thanks.

trile7's PDF Tools Plugin 
-------------------------------------
**Feature:**

- Merge multiple PDF files to one
- Split PDF file to individual pages
- Extract page or range of pages from a PDF file
- Convert PDF to JPG
- Convert PDF to text

**Requirements:** ghostscript

**Download:** [tarball](http://code.google.com/p/bashscripts/downloads/list) or Script: [pdf merge](http://code.google.com/p/bashscripts/source/browse/trunk/spacefm-plugin/pdf-tools/pdf-merge), [pdf split](http://code.google.com/p/bashscripts/source/browse/trunk/spacefm-plugin/pdf-tools/pdf-split), [pdf extract](http://code.google.com/p/bashscripts/source/browse/trunk/spacefm-plugin/pdf-tools/pdf-extract), [pdf to jpg](http://code.google.com/p/bashscripts/source/browse/trunk/spacefm-plugin/pdf-tools/pdf-jpg), and [pdf to text](http://code.google.com/p/bashscripts/source/browse/trunk/spacefm-plugin/pdf-tools/pdf-text)

Please send feedback to trile7 at gmail dot com. Thanks.

Rename
------
A renaming plugin for files/folders with three options - to add a count or to add or remove extensions.

**Requirements:** sed. Runs in a terminal and prompts for input.

**Download:** [tarball](http://www.dpb.org.uk/spacefm-plugins/Rename-1.10.spacefm-plugin.tar.xz)

Feedback/suggestions to fabertawe, please see the README for contact details and further info.

**Update:** v.1.10 03-Apr-12 - major overhaul, new features, user configurable options, better error handling.

Send via Bluetooth
------------------
Sends the selected files via bluetooth to the target device.

**Requirements:** blueman-sendto (part of blueman package)

**Download:** [tarball](http://www.dpb.org.uk/spacefm-plugins/Send-via-Bluetooth.spacefm-plugin.tar.xz)

Feedback/suggestions to fabertawe, please see the README for contact details and further info.

trile7's Share via HTTP Server Plugin 
-------------------------------------
**Feature:**

- Quickly share an item via a simple HTTP server.
- If quickserve is used, file can be uploaded to server.

**Requirements:** [quickserve](http://xyne.archlinux.ca/projects/quickserve), python3, python2, or [webfs](http://linux.bytesex.org/misc/webfs.html)

**Download:** [tarball](http://code.google.com/p/bashscripts/downloads/list) or Scripts: [Share](http://code.google.com/p/bashscripts/source/browse/trunk/spacefm-plugin/share-via-http-server/share-via-http-server), [Share open](http://code.google.com/p/bashscripts/source/browse/trunk/spacefm-plugin/share-via-http-server/open-sharefolder)

Please send feedback to trile7 at gmail dot com. Thanks.

trile7's Trash Plugin 
------------
**Feature:**

- Move items to "trashcan"
- Restore items from "trashcan"
- Define maximum item size to move to "trashcan"
- Empty "trashcan"
- Support multiple partitions

Recommendation:

* Assign Trash to "Del" keyboard shortcut and Delete (permanently) to "Shift+Del" or "F8" keyboard shortcut

**Requirements:** coreutils

**Download:** [tarball](http://code.google.com/p/bashscripts/downloads/list) or Scripts: [trash](http://code.google.com/p/bashscripts/source/browse/trash/trash)

Please send feedback to trile7 at gmail dot com. Thanks.

Video Convert to
----------------
Convert to a number of handy formats such as MP4 for mobile phone, Xvid and DVD compliant MPG.

**Requirements:** mencoder, ffmpeg

**Download:** [tarball](http://www.dpb.org.uk/spacefm-plugins/Video-Convert-to.spacefm-plugin.tar.xz)

Feedback/suggestions to fabertawe, please see the README for contact details and further info.

Alv's Compare by content 
-------------------
This tool intended to be used as a launcher of an external utility for file comparison by content. Diving into directories is not supported at the time. You can include in comparison all selected files from all panels.

**Requirements:**
* File - shell utility 'file', most likely you already have it "out of the box" in your OS distribution.
* Meld - GUI application Meld, http://meldmerge.org/ (in fact it is not complex to replace it by any other utility). Often it is in official repositories for your system. Installation may be done via your system's package manager. For example do a command: `sudo apt-get install meld` or `yum install meld`
* BASH - plugin is a shell script, it depends on Bourne again shell syntax.

**Download:**
* Plugin - https://github.com/alvesev/spacefm-plugins/blob/master/Compare-by-content-2012-05-15.spacefm-plugin.tar.gz
Press "View raw" to start download. "View raw" is a Github feature for not a text files.
* File hashes - https://github.com/alvesev/spacefm-plugins/blob/master/checksum.md5

Feedback/suggestions may be sent via e-mail. The address please see the in file README available with plugin, or right click on menu item of installed plugin and choose help.

Alv's  Check sum 
-------------------
This is hash creator and checker for files. In fact this is a kind of launcher for external utilities. This one - MD5 calculator. You may duplicate (see SpaceFM manual and it's copy-paste ability for menu items) entries of this plugin menu, replace MD5 utilities with sha256, for example, and you'll get a tool for other hash types. It is in my plans to add more hash types but not now.

**Requirements:**
* md5deep - utility for calculations of new hashes. 'md5deep' may be not installed.
Installation may be done via your system's package manager. For example do a command:
`sudo apt-get install md5deep` or `yum install md5deep`
* md5sum - utility for checking of already created hashes. Usually it is already on board on your system.
* BASH - plugin is a shell script, it depends on Bourne again shell syntax.

**Download:**
* Plugin - https://github.com/alvesev/spacefm-plugins/blob/master/Check-sum-2012-05-15.spacefm-plugin.tar.gz
Press "View raw" to start download. "View raw" is a Github feature for not a text files.
* File hashes - https://github.com/alvesev/spacefm-plugins/blob/master/checksum.md5

Feedback/suggestions may be sent via e-mail. The address please see the in file README available with plugin, or right click on menu item of installed plugin and choose help.

Alv's Synchronize directories 
-----------------------
This tool intended to be used as a launcher of an external utility for comparison of directories by content and with diving into subdirectories. See file README included with plugin in archive, or after installation use plugin help feature of SpaceFM.

**Requirements:**
* Komparator4 - GUI application for synchronizing between directories. See http://komparator.sourceforge.net/ This utility is from KDE сharger, but it is fast on Atom processor and OpenBox Ubuntu desktop. This utility may be already in repositories of your system. Installation may be done via your system's package manager. For example do a command:
`sudo apt-get install komparator4`
or
`yum install komparator4`
This installation of Komparator4 may download several libraries and binaries as dependences.
* BASH - plugin is a shell script, it depends on Bourne again shell syntax.

**Download:**
* Plugin - https://github.com/alvesev/spacefm-plugins/blob/d28528584075c1e7a905c3483ff3027cb95645a2/Synchronize-directories-2012-05-16.spacefm-plugin.tar.gz
Press "View raw" to start download. "View raw" is a Github feature for not a text files.
* File hashes - https://github.com/alvesev/spacefm-plugins/blob/master/checksum.md5

Feedback/suggestions may be sent via e-mail. The address please see the in file README available with plugin, or right click on menu item of installed plugin and choose help.

Alv's Multi rename 
-----------------------
This tool intended to be used as a launcher of an external utility for complex renaming of files - search and replace, enumerate...

**Requirements:**
* Krename - a GUI tool for files multi rename.
* BASH - plugin is a shell script, it depends on Bourne again shell
        syntax.

**Download:**
* Plugin - https://github.com/alvesev/spacefm-plugins/blob/322baf00477b8066338b9aecebd965db67e0769c/Multi-rename-2012-05-20.spacefm-plugin.tar.gz
Press "View raw" to start download. "View raw" is a Github feature for not a text files.
* File hashes - https://github.com/alvesev/spacefm-plugins/blob/master/checksum.md5

Feedback/suggestions may be sent via e-mail. The address please see the in file README available with plugin, or right click on menu item of installed plugin and choose help.

Keith's Mount SMB/FTP Share GUI 
-------------------
This plugin uses the new spacefm dialog features to query a smb server for share points and mount them, or mounts an ftp share.
Usage is straight forward just install the plugin then click on it from the plugin menu enter an IP address and press 'Enter'  the drop down list will then be populated ( if selecting 'FTP' the droplist is ignored and greyed out ) after querying the server, select a share, enter a username and password if needed and click 'Mount', unmount from the FM as normal.
The plugin has been renamed to 'MountShare' so please uninstall the old 'MountSMB' if needed.
Last IP,username,share and password are stored ( password is in clear text ).
See the README for email for bugs etc.

**Requirements:**
* SpaceFM 0.8.0
* smbclient
* udevil 0.3.3

**Download:** 
* Plugin - http://keithhedger.hostingsiteforfree.com/zips/MountShare.spacefm-plugin.tar.gz

Keith's Template Plugin
-------------------
A simple plugin that will create a template in the current folder from a list of template files stored in $HOME/Templates.

Instructions For Use:

Simply click on 'Templates' from the plugin menu, select a template file and click 'OK', a file will then be created in the current directory and named for the name of the template file with a numerical suffix if needed, suffix's from the template are not shown but will be added.

Creating a Template:

Create a file in the folder $HOME/Templates (create this folder if you need to), set any permissions, data etc that you may need in the file and save it.
You may also create a file in the $HOME/Templates folder called ".extradata", ie this:

@EMAIL@="ZZZ@XXX.co.uk"

@MESSAGE@="This is a test"

@DATE@=$(date)

@USER@=$(whoami)

Then any instances of "@EMAIL@" (for instance) will be converted to "ZZZ@XXX.co.uk" (without the quotes), any instance of "@USER@" would be replaced with the results of the "whoami" command, the .extradata file can hold as many placeholders as you wish or none at all, if the file does not exist no replacements will happen.

A folder of example templates and an example .extradata file can be found here:
http://keithhedger.hostingsiteforfree.com/zips/Templates

See the README for email for bugs etc.

**Requirements:**
* SpaceFM 0.8.0

**Download:**
* Plugin - http://keithhedger.hostingsiteforfree.com/zips/Template.spacefm-plugin.tar.gz
* Templates - http://keithhedger.hostingsiteforfree.com/zips/Templates
