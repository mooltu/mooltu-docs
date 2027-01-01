# File and disk tools on a Mac

Mooltu is not released yet. These pages describe the first release.

Pack, unpack and rename files, and eject disks. [All features](../features.md) · [Mooltu and other apps](../compare.md)

## Zip files

You send a folder to a client and do not want hidden Mac files to go along.

**What you get**

- A ZIP of files or folders, named after a single item or `Archive.zip`.
- `.DS_Store` and `__MACOSX` left out, so people on Windows see your files.
- A warning about hidden files such as `.env`, `.git` or keys.

**How it works**

1. Select files or folders.
2. Choose "Zip Files".
3. Check the warnings before sending. The ZIP can include hidden files with passwords or keys, and files that Mooltu could not read may be missing.

**Instead of:** Finder's Compress is free and enough when the extra Mac files do not bother the other person.

**Good to know:** Other hidden files are included, so read the warning. A new ZIP has no password and is not split into parts. Zipping rarely makes videos or photos smaller: [compress the video](video.md#compress-a-video) first. The originals stay as they are.

## Unzip a file

An archive arrives with a password, odd file names or damage.

**What you get**

- Files unpacked next to the archive, with nothing already there replaced.
- A password prompt only when the archive needs one.
- Refusal of damaged archives and of ones that try to write outside their folder.

**How it works**

1. Select a ZIP.
2. Choose "Unzip".
3. Find the files next to the archive.

**Instead of:** Double-clicking a ZIP in Finder is free and enough for a simple archive.

**Good to know:** Russian file names from older Windows archives are usually read correctly, and Mooltu warns you when names may look wrong. The archive stays. Mooltu works with ZIP, not RAR: for RAR, use a free app such as The Unarchiver.

## Rename many files at once

Photos, scans or invoices arrive with names nobody can read.

**What you get**

- One name with numbers, a part replaced, or text added before or after.
- A list of old and new names before anything changes.
- Undo right after renaming.

**How it works**

1. Select files in Finder and choose "Rename Files".
2. Pick the kind of change.
3. Check the list and press the button.

**Instead of:** Finder's Rename is free and does the same kinds of change. It is enough if you do not need to see every new name first.

**Good to know:** This changes the names of your files, not copies. It is the one Mooltu file tool that does. Extensions and contents stay the same. No file is replaced: a taken name blocks the button.

## Eject disks

You are about to unplug and do not want to click each drive in Finder.

**What you get**

- One disk ejected at once, or a choice when there are several.
- "Eject All" for everything external.
- The name of the app that holds a busy disk, when macOS says which one.

**How it works**

1. Choose "Eject Disks".
2. With several disks, pick one or "Eject All".
3. Unplug when it is done.

**Instead of:** The Eject button in the Finder sidebar is free and enough for one disk.

**Good to know:** It works with external disks, memory cards and disk images. Disks inside the Mac, the disk with your home folder and network disks are not listed. A busy disk is not forced out, so close the app that uses it and try again.

---

[All features](../features.md) · [Privacy and permissions](../privacy-and-security.md) · [Back to the start](../../README.md)
