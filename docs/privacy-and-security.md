# What does Mooltu do with my files and data?

Mooltu does its file work on your Mac. It does not upload your files or your clipboard to us, and the app has no analytics. It does use the network for a few things: your license, update checks, languages for Translate and pages you choose to open. This page lists them, then each macOS permission and what works without it. Mooltu is not released yet and has had no outside security audit.

## What stays on your Mac

- Your files, screenshots, screen recordings (with your camera picture, if you use it) and the results made from them.
- Clipboard history, if you turn it on.
- Text read from your screen, your photos and your PDFs.
- QR codes that you read or make.
- What "What's Taking Space" and the storage tools find, and the photos compared for similar shots.
- Text you translate. macOS translates it on your Mac, and Mooltu does not save your translations in a list.

Services that you choose can still send data off your Mac. If you save a file into a synced folder such as iCloud Drive, that service uploads it under its own settings. Mooltu cannot control what you do with a file or clipboard item afterwards. What Mooltu itself sends, and when, is in the table below.

## AI assistants you connect

The connection for Claude, Codex or Cursor is off until you turn it on in Settings, and you can turn it off there. An assistant that you connect is a separate service. It can receive what you ask it to work on and what Mooltu's tools send back, such as file names, folder paths, sizes, results and any text a job takes out of a file. That includes what it sees about large places and files on your disk. Expect this to leave your Mac, under the terms of the assistant's maker. Mooltu does not offer it your passwords, clipboard, screen or cleaning tools.

## What goes over the network

| When | What happens | What is sent |
|---|---|---|
| You enter a license key, and about once a week after that | The app checks the license with our server | The key or an activation code, an identifier made for your Mac, the Mac model and the app version |
| You open the menu, at most once a day | The app asks whether there is a new version | A request to our server |
| You ask for a trial reminder | We store what is needed to email you once | Your email address, the time the trial ends, your time zone offset |
| You choose to buy or manage a license | A page opens in your browser | Whatever you enter there; payments go through Stripe |
| You click a link in a Markdown file and confirm it | Your browser opens the page | As with any web page |
| You open a link read from a QR code | Your browser opens the page | As with any web page |
| Translate needs a language you do not have yet | macOS asks you to confirm and downloads it from Apple | A request made by macOS |
| You choose "Ask Claude" or "Ask ChatGPT" in "What's Taking Space" | Your browser opens that service with a question you can read first | The question: known places and their rough size and age, and your macOS version. No user name and no names of your own files or projects |

Like any server, ours sees your IP address when the app contacts it. We do not store it in our databases. The identifier for your Mac is a scrambled code: the hardware number itself is not sent. A licensed app keeps working for up to fourteen days without a connection.

The Markdown reader does not load anything from the network to draw a page. In the Quick Look preview, macOS itself may open a clicked link without asking first.

## Permissions

Mooltu asks for a permission at the moment a tool needs it, one at a time. You can say no.

| macOS permission | Why | When it is asked | Without it |
|---|---|---|---|
| Screen & System Audio Recording | Screenshots, recordings, and reading text or QR codes from the screen | The first time you capture | You pick the screen in a system window each time |
| Microphone | Your voice in a recording, a call or dictation | When you turn the microphone on | The recording is made without your voice |
| Camera | Your face in a recording | When you turn the camera on | The recording is made without your camera |
| Automation (Finder) | Reading which files you selected | When you choose to use the Finder selection | Drag files in or choose them |
| Files & Folders | Saving a result next to your file, and looking in folders such as Downloads for "What's Taking Space" and the storage tools | When a tool first works in a protected folder, or when you check Downloads | Choose the file yourself, or leave that folder unchecked |
| Accessibility (newer macOS versions use another name for this page) | Reading and replacing the selected text for Translate and Fix mistakes, typing what you dictate, and noticing Command-C twice | The first time you translate selected text | Copy the text yourself, then translate it |
| Input Monitoring | Opening the menu with a double Command press | Only if you turn that option on | Use the keyboard shortcut or the icon |
| Paste from Other Apps | Keeping clipboard history, and translating in apps that give text only through the clipboard | When you turn history on, or when a translation needs it | Clipboard history does not record, and Translate cannot read text from apps that give it only through the clipboard |

Mooltu uses Input Monitoring only to notice the double press. The screen recorder does not record which keys you press.

## Clipboard history

It is **off** until you turn it on. While it is on:

- Items that an app marks as hidden, temporary or generated are skipped. Password managers that mark their entries this way are left out. An app that does not mark a secret will have it recorded.
- You can pause it, delete one item or clear everything.
- The history is kept on your Mac, excluded from backups and not sent anywhere.
- Very large items are skipped.

What Mooltu itself puts on the clipboard is marked for this Mac only, so it is not offered to your other devices through Universal Clipboard.

Translations are not saved in a list. One that you have not copied yet can wait in the menu as "Last translation". A translation you copy can appear in clipboard history, like any other copied text.

## Files and captures

- The original file is not changed, and results are written as new files. The one exception is Rename Files, which changes the name of the file itself, not what is inside.
- The storage tools move only what you tick to the Trash, and only when you press the button.
- A password you type for a PDF or a ZIP is used for that job and not kept.
- The video shows what is inside the area you picked, plus your camera if you turn it on, and the path of the pointer outside it is not stored. Mac sound and your microphone are recorded too if you turn them on, whatever the area.
- Recording folders can be read only by your user account and are left out of backups. They stay until you move them to the Trash.
- When you hide an area in a Mooltu screenshot, the finished image replaces the covered area. Mooltu also replaces the earlier screenshot in clipboard history, or removes it. If it can do neither, it tells you, and you delete it there yourself. Copies you saved or shared earlier stay unchanged.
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
