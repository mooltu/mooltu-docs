# Mooltu: screenshots, screen recording, PDFs, photos and videos in one Mac app

Mooltu is a paid Mac menu bar app that gets things ready to send. Mark up a screenshot, record a demo with sound, or set a target size in MB for a PDF or a video. Crop a photo, unzip an archive or translate a paragraph from the same menu.

**Not released yet.** These pages describe the first release. [Join the waiting list](https://mooltu.com/) or [see all features](docs/features.md).

Requires macOS 15 or later. You can try it before you buy, and the app is closed source. This repository contains documentation and a table of file size limits.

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
| **Something on the screen** | [Take a screenshot](docs/features.md#screenshot) with arrows, numbered steps and blur, [record it](docs/features.md#screen-recording) with sound, [copy its text](docs/features.md#copy-text-from-the-screen), [make a scrolling screenshot](docs/features.md#scrolling-screenshot), [add your camera](docs/features.md#camera-in-a-recording), [pause a recording](docs/features.md#pause-a-recording), [use a teleprompter](docs/features.md#teleprompter), [pick a color](docs/features.md#pick-a-color) or [read a QR code](docs/features.md#qr-codes) |
| **A PDF** | [Make it smaller](docs/features.md#compress-pdf) to a level or a size in MB, [merge, split, rotate or delete pages](docs/features.md#pdf-pages), turn it into JPG and back, [make a scan searchable](docs/features.md#text-in-pdfs), [add or remove a password](docs/features.md#pdf-passwords) you know, [turn it into Word](docs/features.md#pdf-to-word), [fill and sign it](docs/features.md#fill-and-sign), [add notes](docs/features.md#text-and-notes), [reorder pages](docs/features.md#page-order), add [page numbers or a watermark](docs/features.md#pdf-extras) |
| **Photos** | [Convert, resize, compress and rotate](docs/features.md#images), [crop](docs/features.md#crop-a-photo), [mark up](docs/features.md#mark-up-a-photo), [remove the background or the location](docs/features.md#clean-up), [put in a new background](docs/features.md#new-background-and-watermark) |
| **A video** | [Make it smaller](docs/features.md#compress-video) to a level or a size in MB, [trim it](docs/features.md#trim-a-video), [crop, turn or speed it up](docs/features.md#crop-rotate-and-speed), [join several](docs/features.md#join-videos), [save a frame](docs/features.md#save-a-frame), [turn it into a GIF](docs/features.md#video-to-gif), [remove or save its sound](docs/features.md#sound-of-a-video) |
| **Speech** | [Turn it into text](docs/features.md#speech-to-text) or [subtitles](docs/features.md#subtitles), [record your voice](docs/features.md#record-your-voice) or [a call](docs/features.md#record-a-call), [dictate](docs/features.md#dictation) |
| **Files and disks** | [Zip and unzip](docs/features.md#zip-and-unzip), [rename many at once](docs/features.md#rename-files), [see what takes up space](docs/features.md#whats-taking-space), [eject disks](docs/features.md#eject-disks) |
| **A full or busy Mac** | [Clear caches and old installers](docs/features.md#caches-and-old-installers), [find large and old files](docs/features.md#large-and-old-files), [uninstall an app](docs/features.md#uninstall-an-app), find [identical files](docs/features.md#identical-files) and [similar photos](docs/features.md#similar-photos), [see what uses memory](docs/features.md#what-uses-memory), check [Mac status](docs/features.md#mac-status), [set the volume of each app](docs/features.md#volume-of-each-app) |
| **Text** | [Find what you copied earlier](docs/features.md#clipboard-history), [paste without formatting](docs/features.md#paste-without-formatting), [translate](docs/features.md#translate), [fix mistakes](docs/features.md#fix-mistakes), [keep texts you paste often](docs/features.md#saved-texts), [read Markdown files](docs/features.md#markdown-reader) |
| **A long task** | [Keep your Mac awake](docs/features.md#keep-awake) for a set time or until you stop it |
| **A script or an AI assistant** | [Use the file tools](docs/features.md#command-line-and-ai-assistants) from Terminal, Claude, Codex or Cursor |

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

The file tools run on your Mac. Your files and clipboard are not uploaded to us, and the app has no analytics. The network is used for the license, update checks and links you open. macOS may download languages for translation. An AI assistant that you connect is a separate service and can receive what it works on. [Privacy and security](docs/privacy-and-security.md)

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

macOS 15 or later.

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
