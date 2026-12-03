# Plicary 0.5.0 beta 18

The fourth beta of Plicary, a file manager for the Mac. It needs macOS 15 Sequoia or later, and runs natively on both Apple silicon and Intel Macs.

## New

- **Search names and contents:** ⌥⌘F opens a search bar under the path bar. Look in this folder, your home folder or the whole Mac, and narrow it down by kind, date, size and tags. The results are a list like any other: sort, preview, rename or move them there. Back returns to the folder, and Recent Searches keeps the last ones. It uses Spotlight's index, so places without one (most network shares) can't be searched.
- **Find in the Folder Tree:** type while the tree has the focus to find among its open folders.
- **Root items your way** (Settings › Folder Tree › Root Items): a font and size of their own, Promote Sub-items to show favorites, cloud services, drives and computers at the top level, and Show Disconnected Computers to hide the ones you're not connected to. Drag root items into order right in the tree.
- **Cloud services** show their own icons in the Folder Tree and the File List.
- **Scripts:** the editor has a completion list that says what each name does.
- **Keyboard Shortcuts:** a description for each shortcut, and a filter above each column.
- **Menus:** Edit › Move Items Here and File › Show Original.

## Better

- The filter and find bars open right under the path bar. Esc selects the text, then deletes it, then closes the bar.
- The Folder Tree has chevrons in place of the [+] and [−] boxes, and its lines can be turned off.
- Tags are shown as upright bars. Align Tags by Color (Settings › Column Appearance) keeps a place for each color.
- Batch Rename has its settings along the top and the list at full width.
- Detail and Simple have their own row spacing, and Simple has a Max Width.
- Files dropped on a tab go into its folder.
- Only the active tab of the pane with the focus has a black name, so you see at once where your keys go.
- New settings start with a new look for the Folder Tree, tiles and thumbnails. Settings you changed yourself stay as they are.

## Fixed

- A tag taken off in Plicary is gone in Finder too.
- Tags in iCloud Drive show their color instead of grey, as in Finder.
- Show Original selects a folder where it is, instead of going into it.

## Good to know

This beta works for 90 days from when it was built. In its last 7 days Plicary reminds you to update; after that it offers only the newer version. A newer beta comes through the updates. The Beta Terms are in Help › Beta Terms.

## Known issues

- An item in the iCloud Drive Trash that has no record of where it came from can't be put back from Plicary; put it back in Finder.
- A key that another app takes for itself as a system-wide shortcut never reaches Plicary.
- A search for an exact phrase may miss a file made moments ago, until Spotlight has indexed it fully.
- Plicary is in English only for now.

## Feedback

Tell us what works and what doesn't with Help › Send Feedback, or write to plicary@nacreous.dev. If Plicary quits unexpectedly, the crash report in `~/Library/Logs/DiagnosticReports` helps us find why.
