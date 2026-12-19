# Blinkward website

The landing page for Blinkward (the Windows app built from `cdJohnEl/nsfw-ban`), served by GitHub Pages.

* `index.html` is the whole site. The Download buttons point at the newest `.exe` on this repo's Releases, and the page shows the live download total.
* To publish a new version: create a Release here and attach the installer `.exe`. The site picks it up automatically.

## How many downloads?

Every installer download is counted by GitHub. Check the total any time:

```
https://api.github.com/repos/cdJohnEl/blinkward/releases
```

Each `.exe` asset there has a `download_count`. The landing page adds them up and shows the total under the Download button.
