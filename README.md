# Mooltu: screenshots, screen recording, PDFs, photos and videos in one Mac app

Mooltu is a paid Mac menu bar app that gets things ready to send. Mark up a screenshot, record a demo with sound, or set a target size in MB for a PDF or a video. Crop a photo, unzip an archive or translate a paragraph from the same menu.

**Not released yet.** These pages describe the first release. [Join the waiting list](https://mooltu.com/) or [see all features](docs/features.md).

Requires Mooltu requires macOS 15 or later. Speech recognition and text correction may require a newer version of macOS. Check compatibility with your Mac and language during the free trial before you buy. You can try it before you buy, and the app is closed source. This repository contains documentation and a table of file size limits.

## Start here

- [Which Mac app should I use?](docs/choose-a-tool.md): free Mac tools, dedicated apps and where Mooltu fits
- [Answers to common Mac questions](docs/answers.md): a short answer and a link for every guide on our site
- [How to do common tasks on a Mac](docs/mac-how-to.md): step-by-step instructions
- [What Mooltu can do](docs/features.md): features and limits
- [Privacy and permissions](docs/privacy-and-security.md): what happens to your files and clipboard
- [Pricing and terms](https://mooltu.com/pricing/)

## What it can do

| You have | You can |
|---|---|
| **Something on the screen** | [Take a screenshot](docs/features/screen.md#take-a-screenshot-and-mark-it-up) with arrows, numbered steps and blur, [record it](docs/features/screen.md#screen-recording-with-sound) with sound, [copy its text](docs/features/screen.md#copy-text-from-the-screen), [make a scrolling screenshot](docs/features/screen.md#scrolling-screenshot), [add your camera](docs/features/screen.md#screen-recording-with-your-camera), [pause a recording](docs/features/screen.md#pause-a-screen-recording), [use a teleprompter](docs/features/screen.md#teleprompter), [pick a color](docs/features/screen.md#pick-a-color-from-the-screen) or [read a QR code](docs/features/screen.md#scan-a-qr-code-on-the-screen) |
| **A PDF** | [Make it smaller](docs/features/pdf.md#compress-a-pdf) to a level or a size in MB, [merge, split, rotate or delete pages](docs/features/pdf.md#merge-pdf-files), turn it into JPG and back, [make a scan searchable](docs/features/pdf.md#make-a-scanned-pdf-searchable), [add or remove a password](docs/features/pdf.md#password-protect-a-pdf) you know, [turn it into Word](docs/features/pdf.md#pdf-to-word), [fill and sign it](docs/features/pdf.md#fill-and-sign-a-pdf), [add notes](docs/features/pdf.md#add-text-and-notes-to-a-pdf), [reorder pages](docs/features/pdf.md#reorder-pdf-pages), add [page numbers or a watermark](docs/features/pdf.md#add-page-numbers-or-a-watermark-to-a-pdf) |
| **Photos** | [Convert, resize, compress and rotate](docs/features/photos.md#convert-heic-to-jpg), [crop](docs/features/photos.md#crop-a-photo), [mark up](docs/features/photos.md#mark-up-a-photo), [remove the background or the location](docs/features/photos.md#remove-the-background-from-a-picture), [put in a new background](docs/features/photos.md#new-background-or-watermark-for-a-photo) |
| **A video** | [Make it smaller](docs/features/video.md#compress-a-video) to a level or a size in MB, [trim it](docs/features/video.md#trim-a-video), [crop, turn or speed it up](docs/features/video.md#crop-rotate-and-speed-up-a-video), [join several](docs/features/video.md#join-videos), [save a frame](docs/features/video.md#save-a-frame-from-a-video), [turn it into a GIF](docs/features/video.md#video-to-gif), [remove or save its sound](docs/features/video.md#remove-sound-from-a-video) |
| **Speech** | [Turn it into text](docs/features/speech.md#speech-to-text) or [subtitles](docs/features/speech.md#subtitles-from-a-video), [record your voice](docs/features/speech.md#voice-recorder) or [a call](docs/features/speech.md#record-a-call), [dictate](docs/features/speech.md#dictation) |
| **Files and disks** | [Zip and unzip](docs/features/files.md#zip-files), [rename many at once](docs/features/files.md#rename-many-files-at-once), [see what takes up space](docs/features/mac-care.md#whats-taking-space), [eject disks](docs/features/files.md#eject-disks) |
| **A full or busy Mac** | [Clear caches and old installers](docs/features/mac-care.md#clear-caches-and-old-installers), [find large and old files](docs/features/mac-care.md#find-large-and-old-files), [uninstall an app](docs/features/mac-care.md#uninstall-an-app), find [identical files](docs/features/mac-care.md#find-duplicate-files) and [similar photos](docs/features/mac-care.md#find-similar-photos), [see what uses memory](docs/features/mac-care.md#see-what-is-using-memory), check [Mac status](docs/features/mac-care.md#mac-status), [set the volume of each app](docs/features/mac-care.md#volume-of-each-app) |
| **Text** | [Find what you copied earlier](docs/features/text.md#clipboard-history), [paste without formatting](docs/features/text.md#paste-without-formatting), [translate](docs/features/text.md#translate-selected-text), [fix mistakes](docs/features/text.md#fix-mistakes-in-selected-text), [keep texts you paste often](docs/features/text.md#saved-texts), [read Markdown files](docs/features/text.md#markdown-reader) |
| **A long task** | [Keep your Mac awake](docs/features/mac-care.md#keep-your-mac-awake) for a set time or until you stop it |
| **A script or an AI assistant** | [Use the file tools](docs/features/automation.md#compress-and-convert-files-from-terminal) from Terminal, Claude, Codex or Cursor |

[All features and their limits](docs/features.md)

## How it works

- You open a menu at your pointer and pick the job.
- Mooltu processes your files on your Mac.
- A file tool saves its result next to the original, under a new name.
- The original file is not changed, and an existing file is not overwritten. Only the rename tool changes the file itself, and only its name.
- The storage tools move only what you tick to the Trash, when you press the button.
- You see the size before and after.
- If compression does not pay off, or the size you ask for is out of reach, nothing is saved and you are told.

## Why it is private

The file tools run on your Mac. Your files and clipboard are not uploaded to us, and the app has no analytics. Mooltu uses the network for license checks, updates and optional trial reminders. Links you open may send information to other services, including questions about disk usage. macOS may download language files for translation. An AI assistant that you connect is a separate service and can receive what it works on. [Privacy and security](docs/privacy-and-security.md)

## Is it for you?

**Mooltu fits** if you do several of these jobs and want one menu for them, often have a size limit to meet and want the original left as it was.

**The free tools of macOS are enough** if you take a screenshot now and then, make one PDF smaller with no fixed limit, join a few PDFs in Finder or record a short clip with Shift-Command-5. [How to do that](docs/mac-how-to.md)

[Ten typical cases](docs/use-cases.md)

## Trial, price and terms

You can try Mooltu before you buy. The site always has the current terms: [price and trial](https://mooltu.com/pricing/), [refunds](https://mooltu.com/refund/).

## Good to know

- Some files cannot reach the size you ask for. Mooltu tells you and saves no copy.
- You send the files yourself: Mooltu does not upload or share them for you.
- Mooltu is made only for Mac.

## Requirements

Mooltu requires macOS 15 or later. Speech recognition and text correction may require a newer version of macOS. Check compatibility with your Mac and language during the free trial before you buy.

## Wishes and corrections

Missing something? Open an [Issue](../../issues) and describe the task you want to do. Support and security reports: support@mooltu.com.

## Documentation

- [Which app to use for each task](docs/choose-a-tool.md)
- [Answers with links to full guides](docs/answers.md)
- [Use cases](docs/use-cases.md): typical situations, step by step
- [Features](docs/features.md): what you can do and the limits
- [Privacy and security](docs/privacy-and-security.md)
- [How to do common tasks on a Mac](docs/mac-how-to.md), free ways first
- [File size limits](docs/file-size-limits.md) for email, chat and upload services
- [Questions and answers](docs/faq.md)
- [How to send corrections](CONTRIBUTING.md)

## Useful links

- [Join the waiting list](https://mooltu.com/)
- [Price](https://mooltu.com/pricing/)
- [Apple: take a screenshot](https://support.apple.com/guide/mac-help/take-a-screenshot-mh26782/mac)
- [Apple: reduce the size of a PDF](https://support.apple.com/guide/preview/reduce-the-size-of-a-pdf-prvw1509/mac)

## License

The texts and the table are free to reuse under [CC BY 4.0](LICENSE): name Mooltu and link to this repository or to [mooltu.com](https://mooltu.com/). The Mooltu name and icon are not part of this license.
