If all images are downloaded successfully, but it stuck on generating Zip file, or it downloaded but says "No File", that would probably means your browser don't have enough free Blob Storage space or RAM.


## Possible Solution

### Chrome

On Google Chrome, you may often see _No File_ when you saved the Zip file. It's caused by **don't have free space of Blob Storage**. For technical reason, I mentioned it on [README.md](https://github.com/ccloli/E-Hentai-Downloader#file-size-limit).

![Screenshot of `No File`, sorry I can't find an English screenshot](https://cloud.githubusercontent.com/assets/8115912/13782650/ee4b34b2-eb02-11e5-8578-27cef96d6611.png)<br>(Screenshot of `No File`, sorry I can't find an English screenshot)

To solve the problem, just click the button **Not download? Click here to download** until you get the file. Google Chrome will automatic manage the Blob Storage and memory usage, so just try again. If it still doesn't work, try **enabling File System** to handle the larger file or using `Pages Range`.

### Firefox

On Mozilla Firefox, you may usually curious about why it stuck on _generating Zip file_. On < [1.19.2](https://github.com/ccloli/E-Hentai-Downloader/commit/5c84981f24f6b9be95752c1032122e806da02cb8), you can see a message on Console, says "_Bug : can't construct the Blob_". It's thrown by JSZip so that we don't know how it happens, in fact, it's caused by **don't have free space of RAM**. For technical reason, see our discussion on issue [#18](https://github.com/ccloli/E-Hentai-Downloader/issues/18).

From 1.19.2, EHD handles the Blob constructor to detect if it generates successfully. If it failed, you can see a dialog like this:

![Dialog screenshot](https://cloud.githubusercontent.com/assets/8115912/13750418/55cd8c98-ea40-11e5-9ce3-d184cf5ee2b2.png)

To solve the problem, please follow this steps:

1. Close some programs and some tabs except current tab to free your memory space.
2. Open a new tab on Firefox, and go to `about:memory`.
3. Click the button **GC** on **Free memory** to force request garbage collection.
4. Switch to previous tab, and click **Yes** on dialog to try again.


## Tips

1. **DON'T** download some archives at the same time.
2. For large archive, try using _Pages Range_ to download it into some parts, or use File System to handle them (only Chrome and should be enabled by yourself from Setting).
3. Try _Torrent Download_, it's advised by official, and you can get stable and free-control experiment, or even extra content.
4. Try other tools, this script has so many limitation, and there are many ways to help you download them, like [the forked node-webkit version](https://github.com/8qwe24657913/E-Hentai-Downloader-NW.js) of this project (I'm not the manager).