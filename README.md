# Xclude

Free, private help to quit porn on Windows. Xclude spots explicit images and text on your screen and closes them in under three seconds. It runs offline, with no account.

**Website and download:** https://cdjohnel.github.io/xclude/

This repository holds the website (`index.html`, `privacy.html`) and publishes the installer as a GitHub Release.

## Publishing a new version

Push a branch named `upload/<version>` containing `installer-parts/` (the installer split into parts under 100 MB, plus `NAME` and `SHA256` files). The *Publish installer* workflow joins the parts, checks the SHA-256, creates the Release with the checksum in its notes, and deletes the branch. The website picks up the newest release automatically.

## Download count

GitHub counts every installer download. The site doesn't show the number, but you can check it any time at
https://api.github.com/repos/cdJohnEl/xclude/releases (look for `download_count` on each `.exe`).

## Contact

Chimdike John, easykelchimdikejohn@gmail.com
