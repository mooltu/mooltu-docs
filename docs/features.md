# What can Mooltu do?

Mooltu is a Mac menu bar app for getting things ready to send. It takes and marks up screenshots, records the screen, makes PDFs, videos and photos smaller, edits PDF pages, keeps a clipboard history, keeps the Mac awake and opens Markdown files. It needs macOS 15 or later and is not released yet. This page lists each feature, how you use it and where it stops.

| Feature | In short |
|---|---|
| [Menu](#menu) | Search for a tool and run it |
| [Screenshot](#screenshot) | Area or window, with arrows, blur and numbered steps |
| [Screenshot to clipboard](#screenshot-to-clipboard) | Capture and paste, already compressed |
| [Screen recording](#screen-recording) | Mac sound, microphone, smooth pointer, MP4 |
| [Compress PDF](#compress-pdf) and [video](#compress-video) | To a level or to a size in MB |
| [PDF pages](#pdf-pages) | Merge, split, delete, to and from JPG |
| [Images](#images) | To JPG, resize, compress |
| [Clean up](#clean-up) | Background, location, text from the screen |
| [Clipboard history](#clipboard-history) and [plain paste](#paste-without-formatting) | Off until you turn history on |
| [Keep awake](#keep-awake) | For a set time or until you stop it |
| [Markdown reader](#markdown-reader) | Read only |

Every file tool writes a new file next to the original. The original is not changed, and an existing file is never overwritten.

## Menu

**How to use it.** Press Control-Option-Command-Space, or click the menu bar icon. The menu opens next to your pointer. A double press of Command can be turned on as well. Type to search, move with the arrow keys and press Return. Files get there in four ways: drop them on the icon, choose "Open in Mooltu" in Finder's Services menu, pick "Use the files selected in Finder…", or use "Choose files…". Once you allow Mooltu to ask Finder, your selection is picked up when you open the menu there.

With files chosen, the list shows the tools that work with all of them.

**Limits.** The list shows up to eight rows at a time, so search for the rest. The double Command press needs the Input Monitoring permission.

## Screenshot

**How to use it.** Choose a screenshot action, then drag over an area or click a window. By default an editor opens with arrows, boxes, blur, numbered steps and text. Blur has three styles: frosted, pixels and a solid bar. You can put the picture on a background. The clipboard changes when you close the editor or press Command-C. A file is written only when you choose Save.

**Limits.** No scrolling capture, no crop and no highlighter. The editor works on screenshots taken in Mooltu and does not open your own pictures.

## Screenshot to clipboard

**How to use it.** In Settings, turn off "Open editor after capture". A new screenshot then goes straight to the clipboard, compressed, and a small card shows its size with buttons to edit, copy or save it.

**Limits.** With the editor off, you mark up only if you press the edit button on the card.

## Screen recording

**How to use it.** Choose "Record screen", then an area, a window or a whole screen. Switch Mac sound and the microphone on or off. Click the menu bar icon to stop. In the preview you can trim the start and end, pick a pointer and its size, show a ring on each click and set a background. Save as MP4 at 1080p or at full size, up to 3840 pixels on the long side.

**Limits.** No camera, no pause button, no cutting from the middle, no captions, no GIF and no link to share. A recording needs 2 GB of free disk space to start. It stops by itself if the Mac sleeps or the recorded window or display goes away. The raw recording stays on your Mac until you move it to the Trash.

## Compress PDF

**How to use it.** Select a PDF, choose "Compress PDF", then a level or a size in MB. The copy gets `-small` in its name. It is saved next to the original.

**Limits.** Signed or password protected PDFs are refused, and so are PDFs with attachments or layers. Pictures can lose detail. The copy can lose accessibility tags, the document language or page numbering, and you get a warning. Check the copy before you send it. Some files cannot reach the size you ask for, and then nothing is saved.

## Compress video

**How to use it.** Select a video, choose "Compress video", then a level or a size in MB. The result is an H.264 MP4 next to the original, with the size before and after. You can cancel while it runs.

**Limits.** HDR video is converted to standard range. Several audio tracks are mixed into one. Date and location are kept and other tags are dropped. Compressing does not trim or mute a video. A very low size limit may not be reachable.

## PDF pages

**How to use it.** Select files and pick an action. "Merge PDFs" joins them in the order you selected them. "Delete pages" takes a list such as `2, 4-6`. "Split PDF" writes single pages or ranges into a new folder. "PDF to JPG" saves one picture per page at 150 dpi. Selected images can be combined into one PDF.

**Limits.** No reordering inside one file, no filling in forms, no editing of text and no Word export. Merge, split and delete refuse signed or password protected files.

## Images

**How to use it.** Select one photo or many. Convert HEIC, PNG or WebP to JPG, resize to 2560, 1920 or 1280 pixels on the long side or to half, or compress to a level or a size in MB.

**Limits.** A JPG made from HEIC is often larger than the original, and Mooltu says so. Transparent areas turn white in JPG, and HDR data is not kept. A converted JPG keeps the photo's metadata, location included. Pictures are never enlarged. A PNG is only repacked, which may save little, so JPG or HEIC are offered too. Animated images are not supported.

## Clean up

**Remove background** saves a transparent PNG of the main subject. If no clear subject is found, you are told. The PNG can still hold the location of the photo.

**Remove location** makes a copy of a photo or video without the place where it was taken. For photos the pixels stay the same. For videos all tags go, including date and camera, and you are warned first.

**Copy text from screen** lets you select an area and puts the text you see there on the clipboard. Accuracy depends on the picture, so check the result.

## Clipboard history

**How to use it.** Open "Clipboard history" and choose "Turn on". It keeps text, images and files, 200 unpinned items by default. Search, pin, delete one item or clear the list. Press Return on an item to put it on the clipboard, then paste with Command-V.

**Limits.** It is off until you turn it on. It does not paste for you. Text over 1 MB and images over 20 MB are skipped. What was copied before you turned it on is not there.

## Paste without formatting

**How to use it.** Choose "Remove formatting" or press Control-Option-Command-V, then paste with Command-V.

**Limits.** It changes what is on the clipboard and does not paste by itself. Items that an app marks as secret are left alone.

## Keep awake

**How to use it.** Choose 15 minutes, 1 hour, 2 hours or until you turn it off. The display stays on by default.

**Limits.** Closing the lid, the Sleep command and an empty battery still put the Mac to sleep.

## Markdown reader

**How to use it.** Open a `.md` file with Mooltu, or choose "Read Markdown…". Headings, tables, task lists, code and footnotes are laid out as a page, with a list of headings and search. The view updates when the file changes. Quick Look in Finder shows it too.

**Limits.** It only reads. Diagrams and formulas appear as their source text, scripts do not run, and files over 20 MB are not opened.

## More

[Which app to use](choose-a-tool.md) · [Privacy and security](privacy-and-security.md) · [How to do common tasks](mac-how-to.md) · [Back to the start](../README.md)

## Useful links

- [Compress a PDF on a Mac](https://mooltu.com/compress-pdf-mac/)
- [Record the screen with sound](https://mooltu.com/screen-record-mac-with-audio/)
- [Apple: screenshots and screen recordings](https://support.apple.com/en-us/102618)
- [Ten typical cases](use-cases.md)
