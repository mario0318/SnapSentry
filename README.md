# SnapSentry

Watches your Windows **Screenshots** folder, wherever it is, or any other folder
you point it at, and handles new screenshots as they are saved. Copy the image,
rename the file, delete it after a delay, or choose what to do from a
notification.

![The SnapSentry notification with a preview and Keep highlighted](https://raw.githubusercontent.com/mario0318/SnapSentry/c2520855dbd03371637d30c0d9a6067520fc02d8/assets/notification-preview.png)

## Clipboard modes

* **Image** copies the picture so it stays pasteable even after the file is deleted.
  For a multi-page or animated image only the first frame is copied, so the file is
  kept rather than deleted.
* **File** copies the file for pasting into File Explorer. Deletion is disabled.
* **Path** copies the full path as text. You can pick plain text, a quoted path, a
  file link, or a Markdown image link, which is handy for pasting a screenshot
  straight into notes or a bug report. Deletion is disabled.
* **None** leaves the clipboard unchanged.

![A Markdown image link pasted into a note](https://raw.githubusercontent.com/mario0318/SnapSentry/70157e72808d7788583e09480e4011e95e8e8868/assets/demo-markdown.png)

## Naming

You can have SnapSentry rename each new screenshot from the window that was in
front when the new file was observed, together with a timestamp, so a file ends up named for
what it shows instead of Screenshot (1). The file stays in the same folder. If the
window has no title, such as the taskbar, the program's name is used instead. Turn on
**Name by time only** to leave the window out and name each file with just the
timestamp, which keeps names unique for scripts and other tools watching the folder.

![Screenshots renamed after the window they were taken from](https://raw.githubusercontent.com/mario0318/SnapSentry/70157e72808d7788583e09480e4011e95e8e8868/assets/demo-rename.png)

## Identical recent screenshots

When **Remove identical recent screenshots** is enabled, SnapSentry compares a
new image with images handled recently by this running instance, within a short
window of about ten minutes. It works only with the **Image** clipboard mode,
because that is the mode that makes a durable copy before cleanup. An exact
byte-for-byte match is always sent to the Recycle Bin on the automatic path,
even when **Delete the screenshot after copying** is off or ordinary deletion
is set to permanent. If recycling fails, the duplicate stays in place. The older
copy must still contain the same bytes when cleanup runs. If normal deletion is
on, it usually removes each earlier copy before a later identical image arrives,
so there may be no keeper for duplicate cleanup to find. The comparison is
limited to 64 recent entries, resets when settings change or folder watching
restarts, and does not scan or touch files that were already in the folder when
watching began. Images with different embedded metadata are kept even if they
look the same.

![An identical screenshot in the Recycle Bin after it was removed](https://raw.githubusercontent.com/mario0318/SnapSentry/70157e72808d7788583e09480e4011e95e8e8868/assets/demo-duplicate.png)

## Which folder it watches

By default this is your Windows Screenshots folder, wherever Windows keeps it. In
the settings you can type the full path to any folder instead, and shortcuts like
%USERPROFILE% are filled in for you. Every new image that arrives in the folder you
choose is treated the same way, so pick one where screenshots land rather than one
that collects downloads. The image types treated as new screenshots are .png, .jpg,
.jpeg, .jfif, .bmp, .gif, .webp, .tif, and .tiff; with deletion on, only freshly
created files of these types are ever removed, so it is worth knowing when you pick a
folder.

## The notification

The popup is a real Windows notification, so it matches your light or dark theme.
While the popup is turned on, a temporary registry entry gives the notification
its name, icon and working buttons. Windows discards it when you sign out, and
turning the popup off or disabling the mod removes it right away. Windows may
keep SnapSentry listed under Settings > System >
Notifications afterwards, along with your banner and sound choices for it. If
the notification can't be shown, SnapSentry falls back to a standard dialog. If you have turned its notifications off, it takes
that as a cue to stay quiet: it still copies to the clipboard but shows no dialog
and never auto deletes. A multi-page or animated image is kept rather than
deleted, because only its first frame can go on the clipboard, and afterwards a
short notice says so, when the notification is available.

You can shape the notification in the settings, each part on its own:

* **A preview** of the screenshot.
* **The folder** it was saved in, under its name.
* **What clicking it does**: copy as usual, open the screenshot, show it in File
  Explorer, or keep it without copying. A click never deletes anything.
* **Which buttons appear**: Delete, Copy and delete, and Keep can each be turned
  off. With none left, Windows hides the notification after about 25 seconds,
  and if nothing has decided by then the screenshot is copied and kept.
* **A highlighted choice**: on Windows 11 one button is colored, green for Keep
  and red for a button that deletes.

The standard dialog is drawn by Windows in light colors, so it can't follow dark
mode, but its title bar does. If the dialog shows up instead of the
notification, turn on logging for SnapSentry in Windhawk's advanced mod
settings and the log says why. The dialog keeps
every button, and the highlighted choice is the one Enter picks there.

## Capture sessions

Turn on **Capture sessions** to add a tray icon. Its menu or **Ctrl+Alt+F8** (you
can pick another F key in the settings) starts
a session. Take screenshots as usual, then finish the session to review them.
Check the images to include, edit captions, and use **Move up** or **Move down**
to order them. The contact sheet preview follows that order.

![Reviewing a capture session before exporting it](https://raw.githubusercontent.com/mario0318/SnapSentry/6fd426c877bbb3f0a806dc97bb092aaff18b2a8f/assets/demo-session.png)

**Export packet** asks for a folder outside the watched folder and creates a new
packet there: numbered copies of the included screenshots, a contact sheet, and
a Markdown page that links to them. Export never removes the originals, and
leaving an image unchecked only leaves it out of the packet. A screenshot that
was edited or replaced after it was taken is not exported.

Closing the review stops recording but keeps the list, so the shortcut reopens
it. Use **Start session** or the tray menu to begin a new one. A session holds up
to 64 screenshots; any taken after that stay on disk, outside the session. A
packet can hold up to 1 GB of screenshots. The list is forgotten when SnapSentry
stops, but the screenshots are not.

Only ordinary image files saved directly in the watched folder are handled.
Very large images are left alone. The window name used for renaming is the one
in front when the file appears.

Before deleting anything, SnapSentry checks that the file is still the one it
copied. If it changed during the countdown, it is kept. If it can't be moved
to the Recycle Bin, it is kept too.

## Privacy

SnapSentry treats any supported image written into the watched folder in about the
last half minute as a new screenshot. Files that were already there, and copies of
older images dragged in or synced from another device, are left alone. A brand new
file saved or downloaded straight into the folder cannot be told apart from a
capture, so avoid pointing the folder at a place where downloads land. By default a
deleted screenshot goes to the Recycle Bin. When you restore it, look for its
own .SnapSentry-recycle folder with an eight-character suffix inside the watched
folder. A screenshot can also stay there if SnapSentry closes during cleanup
or the original name is taken when a failed recycle is undone. If the folder and
filename leave no room for staging, the screenshot stays where it was. If you turn recycling
off, deletion is permanent. Deleting a screenshot does not remove copies already
stored in clipboard history, cloud sync, backups, or other programs. Duplicate
detection keeps only short-lived hashes, not image data. With the notification
preview on, a small copy of each screenshot is kept in SnapSentry's storage folder
only while its notification is up, and is deleted when it closes. That folder is in
Windhawk's data folder, outside your user profile, and is shared by every account
on the PC. If a copy can't be deleted right away, it goes when the next
notification appears or SnapSentry next starts. A copy left by a SnapSentry that
closed without cleaning up is removed by the next one to start, on any account,
once it is two hours old.

## Issues

Bugs and feature requests go on the [SnapSentry issues
page](https://github.com/mario0318/SnapSentry/issues).

Install it from [Windhawk](https://windhawk.net/mods/snap-sentry). Report bugs in [Issues](https://github.com/mario0318/SnapSentry/issues).
