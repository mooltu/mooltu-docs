# Disk space and Mac care

Mooltu is not released yet. These pages describe the first release.

See what fills your Mac and decide what goes. The storage tools tick nothing in advance and move only what you tick to the Trash, when you press the button. Mooltu never empties the Trash. After you empty it, the space you get back may be less than the total shown because some files share space on disk. [All features](../features.md) · [Mooltu and other apps](../compare.md)

## What's taking space

Your disk is full and one big number does not tell you why.

**What you get**

- Known large places, including what AI coding apps leave behind, each with what you would lose without it.
- The largest files in a folder you choose, and "Show in Finder".
- Read the question before you click “Ask Claude” or “Ask ChatGPT”. Clicking may send it immediately. It includes the type of folder, its approximate size and age, and your macOS version. It leaves out your user name and the names of your files and projects.

**How it works**

1. Choose "What's Taking Space".
2. Read the list.
3. Open what you want to check in Finder.

**Instead of:** System Settings > General > Storage is free and shows the main categories.

**Good to know:** This view only shows. It asks for no Full Disk Access or admin password. Downloads is checked only when you ask. Unreadable places say "Not checked", totals then say "at least", and you can copy a read-only task for Claude Code or Codex. Sizes are on disk and do not match the System Data number. ChatGPT or Claude gets the question you open in your browser. Claude Code or Codex can also inspect files and folders you have given it access to. Check its advice before you act.

## Clear caches and old installers

You need room today and old downloads and app caches are a good place to look.

**What you get**

- Selected caches of closed apps and `.pkg` installers in Downloads that have not changed for at least 30 days. Disk images (`.dmg`) are shown for review only.
- The size of each and what you would lose.
- Only what you tick goes to the Trash.

**How it works**

1. Open the Storage window.
2. Tick what you want.
3. Move the selected items to the Trash. Review everything in the Trash before emptying it, including files you put there earlier.

**Instead of:** macOS clears some caches itself when it needs space, for free. If that is enough, you do not need more.

**Good to know:** Mail, Messages, your photo library, iPhone backups, Docker, iCloud Drive and Time Machine are left alone. An old installer may be hard to download again. Caches grow back, and clearing them does not speed up your Mac.

## Find large and old files

A few forgotten files can take up most of a folder.

**What you get**

- The large files and the ones that have not changed for a long time.
- A look with Quick Look or "Show in Finder" before you decide.
- Compression offered for large videos, and the ticked files moved to the Trash.

**How it works**

1. Choose a folder.
2. Look through the files.
3. Tick some and move them to the Trash.

**Instead of:** System Settings > General > Storage is free and lets you look through categories. Sorting a folder by size in Finder also works.

**Good to know:** A file that has not changed may still be in use, so look before you move it. Files that are only in iCloud are marked and left there. The space you get back may be less than the size shown.

## Uninstall an app

Dragging an app to the Trash leaves its settings and caches behind.

**What you get**

- The app in the Trash, then a list of its files to tick, each marked as possibly holding your data.
- For a Homebrew app, the command to run.

**How it works**

1. Choose an app and move it to the Trash.
2. Tick the files you want gone too.
3. Empty the Trash when you are sure.

**Instead of:** An app's own uninstaller, or dragging the app to the Trash, is free and enough when leftovers do not matter.

**Good to know:** Apple's apps, running apps, apps with their own uninstaller and apps that add system parts are not removed this way. Mooltu may not find every trace. Removing an app does not cancel a subscription.

## Find duplicate files

Downloads and project folders collect the same file many times.

**What you get**

- Groups of identical files, found by comparing what is inside.
- One copy in every group always stays.
- Only the ticked copies move to the Trash.

**How it works**

1. Choose folders.
2. Look through the groups.
3. Tick the copies you do not need and move them to the Trash.

**Instead of:** Photos finds duplicate pictures in its library for free. For other files, Finder can sort by size, but same size does not mean same file.

**Good to know:** Files under 1 MB, apps, the Photos library and files that are only in iCloud are skipped. Some copies share space on disk, so removing them may free little.

## Find similar photos

You took ten shots of the same thing and want to keep one or two.

**What you get**

- Groups of pictures that look alike, side by side.
- You choose what to move to the Trash.
- Photos compared on your Mac.

**How it works**

1. Choose a folder.
2. Compare the groups.
3. Tick the ones to move to the Trash.

**Instead of:** Duplicates in the Photos app is free and merges copies in your library. Shots that only look alike you compare by eye.

**Good to know:** It works on pictures in folders, not inside the Photos library, and it does not tell you which shot is better. A RAW file with its JPG, and both parts of a Live Photo, stay together. Nothing is ticked for you.

## See what is using memory

The Mac feels slow, and you want to know which app is holding the memory.

**What you get**

- The apps that use the most memory.
- Memory pressure and swap in the same view.
- A normal quit, so an app can ask you to save.

**How it works**

1. Open the memory view.
2. Check the list and the pressure.
3. Quit what you no longer need.

**Instead of:** Activity Monitor is free and shows much more detail. Use it if you want to dig into processes.

**Good to know:** High memory use alone does not mean there is a problem. Mooltu does not force an app to quit and does not clear memory. If an app is stuck, Force Quit in the Apple menu is the usual way, and you may lose unsaved work.

## Mac status

You want the basics before you report a problem or start a big job.

**What you get**

- Free space.
- The macOS version and how long the Mac has been on.
- How warm it is, in words.

**How it works**

1. Open the status view.
2. Read what you need.
3. Pass it on to whoever is helping you, or free some space first.

**Instead of:** About This Mac, Storage settings and System Information are free and show more. Use them for hardware details or the battery cycle count.

**Good to know:** There is no health score, fan control or virus scan. The view reports facts and changes nothing. If free space is low, see [what's taking space](#whats-taking-space). For memory, see [what is using memory](#see-what-is-using-memory).

## Keep your Mac awake

A long download or an upload should not stop because the Mac dozed off.

**What you get**

- 15 minutes, 1 hour, 2 hours or until you turn it off.
- The display on by default, and the time left shown.
- Your normal sleep settings back afterwards, with nothing to undo.

**How it works**

1. Choose "Keep Mac Awake".
2. Pick a time.
3. Stop early if you like.

**Instead of:** `caffeinate -di` in Terminal is free and does the same while the window stays open.

**Good to know:** Closing the lid, the Sleep command and an empty battery still put the Mac to sleep. Keep it on power for long jobs. If you quit Mooltu, your Mac sleeps as usual.

[Full guide: keep a Mac awake](https://mooltu.com/keep-mac-awake/)

## Volume of each app

Music is too loud while a call is too quiet.

**What you get**

- A list of apps that play sound.
- A slider for each one you want to change.
- The volume of the Mac itself left as it was.

**How it works**

1. Open the list of apps.
2. Move the slider of the app you want.
3. Carry on working.

**Instead of:** Many apps have their own volume control, which is free and enough if you only ever change one of them.

**Good to know:** Only apps that are playing sound appear in the list. If an app is missing, start its sound and look again. Check the sliders if something sounds quieter than you expect.

---

[All features](../features.md) · [Privacy and permissions](../privacy-and-security.md) · [Back to the start](../../README.md)
