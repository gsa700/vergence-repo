# Vergence package repository

Signed xbps packages of [Vergence](https://github.com/gsa700/vergence) for
Void Linux (x86_64, glibc): the desktop (`vergence`) and the WebKit build its
browser uses (`wpewebkit`). Only Vergence's own packages are here; everything
else comes from Void's repositories.

## Use it

As root, on a system brought up to date first (a fresh install from an
older image carries old packages; run `xbps-install -Su` again if xbps
updates itself):

    xbps-install -Su
    echo 'repository=https://gsa700.github.io/vergence-repo/current' > /etc/xbps.d/20-vergence.conf
    xbps-install -S vergence

The first time, xbps shows the repository's key and asks to import it. The
packages are signed by "Vergence"; accept the key only if its fingerprint is

    20:9f:56:80:a5:63:e3:f1:dd:71:07:76:fb:a9:f2:02

Then, once, as root: `vergence-setup`. It lists everything it enables (all of
it needed) and asks once; the login screen starts when it is done.

Updates come with the rest of the system: `xbps-install -Su`.

These are test builds while Vergence heads toward its first public release.
