# What can Mooltu do?

Mooltu is not released yet. These pages describe the first release.

Mooltu is a Mac menu bar app for getting things ready to send. It takes and marks up screenshots, records the screen, makes PDFs, videos and photos smaller, edits, fills, protects and reads PDFs, crops, marks up and converts photos, trims, crops and joins videos and turns them into GIFs, turns speech into text and subtitles, zips, unzips and renames files, reads and makes QR codes, translates selected text, shows what takes up space and helps you free it, shows what uses memory, keeps a clipboard history, keeps the Mac awake and opens Markdown files. Its file tools also work from Terminal and with AI assistants. It needs macOS 15 or later.

| Feature | In short |
|---|---|
| [Menu](#menu) | Search for a tool and run it |
| [Screenshot](#screenshot) | Area or window, with arrows, blur and numbered steps |
| [Screenshot to clipboard](#screenshot-to-clipboard) | Capture and paste, already compressed |
| [Scrolling screenshot](#scrolling-screenshot) | One tall picture of a long chat or page |
| [Screen recording](#screen-recording) | Mac sound, microphone, smooth pointer, MP4 |
| [Camera](#camera-in-a-recording), [pause](#pause-a-recording) and [teleprompter](#teleprompter) | Your face, a break, your lines near the camera |
| [Compress PDF](#compress-pdf) | To a level or to a size in MB |
| [PDF pages](#pdf-pages) | Merge, split, delete, rotate, to and from JPG |
| [PDF passwords](#pdf-passwords) | Add one, or remove one you know |
| [Text in PDFs](#text-in-pdfs) | Make a scan searchable, copy the text |
| [PDF to Word](#pdf-to-word) | A DOCX file from a simple PDF |
| [Fill and sign](#fill-and-sign) | Form fields, dates and a drawn signature |
| [Text and notes](#text-and-notes) and [page order](#page-order) | Mark up a PDF, arrange its pages |
| [Images](#images) | Convert, resize, compress, rotate |
| [Crop](#crop-a-photo) and [mark up a photo](#mark-up-a-photo) | A new copy, the original stays |
| [Clean up](#clean-up) | Background and location |
| [Compress video](#compress-video) | To a level or to a size in MB |
| [Trim a video](#trim-a-video), [GIF](#video-to-gif) and [sound](#sound-of-a-video) | Cut, turn into a GIF, remove or save the sound |
| [Crop, rotate and speed](#crop-rotate-and-speed), [join videos](#join-videos) and [save a frame](#save-a-frame) | Simple edits without a video editor |
| [Speech to text](#speech-to-text) and [subtitles](#subtitles) | A transcript or an SRT file from a recording |
| [Voice](#record-your-voice) and [calls](#record-a-call) | Record them, get a short summary of a call |
| [Dictation](#dictation) and [fix mistakes](#fix-mistakes) | Speak instead of typing, correct selected text |
| [Saved texts](#saved-texts) | Short texts you paste often |
| [PDF extras](#pdf-extras) | Page numbers, watermark, pictures, black and white, document details |
| [New background and watermark](#new-background-and-watermark) | For photos |
| [Volume of each app](#volume-of-each-app) | One app quieter, another louder |
| [ZIP and unzip](#zip-and-unzip) | Pack files, open ZIP archives |
| [Rename files](#rename-files) | Many at once, with a list of the new names |
| [Text](#copy-text-from-the-screen), [color](#pick-a-color) and [QR codes](#qr-codes) | Take them from the screen, make a QR code |
| [Translate](#translate) | Selected text, next to where you work |
| [What's taking space](#whats-taking-space) | Large places on your disk, explained |
| [Caches and old installers](#caches-and-old-installers) | Move the ones you tick to the Trash |
| [Large and old files](#large-and-old-files) | Find what fills a folder |
| [Uninstall an app](#uninstall-an-app) | The app and the files you tick |
| [Identical files](#identical-files) and [similar photos](#similar-photos) | Find extra copies and near-identical shots |
| [What uses memory](#what-uses-memory) and [Mac status](#mac-status) | Basic facts about your Mac |
| [Eject disks](#eject-disks) | External disks, one or all |
| [Keep awake](#keep-awake) | For a set time or until you stop it |
| [Clipboard history](#clipboard-history) and [plain paste](#paste-without-formatting) | Off until you turn history on |
| [Markdown reader](#markdown-reader) | Read only |
| [Command line and AI assistants](#command-line-and-ai-assistants) | File tools for scripts, Claude, Codex and Cursor |

Every file tool writes a new file next to the original. The original is not changed, and an existing file is never overwritten. The one exception is [Rename files](#rename-files): it changes the name of the file itself, not what is inside.

The storage tools work differently. Nothing is ticked in advance, and files move to the Trash only when you press the button. Space comes back after you empty the Trash, which Mooltu does not do for you. macOS may keep some folders closed to apps, and Mooltu tells you what it could not check instead of showing zero.

## Menu

**How to use it.** Press Control-Option-Command-Space, or click the menu bar icon. The menu opens next to your pointer. A double press of Command can be turned on as well. Type to search, move with the arrow keys and press Return. Files get there in four ways: drop them on the icon, choose "Open in Mooltu" in Finder's Services menu, pick "Use the files selected in Finder…", or use "Choose files…". Once you allow Mooltu to ask Finder, your selection is picked up when you open the menu there.

With files chosen, the list shows the tools that work with all of them. Crop, mark up, trim and rename open right away with the file selected in Finder.

**Limits.** The list shows up to eight rows at a time, so search for the rest. The double Command press needs the Input Monitoring permission.

## Screenshot

**How to use it.** Choose a screenshot action, then drag over an area or click a window. By default an editor opens with arrows, boxes, blur, numbered steps and text. Blur has three styles: frosted, pixels and a solid bar. You can put the picture on a background. The clipboard changes when you close the editor or press Command-C. A file is written only when you choose Save.

**Good to know.** You can crop a screenshot in the editor: press C. The editor also opens photos from your Mac, see [Crop a photo](#crop-a-photo) and [Mark up a photo](#mark-up-a-photo).

## Screenshot to clipboard

**How to use it.** In Settings, turn off "Open editor after capture". A new screenshot then goes straight to the clipboard, compressed, and a small card shows its size with buttons to edit, copy or save it.

**Limits.** With the editor off, you mark up only if you press the edit button on the card.

## Scrolling screenshot

**How to use it.** Drag over an area, then scroll down yourself. Mark up the long picture like any screenshot.

**Limits.** It goes down only, not sideways. If Mooltu cannot tell how two parts fit, it stops and says so. Videos or moving parts may stop it.

## Screen recording

**How to use it.** Choose "Record screen", then an area, a window or a whole screen. Switch Mac sound and the microphone on or off. Click the menu bar icon to stop. In the preview you can trim the start and end, pick a pointer and its size, show a ring on each click and set a background. Save as MP4 at 1080p or at full size, up to 3840 pixels on the long side.

**Limits.** A recording needs 2 GB of free disk space to start. It stops by itself if the Mac sleeps or the recorded window or display goes away. The raw recording stays on your Mac until you move it to the Trash.

## Camera in a recording

**How to use it.** Turn on your camera, and your face appears in the screen recording.

**Good to know.** Mooltu needs the camera permission for this.

## Pause a recording

**How to use it.** Pause a screen recording and continue it later.

**Good to know.** You get one video, without the break.

## Teleprompter

**How to use it.** A window near the top of the screen shows your lines while you look towards the camera. Paste your text, set the scrolling speed and pause with the keyboard. Use it for recordings and calls.

**Good to know.** It stays out of Mooltu's own recording. Whether other people see it when you share your screen on a call has not been tested, so plan as if they can.

## Compress PDF

**How to use it.** Select a PDF, choose "Compress PDF", then a level or a size in MB. The copy gets `-small` in its name. It is saved next to the original.

**Limits.** Some PDFs, such as signed ones, are left as they are. Pictures can lose detail. The copy can lose accessibility tags, the document language or page numbering, and you get a warning. Check the copy before you send it. Some files cannot reach the size you ask for, and then nothing is saved.

## PDF pages

**How to use it.** Select files and pick an action. "Merge PDFs" joins them in the order you selected them. To delete pages, type a list such as `2, 4-6`. "Split PDF" writes single pages or ranges into a new folder. Turning a PDF into JPG saves one picture per page at 150 dpi. Selected images can be combined into one PDF. "Rotate PDF Pages" turns pages right, left or upside down, in one PDF or several. All pages are turned unless you choose some of them, and the copy gets `-rotated` in its name.

**Good to know.** Signed files are left as they are. Rotating changes only the angle of a page, so text stays text. Rotating also leaves PDFs with a password, attachments or layers as they are.

## PDF passwords

**Add a password.** Select one or more PDFs, choose "Add Password to PDF" and type a password. You get copies that ask for it before they open, with `-protected` in the name.

**Remove a password.** Select one or more PDFs with the same password, choose "Remove PDF Password" and type it. You get copies that open without it, with `-unlocked` in the name.

**Good to know.** The original keeps its state: after adding a password it still has none, after removing one it is still locked. A new password can have up to 32 characters: English letters, digits and signs. This is an older kind of PDF protection. It stops a casual look, but do not rely on it for secrets. To remove a password you need to know it, because Mooltu does not guess or recover passwords. Some PDFs need a second, owner password to remove limits, and Mooltu tells you which case you have. Mooltu does not keep your password. Signed PDFs and PDFs with attachments or layers are left as they are.

## Text in PDFs

**Make a scan searchable.** Select one or more scanned PDFs and choose "Make Scan Searchable". Each copy looks the same as the scan, and you can search it, select text and copy it. The copy gets `-searchable` in its name.

**Copy text from a PDF.** Select a PDF, choose "Copy Text from PDF" and take all pages or some of them. The text goes to your clipboard. Paste it with Command-V.

**Good to know.** Text is recognized on your Mac. Recognition makes mistakes, so check names and numbers, and do not count on it for handwriting. Text in tables and columns may come out in a different order. When you make a scan searchable, pages that already have text are left alone, and Mooltu names the pages that were hard to read. It reads the languages of your Mac that macOS can recognize, plus English, Russian and Portuguese. Signed PDFs are not made searchable. A PDF that does not allow copying is refused. If no text is found, your clipboard is not changed.

## PDF to Word

**How to use it.** Open a PDF in the PDF window, from Finder or by dragging it in, and save it as a Word (DOCX) file next to the original.

**Limits.** It is made for simple one-column pages. Fonts and line breaks may change, and tables, pictures, columns and exact layout are not promised. Mooltu names the complex pages before it saves. A scan gives a draft of recognized text, so check every number. A PDF that forbids copying is not converted, and a certificate signature does not carry over to the Word file.

## Fill and sign

**How to use it.** In the PDF window, fill form fields, or put text, a date or a check mark on a flat form. Draw your signature with the mouse or trackpad and save a copy.

**Good to know.** The signature is a drawing and not a certificate signature, so ask the receiver what they accept, and remember that others can copy a drawing. By default Mooltu forgets the signature when you close the window. Some forms with scripts or calculations open for viewing only.

## Text and notes

**How to use it.** In the PDF window, add a text box, an arrow, a frame or a highlight. You can undo before you save a copy.

**Good to know.** Other people can remove normal notes, so do not use them to hide anything. The text that is already in the PDF cannot be edited.

## Page order

**How to use it.** In the PDF window, drag page thumbnails into a new order, rotate or delete pages, add another PDF, or save chosen pages as a new file.

**Good to know.** Notes move with their page, and Mooltu shows which links point to removed pages. The last remaining page cannot be deleted.

## PDF extras

**How to use it.** Select a PDF and choose what it needs: page numbers, a text watermark, a black and white copy, or the pictures inside it saved as files. You can also see and change the title and author stored in the document.

**Good to know.** Each choice makes a new copy. A watermark shows whose file it is, but it does not stop anyone from copying the text.

## Images

**How to use it.** Select one photo or many. Convert HEIC, PNG or WebP to JPG, resize to 2560, 1920 or 1280 pixels on the long side or to half, or compress to a level or a size in MB.

"Convert Photo to PNG" and "Convert Photo to HEIC" save new files next to the originals. "Rotate Photo" turns photos right, left or upside down, and the copy gets `-rotated` in its name. "Copy Text from Photo" takes the words of one photo to your clipboard.

**Limits.** A JPG made from HEIC is often larger than the original, and Mooltu says so. Transparent areas turn white in JPG, and HDR data is not kept. A converted JPG keeps the photo's metadata, location included. Pictures are never enlarged. A PNG is only repacked, which may save little, so JPG or HEIC are offered too. Animated images are not supported.

**Good to know.** Converting to PNG or HEIC keeps transparent areas, the date and the place. A PNG is often larger than the photo it came from, and Mooltu says when the new file is heavier. HDR is not kept, and Mooltu says so. Rotating a JPG, HEIC or TIFF changes only the rotation mark, so a program that ignores this mark shows the photo as before. PNG and WebP are drawn again, and a WebP picture is saved as PNG or JPG. Text is read from a photo on your Mac, so check names and numbers. If no text is found, your clipboard is not changed.

## Crop a photo

**How to use it.** Select a picture in Finder and choose "Crop Photo", then drag the frame around the part you want. Press Return to save a copy next to the original, with `-cropped` in the name, or Command-C to copy it.

**Good to know.** It works with JPG, HEIC, PNG, WebP and TIFF. A WebP picture is saved as PNG or JPG. The part you cut off is not inside the copy. The copy keeps the date, place, camera and author of the photo. HDR photos become standard range, and Mooltu says so.

## Mark up a photo

**How to use it.** Select a picture and choose "Mark Up Photo". Add arrows, boxes, blur, numbered steps and text. Press Return to save a copy with `-edited` in the name, or Command-C to copy it.

**Good to know.** It works with JPG, HEIC, PNG, WebP and TIFF. The blurred part is replaced in the copy. The original keeps everything, so send the copy.

## New background and watermark

**How to use it.** Select a photo. Put a color or another picture behind the main subject, or add a text watermark.

**Good to know.** A new background needs a clear subject. If none is found, Mooltu tells you and saves no copy.

## Clean up

**Removing the background** saves a transparent PNG of the main subject. If no clear subject is found, you are told. The location tags of the photo are not copied to the PNG. The picture itself can still show where it was taken.

**Removing the location** makes a copy of a photo or video without the place where it was taken. For photos the pixels stay the same. For videos all tags go, including date and camera, and you are warned first.

## Compress video

**How to use it.** Select a video, choose "Compress video", then a level or a size in MB. The result is an H.264 MP4 next to the original, with the size before and after. You can cancel while it runs.

**Limits.** HDR video is converted to standard range. Several audio tracks are mixed into one. Date and location are kept and other tags are dropped. Compressing does not trim or mute a video: use [Trim Video](#trim-a-video) or [Remove Sound from Video](#sound-of-a-video) for that. A very low size limit may not be reachable.

## Trim a video

**How to use it.** Select a video and choose "Trim Video", move the start and end handles and save. The copy gets `-trimmed` in its name.

**Good to know.** The picture is not compressed again. About a second before the new start, sometimes more, can stay hidden inside the file, and Mooltu tells you after saving. Do not rely on trimming to remove something private that sits just before the new start. A last part that has only sound is not saved. If you do not move the handles, no file is made.

## Video to GIF

**How to use it.** Select a video and choose "Convert Video to GIF". You can type a limit in MB. The GIF is saved next to the video and loops.

**Good to know.** A GIF has no sound and fewer colors than a video. The video can be up to 3 minutes long, so trim a longer one first. Without a limit the GIF is up to 640 pixels on its long side, at 12 frames per second. With a limit, Mooltu picks the size, and if it cannot fit, it tells you the smallest size it could make. Transparent areas turn white.

## Sound of a video

**Remove the sound.** Select a video and choose "Remove Sound from Video". The copy gets `-no-sound` in its name, and the video with sound stays as it was.

**Save the sound.** Select a video and choose "Save Sound from Video". You get an M4A audio file next to it. The sound is not saved as MP3.

## Crop, rotate and speed

**How to use it.** Select a video. Drag the frame to crop it, turn it the right way up, or make it faster or slower. Save a copy.

**Good to know.** The copy is encoded again, so it can take a while for a long video.

## Join videos

**How to use it.** Select several videos, put them in order and save them as one file.

**Good to know.** Videos with different shapes get empty bars at the sides.

## Save a frame

**How to use it.** Open a video, stop at the moment you want and save it as a picture.

**Good to know.** The picture is as sharp as that frame of the video.

## Speech to text

**How to use it.** Select a recording or a video and get its words as text. Copy the text or save it as a file.

**Good to know.** Speech is recognized on your Mac. Check names and numbers: noise and several people talking at once cause mistakes. This tool may need a newer macOS than the rest of the app.

## Subtitles

**How to use it.** Select a video and save its speech as an SRT subtitle file next to it.

**Good to know.** Read the file before you publish it. SRT files open in video editors and on most video sites.

## Record your voice

**How to use it.** Start a recording, speak and stop. The sound file is saved on your Mac.

**Good to know.** macOS asks for access to the microphone the first time.

## Record a call

**How to use it.** Start the recording before or during the call. Afterward you can get the text and a short summary.

**Good to know.** Tell the people on the call and ask for their consent. In many places the law requires it. A summary can miss things, so check it against the text.

## Dictation

**How to use it.** Press the shortcut, speak, and the text appears where you type.

**Good to know.** Mooltu asks for Accessibility access to put the text into other apps. Without it, the text goes to the clipboard and you paste it yourself.

## ZIP and unzip

**Make a ZIP.** Select files or folders and choose "Zip Files". One folder or file gives an archive with its name, and several give `Archive.zip`.

**Unzip.** Select a ZIP and choose "Unzip". It asks for a password only if the archive needs one. The files appear next to the archive.

**Good to know.** Mac service files such as `.DS_Store` and `__MACOSX` are left out of a new ZIP. Other hidden files are included, and Mooltu warns you about files such as `.env`, `.git` or keys. A new ZIP has no password and is not split into parts. Zipping rarely makes videos or photos smaller. When unzipping, nothing that is already there gets replaced, and the archive stays. Damaged archives and archives that try to write outside their folder are refused. Russian file names from older Windows archives are usually read correctly, and Mooltu warns you when names may look wrong. Mooltu works with ZIP archives, not RAR.

## Rename files

**How to use it.** Select files in Finder and choose "Rename Files". Give them one name with numbers, replace a part of each name, or add text before or after it. You see the old and new names before you press the button.

**Good to know.** This changes the names of your files, not copies. Extensions and contents stay the same. No file is replaced: a taken name blocks the button. Right after renaming, "Undo" gives the old names back.

## Copy text from the screen

**How to use it.** Choose "Copy text from screen" and drag over an area. The text you see there goes to your clipboard.

**Good to know.** Accuracy depends on the picture, so check the result. For a file you already have, use "Copy Text from Photo" or "Copy Text from PDF".

## Pick a color

**How to use it.** Choose "Pick Color from Screen", point with the magnifier and click. The code, such as `#1A73E8`, goes to your clipboard.

**Good to know.** The code is in sRGB, and a color outside sRGB gets the closest sRGB code. No screen recording permission is needed. Press Esc to cancel.

## QR codes

**Read one.** Choose "Read QR from Screen" and drag over the code. You see what is inside, and the text goes to your clipboard.

**Make one.** Choose "Create QR Code" and type or paste your text or link. Press Return to copy the picture, or choose "Save…" for a PNG file.

**Good to know.** Codes are read and made on your Mac. A link is never opened by itself, so check the address first. Wi-Fi passwords and sign-in codes are not copied until you press the button to copy them. If there are several codes, you choose one. Reading uses the same screen access as a screenshot. A new code is black and white, with no logo, and is read back before you get it. A very long text does not fit, and Mooltu says so. A saved file never replaces another one.

## Translate

**How to use it.** Select text in an app and press Option-Shift-T, or press Command-C twice once you allow Accessibility. The translation opens next to your text. Fix a word if you like, then press Return to put it in place of your text, Command-C to copy it, or Esc to close.

**Good to know.** macOS does the translating on your Mac, and the first time it may need to download the languages. Mooltu guesses the direction, and you can change both languages. To read your selection, macOS asks you to allow Mooltu under Accessibility (newer macOS versions use another name for this page). Without it, copy the text yourself and Mooltu translates that. Some apps give their text only through the clipboard: Mooltu uses it for a moment and puts back what was there. Password fields are not translated. In terminals and code editors you can copy the translation but not replace the text. One translation can have up to 20,000 characters. You can turn off the double Command-C in Settings. A machine translation can be wrong, so read it before you send it.

## Fix mistakes

**How to use it.** Select text and choose to fix it. See the corrected version, then replace the text or copy it.

**Good to know.** Read the result before you send it. This tool may need a newer macOS than the rest of the app.

## Saved texts

**How to use it.** Save an address, a reply or a signature once, then pick it from the menu to paste it.

**Good to know.** Do not keep passwords here. Use a password manager.

## What's taking space

**How to use it.** Choose "What's Taking Space". You see known large places, including what AI coding apps leave behind, and you can choose a folder to see its largest files. Each place says what you would lose without it. "Show in Finder" opens it.

**Good to know.** This view only shows. To move things to the Trash, use the storage tools below, such as [caches and old installers](#caches-and-old-installers). The view does not ask for Full Disk Access or your admin password. Downloads is checked only when you ask. Places it cannot read say "Not checked", and totals then say "at least". Sizes are what the files take on disk, and they do not match the System Data number in macOS settings. "Ask Claude" and "Ask ChatGPT" open your browser with a question that you can read first. It has no user name and no names of your own files or projects. An assistant cannot see your Mac and can be wrong. For places macOS keeps closed, you can copy a read-only task for Claude Code or Codex.

## Caches and old installers

**How to use it.** In the Storage window, look at known caches of apps that are closed and at old installer packages in Downloads. Each has its size and what you would lose. Tick what you want and move it to the Trash.

**Good to know.** An old installer may be hard to download again. Mail, Messages, your photo library, iPhone backups, Docker, iCloud Drive and Time Machine are left alone.

## Large and old files

**How to use it.** Choose a folder, and see the large files and the files that have not changed for a long time. Look with Quick Look or "Show in Finder", tick files and move them to the Trash. Large videos also offer compression.

**Good to know.** A file that has not changed may still be in use, so look before you move it to the Trash. Files that are only in iCloud are marked and left there.

## Uninstall an app

**How to use it.** Choose an app and move it to the Trash. Then tick which of its files should go too, each marked as possibly holding your data.

**Limits.** Apple's apps, running apps, apps with their own uninstaller and apps that add system parts are not removed this way. For an app installed with Homebrew, you see the command to run. Mooltu may not find every trace, and removing an app does not cancel a subscription.

## Identical files

**How to use it.** Choose folders. Mooltu compares what is inside the files and groups the identical ones. Tick the copies to move to the Trash.

**Good to know.** One copy in each group always stays. Files under 1 MB, apps, the Photos library and files that are only in iCloud are skipped. Some copies share space on disk, so removing them may free little.

## Similar photos

**How to use it.** Choose a folder and get groups of pictures that look alike. Compare them and tick the ones to move to the Trash.

**Good to know.** It works on pictures in folders, not inside the Photos library, and it does not tell you which shot is better. A RAW file with its JPG, and both parts of a Live Photo, stay together. Photos are compared on your Mac.

## What uses memory

**How to use it.** See the apps that use the most memory, together with memory pressure and swap.

**Good to know.** You can quit an app the normal way, so it can ask you to save. Mooltu does not force it to quit. High memory use alone does not mean there is a problem.

## Mac status

**How to use it.** See free space, the macOS version, how long the Mac has been on and how warm it is, in words, in one view.

**Limits.** There is no health score, fan control or virus scan.

## Volume of each app

**How to use it.** Open the list of apps that play sound and move the slider of the one you want to change.

**Good to know.** The volume of the Mac itself stays as it was.

## Eject disks

**How to use it.** Choose "Eject Disks". With one external disk, it is ejected at once. With several, you choose one or "Eject All".

**Good to know.** It works with external disks, memory cards and disk images. Disks inside the Mac, the disk with your home folder and network disks are not listed. A busy disk is not forced out, and Mooltu names the app that holds it when macOS says which one.

## Keep awake

**How to use it.** Choose 15 minutes, 1 hour, 2 hours or until you turn it off. The display stays on by default.

**Limits.** Closing the lid, the Sleep command and an empty battery still put the Mac to sleep.

## Clipboard history

**How to use it.** Open "Clipboard history" and choose "Turn on". It keeps text, images and files, 200 unpinned items by default. Search, pin, delete one item or clear the list. Press Return on an item to put it on the clipboard, then paste with Command-V.

**Limits.** It is off until you turn it on. It does not paste for you. Text over 1 MB and images over 20 MB are skipped. What was copied before you turned it on is not there.

## Paste without formatting

**How to use it.** Choose "Remove formatting" or press Control-Option-Command-V, then paste with Command-V.

**Limits.** It changes what is on the clipboard and does not paste by itself. Items that an app marks as secret are left alone.

## Markdown reader

**How to use it.** Open a `.md` file with Mooltu, or choose "Read Markdown…". Headings, tables, task lists, code and footnotes are laid out as a page, with a list of headings and search. The view updates when the file changes. Quick Look in Finder shows it too.

**Limits.** It only reads. Diagrams and formulas appear as their source text, scripts do not run, and files over 20 MB are not opened.

## Command line and AI assistants

**How to use it.** In Terminal and scripts, use the command `mooltu`. To let Claude, Codex or Cursor use the same file tools, turn on the MCP connection in Settings. You can turn it off there.

**Good to know.** The file tools save new files next to the originals. Passwords, the clipboard, the screen and cleaning are not offered. An assistant can look at what takes space but cannot change anything there. The assistant you connect is a separate service, so its maker's terms apply to what it receives. See [privacy](privacy-and-security.md#ai-assistants-you-connect).

## More

[Which app to use](choose-a-tool.md) · [Privacy and security](privacy-and-security.md) · [How to do common tasks](mac-how-to.md) · [Back to the start](../README.md)

## Useful links

- [Compress a PDF on a Mac](https://mooltu.com/compress-pdf-mac/)
- [Record the screen with sound](https://mooltu.com/screen-record-mac-with-audio/)
- [Apple: screenshots and screen recordings](https://support.apple.com/en-us/102618)
- [Ten typical cases](use-cases.md)
