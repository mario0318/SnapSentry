# Changelog

## 0.24.2

* Fixed a rare case where cleanup could send a newer screenshot to the Recycle Bin.
* Keeps the screenshot if its Recycle Bin path would be too long.
* Clears empty recycling folders when it starts watching a folder.

## 0.24.1

* Shorter, simpler descriptions for every setting. The details are still in the readme

## 0.24.0

* Optional small picture of the screenshot in the notification
* Optional line showing the folder the screenshot was saved in
* Choose what clicking the notification does: copy, open the screenshot, open its folder, or keep it without copying. A click never deletes
* Any of the three buttons can be hidden
* One button (Keep, Copy + delete, or Delete) can be highlighted, and the fallback dialog starts on that choice too
* The fallback dialog's title bar follows dark mode
* The log says why the dialog was used instead of a notification, and why a picture was left out, without file paths

## 0.23.0

* 0.23.0: The notification no longer leaves a Start Menu shortcut or a registry entry behind. SnapSentry's name and icon now come from a temporary entry that Windows discards at sign-out.
* Windows keeps your notification banner and sound settings for SnapSentry when the mod is disabled or updated.
* Screenshots are renamed as soon as they appear, before the popup, so other tools watching the folder see the final name right away.
* Screenshots you keep are renamed too.
* When the window in front has no title, the program's name is used instead of skipping the rename.
* New "Name by time only" setting, which names each file with just the timestamp.

## 0.22.0

* Before deleting or recycling a screenshot, SnapSentry now checks that it is still the same file with the same contents it copied. A file replaced or edited during the countdown is kept.
* Each new screenshot is copied straight away instead of waiting behind earlier countdowns. Popups still appear one at a time.
* Renaming uses the window that was in front when the screenshot appeared, not when it was processed. If another program briefly holds the new file, SnapSentry waits a moment for it rather than skipping the rename.
* Clipboard writes use a proper owner window and retry briefly when another app holds the clipboard.
* File and Path modes no longer offer a Delete button, since the clipboard still points at the file.
* Very large images are left alone, and the number of screenshots waiting at once is limited.
* New Capture sessions option: start a session from the tray icon or Ctrl+Alt+F8 (any of F1 to F11), then review, include or leave out, reorder and caption the screenshots, and export them as a packet of numbered copies with a contact sheet and a Markdown page. Export runs in the background, and session screenshots are never deleted.
* The readme now notes that Windows forgets a "notifications off" choice for SnapSentry when the mod is disabled or updated.

## 0.21.3

* A screenshot taken just as settings change now follows the new settings instead of being skipped.
* A screenshot still waiting when you change the watched folder is now skipped instead of being handled under the new one.
* Turning the notification on while a screenshot is being handled now shows it instead of the dialog.
* A duplicate that was kept is remembered, even if the earlier copy was edited, so a later identical screenshot is still caught.
* The readme now shows renaming, duplicate removal and the Markdown path in action.
* The log now notes when a screenshot can't be checked for duplicates.
* Tightened a few loose ends.

Notable changes to SnapSentry, by published version. Dates are catalog release dates.

## 0.21.1 - 2026-09-21
- Duplicate cleanup always recycles or keeps the file, including when ordinary deletion is set to permanent.
- Rechecks both files after the countdown and keeps the incoming image if the earlier copy is missing, changed, or unavailable. A file cannot match itself.
- Settings changes cancel both ordinary and duplicate cleanup countdowns promptly.
- Releases file and folder handles during countdowns and reuses the hashing provider.
- Added opt-in removal of identical recent screenshots in Image clipboard mode. A byte-for-byte duplicate seen in the recent ten-minute window is recycled only after its own copy succeeds. The comparison resets when settings change or folder watching restarts, and never touches files that were already in the folder.
- Added an audit line in the log for each automatic result: copied, kept, recycled, skipped, or deleted.
- When Windows cannot deliver the notification, SnapSentry now copies only instead of waiting on a popup that never appears.
- Fixed a watched-folder path with a stray leading or trailing space being ignored, which left the folder unwatched. Such paths are now trimmed.

## 0.18.8 - 2026-08-24
- When a multi-page or animated image is kept instead of deleted, a notice now says so; before, that only appeared in the log.
- More reliable folder watching on network or sync-backed locations that don't deliver change notifications.
- Copies large images using less memory.
- Fixed a watched folder whose path ends in a separator. The composed path was not in a form the shell accepts, so deleting to the Recycle Bin failed and the file was kept, and the File and Path clipboard modes copied a malformed path. The folder is now cleaned up once when it is read.

## 0.17.3 - 2026-08-20
- Recognizes `.tif`, `.tiff`, and `.jfif` images in a watched folder, alongside the PNG, JPEG, BMP, GIF, and WebP it already handled.

## 0.17.2 - 2026-08-17
- The watched folder is clearly your own to pick, throughout the mod description, readme, and the folder setting.
- Tighter, shorter settings descriptions.
- New readme screenshot showing a renamed capture in the notification.
- Fixed a stray colon in a setting description that broke the settings YAML.
- Documented what happens when SnapSentry's notifications are turned off in Windows.
- The Recycle Bin note now covers automatic deletions, not only the popup buttons.
- Names the Start Menu shortcut and registry entry the popup leaves behind, rather than describing them vaguely.

## 0.16.0 - 2026-08-10
- Initial release.
