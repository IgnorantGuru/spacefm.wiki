###Official Packages
Official packages for [spacefm](http://packages.debian.org/search?keywords=spacefm&searchon=names&suite=all&section=all) and [udevil](https://packages.debian.org/search?keywords=udevil&searchon=names&suite=all&section=all) are available in Debian's stable, testing and unstable repositories.  Use your package manager to install them.  For example:

    apt-get install spacefm udevil

### Rolling Release Packages
[Mateusz Łukasik's Unstable PPA](https://code.launchpad.net/~mati75/+archive/ubuntu/spacefm-unstable) provides daily builds of SpaceFM's 'next' branch, which is the rolling release version.  (Mateusz Łukasik is the official Debian packager for SpaceFM and udevil.)

### Net Installer
SpaceFM's [net installer](http://ignorantguru.github.io/spacefm/#installer) may be used to automatically download, build and install any version or branch of SpaceFM.  You just need to install the listed build dependencies.  The net installer can upgrade any already installed version of SpaceFM.  To revert to the official Debian package, just reinstall it.

###Build A Binary Package
Easily build your own binary deb package from source using the instructions in [README-DEBIAN](https://raw.githubusercontent.com/IgnorantGuru/spacefm/next/distros/debian/README-DEBIAN).

###Ubuntu
[Mateusz Łukasik's Ubuntu PPA](https://launchpad.net/~mati75/+archive/spacefm) provides stable packages.  (Mateusz Łukasik is the official Debian packager for SpaceFM and udevil.)  Packages in this PPA also correct Unity issues.

<i>(OLD) From [Issue #49](https://github.com/IgnorantGuru/spacefm/issues/49):</i>

If you want to have the menus in view from the 'dash' launcher in Unity you need to do the following:

    cp /usr/share/applications/spacefm.desktop ~/.local/share/applications/
    gedit ~/.local/share/applications/spacefm.desktop

Then edit the Exec= line in that file to:

<pre><b>Exec=env UBUNTU_MENUPROXY= spacefm</b></pre>

Note some other [Unity issues](https://github.com/IgnorantGuru/spacefm/issues/search?q=unity), most with workarounds or they're fixed in the PPA above.

###Lubuntu
[Mateusz Łukasik's PPA](https://launchpad.net/~mati75/+archive/lubuntu) provides Lubuntu SpaceFM packages.

###For Debian Squeeze
If you have [trouble installing libgtk2.0-dev](https://sourceforge.net/p/spacefm/discussion/general/thread/a87420e9/?limit=50), you may need ([from Crunchbang forum](http://crunchbang.org/forums/viewtopic.php?pid=197523#p197523)):

    sudo apt-get install -t squeeze-backports libgtk2.0-dev
(<i>does this fix only apply when using Crunchbang backports?</i>)

