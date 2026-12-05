# Changelog

## 0.4.4

- **The header shows the PR7-IS mark alone**, at the left where the word PARAGON was: PARAGON is off every family app's header (the owner's choice). The window's title, the installer and the app's name are unchanged.

## 0.4.3

- **Check for Updates works when GitHub is asked too often.** GitHub answers its update address only 60 times an hour per internet connection, and every family app and PR7-U count against the same 60 (PR7-U asks for all of them at once), so checks stopped at "GitHub couldn’t be reached (rate limit exceeded)". When GitHub says no, the newest release is now read from GitHub's web pages instead (its page, its files list and the notes from its CHANGELOG.md), which that limit doesn't cover; after a "rate limit" answer the pages are used straight away until GitHub resets. A download whose size the pages don't give is checked against its own length, so a broken one is still never run.

## 0.4.2

- The family list (`family.py`) knows the newest Paragon app: PR7-H (batch renamer and media manager),
  so links between the apps and the PR7-U offer find it.

## 0.4.1

- Linux: network shares (a NAS mounted over NFS or SMB, sshfs) are no longer indexed, as Everything leaves network
  drives out: walking one would index the whole server.

## 0.4.0

PR7-IS runs on Linux (PR7-OS):
- **What's indexed**: your home folder and data drives mounted under /media or /mnt (not /proc, /sys and the like),
  leaving out the Trash, `.cache` folders and `*.tmp`; Options chooses others, as on Windows.
- **Kept up to date by Linux's change notices (inotify)**, standing in for NTFS's change journal: files created,
  renamed, moved, written or deleted show up within a second, folders copied in are indexed with their contents. If the
  notices ever overflow, the index walks again by itself.
- **The index service** runs as on Windows (PR7-OS starts it at sign-in); its address file is readable by you only.
- Links to the other family apps (Open in PR7-X) find them on PR7-OS too.
Nothing changes on Windows.

## 0.3.3

- The family list (`family.py`) knows the three newest Paragon apps: PR7-HW (hardware information), PR7-BK
  (backups) and PR7-TM (terminal), so links between the apps and the PR7-U offer find them.

## 0.3.2

- The family list (`family.py`) knows the four newest Paragon apps: PR7-HX (hex editor), PR7-DB (SQLite browser),
  PR7-UN (uninstaller) and PR7-LN (launcher), so links between the apps and the PR7-U offer find them.

## 0.3.1

- The family's list knows the newest apps (PR7-HB, PR7-FS, PR7-AR, PR7-WM), so links between apps and Check for Updates find them.

## 0.3.0

- **Open in the family app for the type**: a result's right-click menu offers Edit in PR7-W (text and code), Open in PR7-R (PDFs), View in PR7-P (pictures), Play in PR7-M (video and music) or Open in PR7-Z (archives), when that app is installed.
- **Path words ending in a backslash** (`"C:\Music\"`) find everything under that folder, as in Everything. Before, they found nothing, because the quick first pass looked only at names. PR7-E's new Search with PR7-IS uses this.

## 0.2.0

- **One finish for the whole family.** Choosing OBSIDIAN or AURORA here switches every Paragon app, open ones included (within a couple of seconds), and every app starts in the family's choice.
- In AURORA, group titles and selected rows are dark and readable (they were white on the light finish).

## 0.1.1

- Knows the whole family: PR7-DU, PR7-CB, PR7-IS, PR7-PM and PR7-SM are in its list of family apps (their permanent install IDs), so the family links find them when they're installed.

## 0.1.0

- First release: instant file search, the way Everything works. Results appear as you type, across every file on
  your drives. The index service reads each NTFS drive's own index (the MFT) in seconds and keeps up through the
  change journal, so new, renamed and deleted files show up within a second. Windows asks for permission once,
  when the service is installed; drives without an index are walked. Search syntax: wildcards, `|`, `!`, paths,
  `ext:`, `size:`, `dm:`, `file:`, `folder:`, and a filter list (Audio, Document, Picture, Video ...). Enter opens,
  Ctrl+Enter opens the folder (in PR7-E when installed), copy path or name. Ctrl+Alt+Space brings it up from
  anywhere. Options: the drives, things to leave out, the key, the service. It updates itself like the other family
  apps.
