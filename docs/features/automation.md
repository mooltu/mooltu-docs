# The menu, Terminal and AI assistants

Mooltu is not released yet. These pages describe the first release.

Find a tool in a few keys, or use the file tools from a script or an assistant. [All features](../features.md) · [Mooltu and other apps](../compare.md)

## Menu bar menu and search

You have a file and a job, and you do not want to hunt through apps.

**What you get**

- A menu that opens next to your pointer.
- Search by typing, arrow keys and Return.
- For chosen files, the tools that work with all of them.

**How it works**

1. Press Control-Option-Command-Space or click the menu bar icon. A double press of Command can be turned on too.
2. Give it files: drop them on the icon, use "Open in Mooltu" in Finder's Services menu, pick the Finder selection or "Choose files…".
3. Type, choose, press Return.

**Instead of:** Finder's Quick Actions are free and enough if you only join PDFs or rotate a picture.

**Good to know:** The list shows up to eight rows at a time, so search for the rest. The double Command press needs Input Monitoring. Once you allow Mooltu to ask Finder, your selection is picked up when you open the menu there. Crop, mark up, trim and rename open right away with the file selected.

## Compress and convert files from Terminal

You process the same kind of file often and want it in a script.

**What you get**

- The file tools through the command `mooltu`.
- New files next to the originals.
- The same rule as in the app: originals are not overwritten.

**How it works**

1. Open Terminal or your script.
2. Run `mooltu` with the file.
3. Check the new file.

**Instead of:** `sips` for pictures and `shortcuts run` for your own Shortcuts come with macOS. They are free and enough for simple picture jobs.

**Good to know:** Passwords, the clipboard, the screen and cleaning are not offered from the command line. Only the file tools are. Try your script on a copy of a few files first, and read what it saved before you delete anything yourself.

## Use Mooltu from Claude, Codex or Cursor

Ask your coding assistant to shrink the files for a release, and let it use the same file tools you do.

**What you get**

- The file tools available to Claude, Codex or Cursor.
- New files next to the originals.
- A connection that stays off until you turn it on.

**How it works**

1. Turn on the MCP connection in Settings.
2. Ask your assistant for the file job.
3. Check the new files.

**Instead of:** An assistant can often do a file job with tools already on your Mac. That is fine if you read what it runs and let it work on copies.

**Good to know:** Passwords, the clipboard, the screen and cleaning are not offered. Mooltu gives the assistant read-only access to its disk usage results. The assistant may have separate permission to change files through other tools. It is a separate service and can receive file names, folder paths, sizes, results and text taken from a file, under its maker's terms. Turn it off in Settings when you do not need it. See [privacy](../privacy-and-security.md#ai-assistants-you-connect).

[Full guide: Mac apps for developers who use Claude Code](https://mooltu.com/mac-apps-for-claude-code/)

---

[All features](../features.md) · [Privacy and permissions](../privacy-and-security.md) · [Back to the start](../../README.md)
