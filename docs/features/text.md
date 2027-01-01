# Text, clipboard and Markdown tools on a Mac

Mooltu is not released yet. These pages describe the first release.

Keep what you copied, paste it clean, translate it and read it comfortably. [All features](../features.md) · [Mooltu and other apps](../compare.md)

## Clipboard history

You copied something an hour ago, then copied something else.

**What you get**

- Text, images and links to files, with 200 unpinned items by default. If you move or delete a file, its history entry may stop working.
- Search by text and file name, pins, and delete one or clear all.
- A history you can pause, stored on your Mac and marked to be excluded from backups.

**How it works**

1. Open "Clipboard history" and choose "Turn on".
2. Search, then press Return on an item.
3. Paste with Command-V.

**Instead of:** On macOS 26 or later, Command-Space then Command-4 gives a free history in Spotlight, kept for a limited time.

**Good to know:** It is off until you turn it on, and cannot show what you copied before. It does not paste for you. Text over 1 MB and images over 20 MB are skipped. Items an app marks as secret are skipped, but a password from an app that does not mark it is saved.

[Full guide: clipboard history on a Mac](https://mooltu.com/clipboard-history-mac/)

## Paste without formatting

Text from a web page arrives with its fonts and colors into your email.

**What you get**

- Plain text on your clipboard, whatever app you paste into.
- One shortcut, which you can change.
- Files, pictures and secret items left alone.

**How it works**

1. Copy the text.
2. Choose "Remove formatting" or press Control-Option-Command-V.
3. Paste with Command-V.

**Instead of:** Option-Shift-Command-V, Paste and Match Style, is free and enough in apps that offer it.

**Good to know:** It changes what is on the clipboard and does not paste by itself. Items that an app marks as secret are left alone. macOS may ask you to let Mooltu read what you copied. It is one more key press than the Mac's own shortcut, but it does not depend on the app.

[Full guide: paste without formatting](https://mooltu.com/paste-without-formatting-mac/)

## Saved texts

You type the same address, reply or signature again and again.

**What you get**

- A text saved once.
- Picked from the menu to paste it.
- No hunting through old messages for the right wording.

**How it works**

1. Save an address, a reply or a signature.
2. Open the menu and pick it.
3. Paste it and adjust the details.

**Instead of:** Text Replacements in System Settings > Keyboard is free and expands short codes as you type. It is enough for a few short phrases.

**Good to know:** Do not keep passwords here. Use a password manager. Read a saved reply before you send it, so an old date or name does not slip through. For something you copied once and want back, see [clipboard history](#clipboard-history).

## Translate selected text

A client writes in another language and you want to stay in your message.

**What you get**

- The translation next to your text, editable before you use it.
- Return puts it in place of your text, Command-C copies it, Esc closes.
- A direction guessed for you, which you can change.

**How it works**

1. Select text and press Option-Shift-T, or press Command-C twice.
2. Check the translation.
3. Press Return.

**Instead of:** Control-click > Translate is free and built into macOS, though not in every app.

**Good to know:** macOS translates on your Mac and may first download languages. Reading your selection needs Accessibility, which newer macOS versions list under another name. Without it, copy the text and Mooltu translates that. Some apps give text only through the clipboard, which Mooltu uses briefly and restores. Password fields are skipped. Terminals and code editors allow copying, not replacing. The limit is 20,000 characters. Double Command-C can be turned off. Machine translation can be wrong.

## Fix mistakes in selected text

You wrote quickly and want a clean version before you press send.

**What you get**

- A corrected version of your selected text.
- A look at it before anything changes.
- Replace your text, or copy the new version.

**How it works**

1. Select text and choose to fix it.
2. Read the corrected version.
3. Replace or copy it.

**Instead of:** The spell checker in the app you type in is free and enough for a typo.

**Good to know:** Read the result before you send it, since a correction can change what you meant. This tool may need a newer macOS than the rest of the app. Reading and replacing selected text needs the Accessibility permission. Without it, copy the text yourself.

## Markdown reader

An AI tool or a colleague sent a `.md` file full of hash signs and stars.

**What you get**

- A page with headings, tables, task lists, code and footnotes.
- A list of headings, search, and buttons to copy a code block or a table.
- A view that updates as the file changes, and Quick Look in Finder.

**How it works**

1. Open a `.md` file with Mooltu, or choose "Read Markdown…".
2. Jump by heading or search.
3. Copy what you need.

**Instead of:** Quick Look and TextEdit are free. They are enough for a short note.

**Good to know:** It only reads and never changes the file. Diagrams and formulas appear as their source text. Scripts do not run, pictures from the web are not loaded, and files over 20 MB are not opened.

[Full guide: open an .md file](https://mooltu.com/open-md-file-mac/)

---

[All features](../features.md) · [Privacy and permissions](../privacy-and-security.md) · [Back to the start](../../README.md)
