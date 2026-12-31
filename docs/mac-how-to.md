# How do I do common file tasks on a Mac?

Many common file tasks on a Mac can be done for free with Preview, Finder, QuickTime Player and Terminal. Each answer below starts with that way and then says where it stops. Mooltu is our app, and it is **not released yet** ([waiting list](https://mooltu.com/)).

## How do I make a PDF smaller on a Mac?

To make a PDF smaller on a Mac for free, open it in Preview, choose File > Export and pick the Reduce File Size Quartz filter. You cannot ask for a final size, and pictures may look worse. Work on a copy and check the pages afterwards, because the filter can also make some files larger.

Mooltu can aim for a size in MB, when the PDF can get that small. It refuses signed and password protected files. [More](https://mooltu.com/compress-pdf-mac/)

## How do I combine PDF files on a Mac?

To combine PDF files on a Mac, select them in Finder in the order you want, Control-click, and choose Quick Actions > Create PDF. You get one new file and the originals stay. To rearrange single pages, open both files in Preview, show the thumbnails and drag pages into a duplicate of the first file.

Mooltu merges the selected PDFs from its menu, and you can compress the result afterwards. [More](https://mooltu.com/combine-pdf-mac/)

## How do I delete or move pages in a PDF on a Mac?

To delete or move PDF pages on a Mac, open a duplicate of the file in Preview, turn on View > Thumbnails, then press Delete on a page or drag it to a new place. Make the duplicate first with File > Duplicate, because Preview saves changes on its own.

Mooltu can delete pages by number or split a PDF, and leaves the original as it was. It does not reorder pages inside one file.

## How do I turn HEIC photos into JPG on a Mac?

To turn HEIC photos into JPG on a Mac, select them in Finder, Control-click, and choose Quick Actions > Convert Image > JPEG. This handles many photos at once, with only a few size choices. Expect the JPG to take more space than the HEIC, because HEIC packs pictures more tightly.

Mooltu converts HEIC, PNG and WebP to JPG and can resize them too. [More](https://mooltu.com/heic-to-jpg-mac/)

## How do I put several photos into one PDF on a Mac?

To put several photos into one PDF on a Mac, select them in Finder, Control-click, and choose Quick Actions > Create PDF. The page order follows the order you selected them in, so click them one by one if the order matters.

Mooltu can also make a PDF from images, one page per picture.

## How do I make a photo file smaller on a Mac?

To make a photo file smaller on a Mac, open it in Preview, reduce the width with Tools > Adjust Size, then choose File > Export, pick JPEG and lower the quality. There is no field for a target size, so check the size with Command-I in Finder and try again if needed.

Mooltu compresses one photo or many, with an optional limit in MB. [More](https://mooltu.com/compress-images-mac/)

## How do I make a video smaller on a Mac?

To make a video smaller on a Mac, open it in QuickTime Player, choose File > Export As and pick a lower resolution. You find out the size only after saving, and the result is a MOV file, so a limit in MB can take several tries.

Mooltu makes an MP4 and can aim for a limit in MB. [More](https://mooltu.com/compress-video-mac/)

## How do I send a video that is too big for email?

Send a video that is too big for email as a link: Apple Mail has Mail Drop, and Gmail uses Google Drive. A link keeps the full quality. If the other person cannot open links, trim the video or make it smaller. An attachment grows while it is sent, so stay well under [the limit](file-size-limits.md).

Mooltu can shrink the video for attaching, if it can reach the size. [More](https://mooltu.com/send-large-video-by-email-mac/)

## How do I record my Mac screen with sound?

To record your Mac screen, press Shift-Command-5 and choose a microphone under Options; the sound of your apps can be included on macOS 27 or later. On an older macOS, recording app sound takes a separate recording app.

Mooltu records Mac sound, a microphone, or both, and saves an MP4. [More](https://mooltu.com/screen-record-mac-with-audio/)

## How do I take a screenshot and mark it up on a Mac?

To take and mark up a screenshot on a Mac, press Shift-Command-4, drag over the area, then click the thumbnail that appears to draw arrows or add text. The file is saved to the desktop unless you changed that. Add Control to the shortcut to copy the picture to the clipboard without a file.

Mooltu adds numbered steps and blur in its screenshot editor.

## How do I keep my Mac from sleeping?

To keep your Mac from sleeping, open Terminal, run `caffeinate -di` and leave the window open; press Control-C to stop. For one hour, run `caffeinate -di -t 3600`. Closing the lid is a different kind of sleep, and these commands do not stop it.

Mooltu does this from a menu, with a time limit if you want. [More](https://mooltu.com/keep-mac-awake/)

## How do I paste without formatting on a Mac?

To paste without formatting on a Mac, press Option-Shift-Command-V, which is Paste and Match Style. It works in apps that offer that command. In other apps, paste into a plain text field first and copy the text again.

Mooltu can strip the formatting from the clipboard, and you then paste with Command-V.

## How do I see my clipboard history on a Mac?

On macOS 26 or later, you can see your clipboard history by pressing Command-Space and then Command-4. Spotlight keeps items for a limited time. An older macOS remembers only the last item, so you need a clipboard app, and it cannot bring back what you copied before you installed it.

Mooltu has a searchable history with pinned items, off until you turn it on. [More](https://mooltu.com/clipboard-history-mac/)

[Back to the start](../README.md) · [Features](features.md) · [Questions and answers](faq.md)

## Useful links

- [Apple: reduce the size of a PDF](https://support.apple.com/guide/preview/reduce-the-size-of-a-pdf-prvw1509/mac)
- [Apple: combine files into a PDF](https://support.apple.com/guide/mac-help/combine-files-into-a-pdf-mchl21ac2368/mac)
- [Apple: take screenshots](https://support.apple.com/en-us/102646)
- [Apple: record the screen](https://support.apple.com/en-us/102618)
