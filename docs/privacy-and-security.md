# What does Mooltu do with my files and data?

Mooltu does its file work on your Mac. It does not upload your files or your clipboard to us, and the app has no analytics. It does use the network for a few things: your license, update checks and pages you choose to open. This page lists them, then each macOS permission and what works without it. Mooltu is not released yet and has had no outside security audit.

## What stays on your Mac

- Your files, screenshots, screen recordings and the results made from them.
- Clipboard history, if you turn it on.
- Text read from your screen.

Two things can still move data off your Mac, and neither goes to us. If you save a file into a synced folder such as iCloud Drive, that service uploads it under its own settings. And Mooltu cannot control what you do with a file or clipboard item afterwards.

## What goes over the network

| When | What happens | What is sent |
|---|---|---|
| You enter a license key, and about once a week after that | The app checks the license with our server | The key or an activation code, an identifier made for your Mac, the Mac model and the app version |
| You open the menu, at most once a day | The app asks whether there is a new version | A request to our server |
| You ask for a trial reminder | We store what is needed to email you once | Your email address, the time the trial ends, your time zone offset |
| You choose to buy or manage a license | A page opens in your browser | Whatever you enter there; payments go through Stripe |
| You click a link in a Markdown file and confirm it | Your browser opens the page | As with any web page |

Like any server, ours sees your IP address when the app contacts it. We do not store it in our databases. The identifier for your Mac is a scrambled code: the hardware number itself is not sent. A licensed app keeps working for up to fourteen days without a connection.

The Markdown reader does not load anything from the network to draw a page. In the Quick Look preview, macOS itself may open a clicked link without asking first.

## Permissions

Mooltu asks for a permission at the moment a tool needs it, one at a time. You can say no.

| macOS permission | Why | When it is asked | Without it |
|---|---|---|---|
| Screen & System Audio Recording | Screenshots and recordings | The first time you capture | You pick the screen in a system window each time |
| Microphone | Your voice in a recording | When you turn the microphone on | The recording is made without your voice |
| Automation (Finder) | Reading which files you selected | When you choose to use the Finder selection | Drag files in or choose them |
| Files & Folders | Saving a result next to your file | When a tool first works in a protected folder | Choose the file yourself |
| Input Monitoring | Opening the menu with a double Command press | Only if you turn that option on | Use the keyboard shortcut or the icon |
| Paste from Other Apps | Keeping clipboard history | When you turn history on | Clipboard history does not record |

Mooltu uses Input Monitoring only to notice the double press. The screen recorder does not record which keys you press.

## Clipboard history

It is **off** until you turn it on. While it is on:

- Items that an app marks as hidden, temporary or generated are skipped. Password managers that mark their entries this way are left out. An app that does not mark a secret will have it recorded.
- You can pause it, delete one item or clear everything.
- The history is kept on your Mac, excluded from backups and not sent anywhere.
- Very large items are skipped.

What Mooltu itself puts on the clipboard is marked for this Mac only, so it is not offered to your other devices through Universal Clipboard.

## Files and captures

- The original file is not changed, and results are written as new files.
- Screen recording keeps only what is inside the area you picked. The path of the pointer outside it is not stored.
- Recording folders can be read only by your user account and are left out of backups. They stay until you move them to the Trash.
- Blur in the screenshot editor does not use the pixels under it, so the hidden text is not in the finished picture. The clipboard history entry for that screenshot is replaced too. A copy you saved or pasted before blurring stays as it was.
- The app's entries in the system log contain no file names, paths or text.

## What is not true yet

- The app is not released. Behaviour can change before it is.
- No outside security audit has been done.
- It has been tested on a small number of setups.
- The app is closed source, so you cannot check these statements by reading the code.

## Report a security problem

Write to support@mooltu.com. Say what you did, what you saw and your macOS version. Please do not put personal files or secrets in the message, and do not post details in a public issue before we have replied.

The website and purchases have their own [privacy page](https://mooltu.com/privacy/).

[Features](features.md) · [Back to the start](../README.md)

## Useful links

- [Privacy policy](https://mooltu.com/privacy/)
- [Questions and permissions](https://mooltu.com/faq/)
- [Apple: Universal Clipboard](https://support.apple.com/en-us/102430)
- [Apple: location data in photos](https://support.apple.com/guide/personal-safety/manage-location-metadata-in-photos-ips0d7a5df82/web)
